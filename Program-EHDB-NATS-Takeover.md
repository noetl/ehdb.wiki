# Program: EHDB Takeover of NATS

**Status: DECISION + PLAN recorded (2026-07-15). Nothing built yet.** This
page tracks the program to remove NATS from the NoETL platform, with EHDB
taking over. It records a decided approach and a phase plan; no transport
code has landed and no prod/kind change has been made.

**Program umbrella:** [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
**Master-plan RFC:** `docs/rfc/ehdb-nats-takeover-plan.md` in
[noetl/ai-meta](https://github.com/noetl/ai-meta) (with the code-cited role
inventory in `docs/rfc/nats-vs-ehdb-transport-boundary.md`).

---

## The decision

NATS plays two families of role: **storage** (durable log, KV, object, vector,
projections — EHDB already covers these, Phases 6–10) and **transport**
(real-time wakeup, consumer-group distribution, ack/redelivery, shard routing,
the KEDA lag signal, the gateway feed — unbuilt).

**Topology (locked 2026-07-15): (c) per-shard-writer-as-broker.** The
**stateful per-shard writer** (system pool) owns its shard's EHDB durable log
**and** delivery (change-feed, consumer-group assignment, ack/redelivery,
push). **Workers subscribe directly to their shard's writer.** The **stateless
server** publishes the next command to the owning writer and is **out of the
delivery path**. Delivery is **one hop** (writer→worker), matching NATS.

### Alternatives ledger

| Option | Verdict |
|---|---|
| **(a)** standalone `ehdb-server` broker | **Rejected — monolith** (re-implements JetStream centrally; a single-broker SPOF like NATS; new service from zero). |
| **(b)** storage/delivery split (writer owns log; stateless server tails it + delivers) | **Superseded — latency** (two delivery hops writer→server→worker). |
| **(b′)** server-direct-push | **Set aside — cross-replica fan-out** (a stateless, identity-less server fleet can't be a stable fan-out point). |
| **(c)** per-shard-writer-as-broker | **Adopted** — one-hop delivery + the writer is the stable per-shard fan-out point the stateless server can't be; distributed, not a monolith; server stays stateless. |

### The honest premise correction

A code trace corrected two assumptions:

1. **The current off-server inter-step cycle is 6 message hops**, server-relayed
   throughout — `step-worker →HTTP→ server →NATS→ system-worker →HTTP→ server
   →NATS→ step-worker`. The system-pool worker does **not** drive-and-publish;
   it hands its result back to the **server**, which publishes (the one publish
   site is `execute.rs:1680`). The two worker pools never talk directly.
2. **#166 per-shard sharding is dormant in prod.** The system pool is a single
   **`Deployment`, `replicas: 1`** — no StatefulSet, no PVC, no per-pod
   identity, no per-shard failover; no worker addresses a specific pod anywhere.

So (c) is **not** a cheap "relocate delivery onto the writers #166 already
built" — those stateful, addressable, connection-terminating per-shard writers
**do not exist yet**. (c) is sound and worth adopting, but it is a **build**,
not a relocation, and **more work than the superseded (b)** — justified because
it is the only shape that gets NATS-parity one-hop delivery *and* a stable
per-shard fan-out point.

### Component split

| Component | State | Owns |
|---|---|---|
| **Per-shard writer** (system pool) | **Stateful** | Durable log shard (#254) + PVC + delivery (change-feed via #130 append-notify, group assignment, ack/redelivery, push); (end-state) the drive |
| **noetl-server** | **Stateless** (#115) | Kick-off + publish-to-writer; **not** in the delivery path; no durable state |
| **worker** | Stateless compute | A direct push subscription to its shard's writer + claim/ack |

### Preserved invariants

- **#115 stateless server** — publishes to the writer (like it publishes to
  NATS today), out of the delivery path, no durable state. Preserved (cleaner
  than (b)).
- **#166 per-shard ordering** — one writer per shard is sole appender **and**
  sole deliverer; append order = delivery order.

### The honest downsides

1. **The writer terminates worker subscriptions** — long-lived connections on
   the **memory-pressured** system pod (ai-meta#163 OOM'd it 768Mi→2Gi under the
   WAL index alone). Concentrates log + drive + connections + push loop. Sizing
   risk, not fatal.
2. **Per-shard HA** — see the HA posture below (**locked: shards-only now, RF
   deferred**). A writer becomes a StatefulSet+PVC single owner; failover is
   loss-free with a bounded seconds-stall; multi-writer replication is a named,
   non-blocking later phase.
3. **Worker↔writer discovery is net-new** — today no worker addresses a specific
   pod; (c) needs `shard_for(execution_id)` → the writer's StatefulSet DNS +
   reconnect. No analogue in the codebase.
4. **Connection fan-out grows with shard count** — a step worker serves many
   shards, so it connects to many writers (up to S); NATS used one connection,
   subject-filtered. **This is the genuine new cost NATS avoided**; negligible
   at 2 shards, real at 16.
5. **EHDB moves from library toward service** — but distributed per-shard, not a
   monolith, and on the writer's existing `:9090` server.

**Verdict: (c) is sound and not fatally flawed — adopt it.** One-hop delivery +
stable per-shard fan-out + stateless server + smaller blast radius, at the cost
of net-new StatefulSet/discovery/worker-channel infra, connection fan-out, and
concentration on the OOM-prone system pod.

### HA posture — shards-only now, replication-ready, RF deferred (locked 2026-07-15)

Ship (c) **shards-only** (one writer per shard, no per-shard replicas); defer
per-shard **replication factor (RF)** to a named, post-cutover, non-blocking
phase (**T-RF**). The takeover **completes at shards-only parity** (NATS deleted
at T5); RF is hardening beyond parity.

- **Parity verified:** prod NATS is `replicas: 1` (`nats.yaml:56`), single-node
  JetStream, streams R1 (a `nats-supercluster/` variant exists but is not the
  deployed baseline). Prod NATS delivery has **no HA today**, so
  single-writer-per-shard is **parity, not regression**.
- **Replication-ready seam (additive-only later):** the #254 log is already
  replication-shaped — `durable_eventlog_affinity.rs` models single-writer +
  `open_read_only` followers, `durable_eventlog_shared.rs` ships segments to a
  shared store for follower cold-load, and the global-sequence + consumer-ack
  cursors are durable/external (derivable by a promoted follower). T0–T4 must
  build on these `durable_segment` + shared-tier primitives, and keep the
  delivery in-flight/ack state derivable from (durable cursor + DB claim gate),
  so **T-RF adds hot-follow + leader election (+ optional delivery-state
  replication) and rewrites nothing** in the log/cursor/shipping layer.
- **Failover (accepted downtime until RF):** pod dies → StatefulSet reschedules
  same identity/DNS → PVC reattaches (log intact, loss-free) → O(1) open via the
  ai-meta#267 checkpoint sidecar + bounded tail replay → workers re-dial the
  unchanged shard DNS. **Stall ≈ seconds**, dominated by k8s reschedule (not
  replay), scoped to **1/N of traffic** — same class as a NATS pod restart
  today, smaller blast radius.
- **Worker reconnect on failover:** the shard writer's StatefulSet DNS is
  unchanged across a pod replacement (and across RF promotion), so worker
  discovery/reconnect is just re-dial-same-name with backoff.

---

## Two tracks

### Track S — storage cutover (in flight; Phases 6–10)

Per-tier `shadow → primary`. **S1 additionally needs the system pool converted
to a StatefulSet + PVC** (the durable log must survive restarts) — shared
prerequisite with Track T. See [Roadmap](Roadmap).

### Track T — transport (topology (c); NEW, unbuilt)

| Phase | What it does |
|---|---|
| **T0** | Direct writer→worker delivery **SHADOW** with a **latency-vs-NATS comparison** as a first-class output; NATS authoritative; one shard; reversible. |
| **T1** | Writer delivery stack: consumer groups + ack_wait redelivery + NAK steering + worker↔writer discovery/reconnect + the connection-fan-out policy. |
| **T2** | Writer per-shard pending gauge + KEDA `prometheus` shadow (parity vs `nats-jetstream`). |
| **T3** | Gateway/SPA feed cutover off `noetl.events.>`. |
| **T4** | Command-bus cutover (workers take from writers; server publishes to writers; KEDA on `prometheus`); dual-run bake. |
| **T5 — POINT OF NO RETURN** | Delete the NATS StatefulSet + PVC. **Takeover completes here, at shards-only parity.** |
| **T-RF** (deferred HA, post-cutover, non-blocking) | Per-shard **replication factor**: hot followers + leader election (+ optional replicated delivery in-flight state). Additive on the §2.6 seam; **cost: quarters** (consensus build — the reason it's deferred, not folded into the cutover). |
| **T-drive** (optional end-state) | Move the drive fully into the writer to collapse the 6→2 inter-step cycle. Latency follow-on; not required to remove NATS. |

Everything through T4 reversible with NATS resident.

---

## Cost

- **Track S:** mostly built; + the StatefulSet/PVC conversion (shared with T).
- **Track T: ~2 quarters** — **more than the superseded (b)** (~1.5q), because
  (c) adds net-new infra: per-shard StatefulSet + PVC + stable identity, the
  worker↔writer discovery/connection layer (no analogue today), and the
  connection-fan-out policy, on top of the delivery stack (now in the writer).
  It **buys** the one-hop latency (b) couldn't and the drive-collapse potential.
- **T-HA / T-drive:** separate follow-ons.

---

## Decisions

**Locked:** transport (server-controlled EHDB-backed push); topology (c)
per-shard-writer-as-broker; **HA posture — shards-only now, RF deferred** (see
above).

**Open (need the user):**

1. **KEDA-before-command-cutover — HARD ORDERING RULE** — the `prometheus` scaler
   (T2) must validate before the command-bus cutover (T4).
2. **Delivery-latency go/no-go budget — needs a number** — the drive-hop p99; T0
   measures the real writer→worker hop vs NATS as a go/no-go.
3. **Connection-fan-out policy** — before T1: step workers connect to all S
   writers, or shard-partition the step pool, or a subset policy?

---

## First buildable slice — T0 (spec; NOT built)

**Proves:** a worker can subscribe **directly** to one shard's writer and
receive a command over a **single hop** at acceptable latency, per-shard
ordering preserved, cursor-resume on reconnect against the #254 durable cursor —
while **NATS stays fully authoritative** (shadow, reversible, kind-only) — and
yields a **head-to-head latency-vs-NATS number** as a first-class output.

**Scope:** stand up one system-pool writer as a StatefulSet pod (PVC-backed #254
log) exposing a bounded push subscription on its `:9090` server, fed by the
in-process append-notify (#130); a worker resolves that writer's stable DNS and
opens a shadow direct subscription alongside its live NATS pull, recording the
direct-push delivery **for comparison only** (does not claim off it).

**Exit criteria (kind, NATS authoritative):** **parity** (0 missed/0 spurious vs
NATS); **ordering** (per-shard append order, 0 inversions); **latency** (direct
writer→worker p99 **compared head-to-head against NATS→worker p99 on the same
drives** — the go/no-go number); **reconnect/cursor-resume** (resume from the
#254 durable cursor, no missed/no duplicated); **reversibility** (flag off ⇒
byte-identical); **boundary** (server not in the shadow delivery path; writer
serves from its co-located log); **no prod/GKE**.

T0 is a `noetl/worker` change (writer push server-stream + worker direct
subscription client) + an `ops` change (system pool → StatefulSet + PVC +
headless Service). Per-round sub-issues open under the umbrella at build.

---

## Related

- Program umbrella: [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
- Storage program: [ehdb#241](https://github.com/noetl/ehdb/issues/241),
  [ehdb#254](https://github.com/noetl/ehdb/issues/254) (durable log — the
  writer's store + append-notify hook; needs a PVC),
  [ehdb#234](https://github.com/noetl/ehdb/issues/234).
- [RFC: EHDB Completion Program — Coupling + Storage Substrate](RFC-Server-EHDB-Coupling-and-Storage-Substrate).
- [Roadmap](Roadmap) — Track S is Phases 6–10.
- [RFC: External EHDB Driver](RFC-External-EHDB-Driver) — outward-facing read
  driver (distinct concern).
