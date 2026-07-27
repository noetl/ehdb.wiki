# Runbook — L1 Command-Bus Cutover (EHDB feed ⟶ off NATS)

> **STATUS: T4 EXECUTED ON shastaratech PROD 2026-07-26 — Step 0 + Shadow
> PASS (0 divergence, 2 shards), HELD AT CANARY** on a per-shard user-pool
> topology blocker that surfaces only on a ≥2-shard cluster
> ([noetl/ai-meta#202](https://github.com/noetl/ai-meta/issues/202)). The bus
> was rolled back to NATS after the parity gate; **prod is clean and fully on
> NATS**. Full detail + the two forward paths are in the
> **[Prod execution log — 2026-07-26](#prod-execution-log--2026-07-26-shastaratech-prod)**
> section below. T5 (delete NATS) NOT done.
>
> **Prior — T4 KIND RE-VALIDATED 2026-07-22 with subject-based routing; both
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

## Prod execution log — 2026-07-26 (shastaratech prod)

T4 was run on the **new** shastaratech prod cluster
(`gke_shastaratech-noetl-prod_us-central1_noetl-prod-autopilot`, project
`shastaratech-noetl-prod`, ns `noetl`) — headless, synthetic load, explicit
human GO. Reproducible IaC + the full executed-run record are in
`noetl/ai-meta` under `playbooks/194-l1-t4-prod-iac/` (README +
`step0-rollforward.sh`, `step2-shadow.sh`, `rollback.sh`) and
`playbooks/194-l1-t4-prod-cutover.md`. Soak windows were compressed to
synthetic-load correctness gates (no organic-traffic window in one session).

### What was different from this runbook (which was written single-shard)

- **2-shard cluster** — `NOETL_COMMAND_SHARD_COUNT=2`,
  `NOETL_SHARD_SUBJECT_ROUTE=true`; system pool split into
  `noetl-worker-system-pool` (shard0) + `noetl-worker-system-pool-shard1`. The
  command bus therefore needs **one writer per shard** (`PublishRouter` keeps
  one client per shard and errors on a missing shard; `spawn_writer_host` binds
  one `ClaimCoordinator` to `NOETL_COMMAND_BUS_SHARD`). Deployed
  `noetl-cmdbus-writer-0` + `-1`, each a `premium-rwo` 20Gi PVC + ClusterIP.
- **GMP, not VictoriaMetrics** — a GMP `PodMonitoring` covers both writers; live
  gates read the writer `:9102` directly via port-forward.
- **Autopilot** — storageclass `premium-rwo` (PD-SSD).
- **Images pulled from ghcr** — server rolled to **v3.58.0**
  (`ghcr.io/noetl/server@sha256:99b842…`), all worker deploys to **v5.81.0**
  (`ghcr.io/noetl/worker@sha256:27807d…`).

### Results

- **Step 0 (roll forward + writers, bus NATS) — PASS.** server → v3.58.0, all 3
  worker deploys → v5.81.0; both writers up, PVCs Bound; writers **inert** in
  `nats` mode. Gate: **15/15 `hello_world` COMPLETED over NATS**, 0 restarts.
- **Step 1 (NATS baseline) — captured.** command-path issued→claimed (n=90):
  p50 338 / p95 511 / p99 520 ms.
- **Step 2 (SHADOW) — PASS, 0 divergence.** server + both writers → `shadow`,
  workers stayed on NATS. 20 controlled execs: server published
  **121 → NATS == 121 → EHDB**; the EHDB feed grew by **exactly 121** (shard0
  +61, shard1 +60); **0 shadow errors** ⇒ 0 missed / 0 spurious. Server
  connected to writers **by DNS** (no IP literal). Latency p50 273 / p95 526 /
  p99 579 ms — inside the NATS envelope. Writer RSS/CPU flat (3m / 4Mi), feed
  lag climbs monotonically (expected — nothing claims in shadow), 0 restarts.
- **Step 3 (CANARY) — HELD (not attempted).** Blocker below.

### Blocker — per-shard user-pool split (2-shard only)

On the EHDB bus every command is physically partitioned by `execution_id`
across the shards — **including the `shared` pool** (proven in shadow: 61/60).
On NATS today only the `system` pool is sharded (`sharding.rs`:
`ROUTABLE_POOL = "system"`; the `shared` subject is unsharded). A worker claims
from **exactly one** writer (`NOETL_COMMAND_BUS_CLAIM_ADDR` is a single
`host:port`; one `ClaimClient`). The system pool is already split shard0/shard1
→ each maps cleanly to its writer. The **user pool (`noetl-worker-rust`) is a
single deployment** → flipping it to `ehdb` with one claim addr would strand
~half the `shared` commands (the ones on the other shard). This split does not
exist in ops#241 and was never integration-tested — **kind ran single-shard**.

### Two forward paths (human design decision → re-validate on 2-shard kind → prod)

1. **Split the user pool per shard** (mirror the system pool): two deployments
   `noetl-worker-rust-shard0` (claim `writer-0:9101`) +
   `noetl-worker-rust-shard1` (claim `writer-1:9101`), each ~half the replicas,
   plus per-shard KEDA. Then canary one shard's user pool, then the other, then
   the system pool + server. Keeps the deployed #166 Phase 5 sharded command
   routing.
2. **Collapse the command-bus axis to a single shard** — set
   `NOETL_COMMAND_SHARD_COUNT=1` for the **command-bus axis only** (distinct
   from the server's event/state sharding), so all commands land on writer-0 and
   this runbook's validated single-shard / single-writer / single-user-pool
   design applies unchanged. Changes system-pool command routing from
   partitioned to competing (still exactly-once). Simpler; diverges from #166
   Phase 5.

Tracked in [noetl/ai-meta#202](https://github.com/noetl/ai-meta/issues/202).

### Hold state left on prod (clean, reversible)

Images server **v3.58.0** / workers **v5.81.0** (validated); writers deployed
but **inert** (`NOETL_COMMAND_BUS=nats`); bus on **NATS** (shadow rolled back
after the parity gate); everything staged for canary once the #202 decision
lands. Re-enter shadow with `bash step2-shadow.sh`; revert anything with
`bash rollback.sh`. **T5 (delete NATS) NOT done** — separate approval, couples
to [noetl/ai-meta#188](https://github.com/noetl/ai-meta/issues/188).

## Related

- Program: [EHDB Layered Platform (L0→L3)](Program-EHDB-NATS-Takeover) —
  L1 is the NATS takeover.
- Umbrella: [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
- The event-log tier cutover runbook:
  [Runbook — Prod Cutover: Event-Log Tier](Runbook-Prod-Cutover-EventLog).
- [noetl/ai-meta#188](https://github.com/noetl/ai-meta/issues/188) — retire
  the plaintext NATS credential as part of T5.
