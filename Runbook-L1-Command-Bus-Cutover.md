# Runbook — L1 Command-Bus Cutover (EHDB feed ⟶ off NATS)

> **STATUS: PREPARED, NOT EXECUTED.** This is the reviewable T4/T5 artifact.
> The T0–T3 shadow arc is built and proven in kind/local (below). Flipping
> the live command path off NATS (T4) and deleting NATS (T5) are
> **human-gated** — no agent executes them. This page is the plan + the
> one-command rollback for the operator to run when approved.

## What is already built (T0–T3, shadow, merged, kind/local only)

All in the `ehdb-feed` crate over the L0 `Watch(shard,cursor)` change-feed.
Additive, NATS still authoritative, nothing in prod.

| Phase | What | Evidence |
| :-- | :-- | :-- |
| **T0** | shadow feed — `ChangeFeed` primitive + networked `FeedWriter`/`serve`/`FeedSubscription` | latency gate: **bus append→subscriber p50 57µs / p99 137µs** (NATS-parity; NATS intra-node p99 ≈ 0.1–1ms). Per-hop: feed-read 13µs, transport ~29µs one-way. The ~4ms first-observed was **posture-A fsync durability**, a separate tunable dimension (sub-ms on NVMe; group-commit amortizes; NATS-JetStream shares it), not the bus. Parity: 0 missed / 0 spurious. |
| **T1** | consumer groups + ack / ack_wait redelivery + shard routing (`ShardConsumerGroup`) | competing consumers (each record to exactly one member), ack_wait redelivery, crashed-member full redelivery (at-least-once, 0 loss), committed-cursor resume, per-shard isolation, replica-kill fallback |
| **T2** | KEDA lag signal — per-shard backlog gauge + Prometheus `/metrics` | lag tracks backlog; exposition well-formed; `/metrics` scrapeable. **Ready before T4** (hard-ordering rule). |
| **T3** | gateway/SPA live feed over SSE (`serve_sse`) | `text/event-stream`; SSE `id:`/`Last-Event-ID` maps onto the cursor; reconnect resumes 0-missed/0-dup |

## The cutover design (T4)

### The flag

A single environment variable selects the command transport, defaulting to
NATS so the cutover is opt-in and reversible:

```
NOETL_COMMAND_BUS = nats   # (default) publish/subscribe over NATS JetStream — today's path
                   | ehdb   # publish to the per-shard writer; workers subscribe to the writer feed
```

- **Server** (`noetl-server` / `repos/server`): when `ehdb`, the command
  dispatch that today `PUBLISH`es to NATS instead calls the per-shard
  writer's `FeedWriter::append` (server→writer publish seam). The server is
  **not** in the delivery path either way.
- **Worker** (`noetl-worker` / `repos/worker`): when `ehdb`, the command
  pull loop subscribes to its shard's writer feed via a
  `ShardConsumerGroup` (ack / ack_wait redelivery) instead of the NATS
  durable consumer. One delivery hop (writer→worker) = NATS parity.
- **KEDA** (`repos/ops`): a `ScaledObject` whose trigger reads
  `ehdb_feed_total_lag` (T2) via Prometheus. Applied in **shadow** first
  (scales a canary pool, or is `paused: true`) so the signal is validated
  before it drives the real pool.

The flag is read once at process start. No dual-write of commands: a given
process is on exactly one bus. Cutover is therefore a **rolling restart**
with the flag flipped, not a data migration.

### Sequence (operator, kind first, then GKE — each step gated)

1. **Kind validation** (`repos/ops/automation/development/noetl.yaml`,
   `--runtime local`): bring up the stack with `NOETL_COMMAND_BUS=ehdb` on
   server + worker. Run the e2e core+integration suite. Confirm: playbooks
   execute end-to-end, ack/redelivery works under an induced worker kill,
   lag gauge drives the shadow `ScaledObject`, no orphaned commands.
2. **Shadow-parity confirmation** (already the T0–T3 posture): with NATS
   still authoritative, the EHDB feed observed the same command stream with
   0 missed / 0 spurious and NATS-parity latency. Re-confirm on the target
   image.
3. **Canary shard** (GKE): flip `NOETL_COMMAND_BUS=ehdb` for **one shard's**
   worker replica set + the server's publish path for that shard only
   (per-shard subject routing already exists, #166). Watch: command
   completion rate, redelivery counter, lag gauge, p99 dispatch latency vs
   the NATS baseline. Hold for a soak window.
4. **Full flip**: roll the remaining shards. NATS is now carrying no
   commands but is left running (not deleted) — this is the reversible
   watermark.
5. **Bake**: run at full flip for the agreed soak with NATS still installed
   and the rollback one command away.

### One-command rollback (any step, before T5)

```
# Server + worker back onto NATS, rolling restart:
kubectl -n noetl set env deploy/noetl-server  NOETL_COMMAND_BUS=nats
kubectl -n noetl set env deploy/noetl-worker  NOETL_COMMAND_BUS=nats
kubectl -n noetl set env deploy/noetl-worker-system-pool NOETL_COMMAND_BUS=nats
kubectl -n noetl rollout restart deploy/noetl-server deploy/noetl-worker deploy/noetl-worker-system-pool
```

Because NATS was never deleted and commands are not dual-written, this is a
clean revert: in-flight EHDB-fed commands finish (ack/redelivery bounded by
ack_wait), new commands publish to NATS again. No data reconciliation.

### T5 — delete NATS (the point of no return, separately gated)

Only after T4 has baked and the operator explicitly approves. Removing the
NATS Deployment/StatefulSet + its Secret (see also
[noetl/ai-meta#188](https://github.com/noetl/ai-meta/issues/188) — the
plaintext NATS credential to retire at the same time) is **irreversible**:
after it, rollback means re-provisioning NATS. Do not couple T5 to T4 —
they are distinct approvals.

## Go / no-go checklist (T4)

- [ ] Target server + worker images built with the `NOETL_COMMAND_BUS`
      flag, kind-validated (step 1) — full-functionality e2e green.
- [ ] Latency on the target image re-measured on representative hardware
      (not the sandbox FS) and within the NATS envelope, including the
      durability posture chosen for the command log.
- [ ] `ScaledObject` reading `ehdb_feed_total_lag` applied in shadow and
      observed to track real backlog.
- [ ] Redelivery + at-least-once verified under an induced worker kill on
      the target image.
- [ ] Per-shard writer durability posture decided (fsync-per-append vs
      group-commit) with the crash-window trade-off signed off.
- [ ] Rollback command rehearsed in kind.
- [ ] Operator sign-off recorded here with a date.

## Related

- Program: [EHDB Layered Platform (L0→L3)](Program-EHDB-NATS-Takeover) —
  L1 is the NATS takeover.
- Umbrella: [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
- The event-log tier cutover runbook:
  [Runbook — Prod Cutover: Event-Log Tier](Runbook-Prod-Cutover-EventLog).
- [noetl/ai-meta#188](https://github.com/noetl/ai-meta/issues/188) — retire
  the plaintext NATS credential as part of T5.
