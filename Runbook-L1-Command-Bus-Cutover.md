# Runbook — L1 Command-Bus Cutover (EHDB feed ⟶ off NATS)

> **STATUS: T4 KIND RE-VALIDATED 2026-07-22 with subject-based routing; both
> findings RESOLVED; prod-go-READY pending human sign-off.** The T0–T3 shadow
> arc and the T4 wiring (`NOETL_COMMAND_BUS` flag; shadow KEDA scaler) are
> merged, default-off, kind/local only. **T4 end-to-end kind validation PASSED
> all correctness dimensions** (real playbook over EHDB; exactly-once
> 108/108 0-dup across 4 competing consumers; crashed-replica redelivery
> 12/12 0-loss; KEDA lag live; one-command rollback to NATS clean) at **NATS
> latency parity** (the ~800ms floor is a server-side pipeline artifact common
> to both buses; pure transport = 137µs).
>
> **Finding #1 (pool isolation) — RESOLVED via a general subject-based
> routing/subscription primitive** (the honest NATS-subject equivalent, the
> RFC's G4 gap): every command routes by a `Subject` (`commands.<pool>.shard.<n>`);
> workers subscribe with a `SubjectFilter` (NATS `*`/`>` wildcards) and the
> coordinator only ever hands a member a matching command. Pool isolation and
> #166 shard routing are subject dimensions of one mechanism. **Proven on the
> deploy: a user-pool worker claimed 0 commands of a `system/` execution;** the
> `__orchestrate__` drive (a system command even inside a shared execution) went
> only to the system pool. ehdb `f5dd76b` (noetl/ehdb#299) + worker
> noetl/worker#186; server unchanged (subject derived worker-side from the
> `execution_pool` it already stamps). **Finding #2 (DNS) — RESOLVED + proven**:
> the server + workers connect to `noetl-cmdbus-writer.noetl.svc.cluster.local`
> (a DNS name, resolved at connect time; no hardcoded IP).
>
> Next: the prod canary / full-flip (T4) and delete-NATS (T5) — human-gated. No
> agent flips the live bus or touches prod. Detail: ai-meta#194 (comment
> 2026-07-22 round 2). This page is the plan + env catalogue + one-command
> rollback for the operator.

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
NATS so the cutover is opt-in and reversible. **The code exists** (path A,
merged — see the env catalogue below):

```
NOETL_COMMAND_BUS = nats    # (default) publish/subscribe over NATS JetStream — today's path
                   | ehdb    # server publishes to the per-shard writer; workers claim from it
                   | shadow   # BOTH: NATS authoritative + EHDB mirrored for parity comparison
```

- **Server** (`noetl-server` / `repos/server`, PR #281): when `ehdb`/`shadow`,
  the command dispatch also/instead routes the notification to the owning
  shard's writer via `PublishRouter.append` (the networked publish path). The
  server is **not** in the delivery path either way.
- **Worker** (`noetl-worker` / `repos/worker`, PR #184): the **host** pool
  (`NOETL_COMMAND_BUS_HOST=true`, the system-pool shard owner) opens the
  shard's durable command-log writer and serves its ingest / claim / `/metrics`
  faces; the **consumer** (`ehdb` mode) claims over the network from its shard
  coordinator via `claim_next`/`ack`/`nack` — a **shared competing consumer
  across replicas** (path A), so each command goes to exactly one worker, with
  `ack_wait` redelivery on crash. No NATS subscriber is created in `ehdb` mode.
- **KEDA** (`repos/ops`, PR #240): a `ScaledObject` on `sum(ehdb_feed_total_lag)`
  via Prometheus, shipped **paused** (`autoscaling.keda.sh/paused: "true"`) so
  the signal is validated before it drives the real pool.

#### Environment catalogue (as implemented)

| Var | Where | Meaning |
| :-- | :-- | :-- |
| `NOETL_COMMAND_BUS` | server + worker | `nats` (default) / `ehdb` / `shadow` |
| `NOETL_COMMAND_SHARD_COUNT` | server + worker | shard modulus (must match across both) |
| `NOETL_COMMAND_BUS_WRITER_ADDRS` | server | `shard@host:port,…` — the writers' **ingest** ports |
| `NOETL_COMMAND_BUS_HOST` | worker | `true` on the system-pool shard owner → host the writer |
| `NOETL_COMMAND_BUS_SHARD` | worker (host) | this worker's shard |
| `NOETL_COMMAND_BUS_WRITER_DIR` | worker (host) | durable command-log dir — **must be a PVC** |
| `NOETL_COMMAND_BUS_INGEST_BIND` | worker (host) | ingest listen addr (server publishes here) |
| `NOETL_COMMAND_BUS_CLAIM_BIND` | worker (host) | claim listen addr (replicas compete here) |
| `NOETL_COMMAND_BUS_METRICS_BIND` | worker (host) | `/metrics` (`ehdb_feed_total_lag`) listen addr |
| `NOETL_COMMAND_BUS_CLAIM_ADDR` | worker (consumer) | the shard coordinator to claim from |
| `NOETL_COMMAND_BUS_ACK_WAIT_SECS` | worker (host) | redelivery window (default 30) |

The flag is read once at process start. No dual-write of commands in `ehdb`
mode: a given process is on exactly one bus (`shadow` publishes to both but
workers still consume NATS). Cutover is a **rolling restart** with the flag
flipped, not a data migration.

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
