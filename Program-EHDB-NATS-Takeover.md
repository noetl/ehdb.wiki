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

## The decisions (locked 2026-07-15)

NATS plays two families of role for NoETL: **storage** (durable event log, KV
coherence, object, vector, projections) and **transport** (real-time worker
wakeup, consumer-group work distribution, ack/redelivery, live subject
routing, the KEDA lag signal, the gateway event feed). EHDB already covers —
or is building as shadows — every storage role (Phases 6–10). The transport
roles are unbuilt, because EHDB is a storage library, not a broker.

**Transport approach (§5.1):** noetl-server-owned push reusing the gateway's
SSE `ConnectionHub` — **not** a standalone `ehdb-server` broker (rejected: it
would re-implement JetStream from zero).

**Topology (§2): (b) co-locate, not merge.** Durable storage stays in the
**per-shard writer / system pool** (the #166 sharded stateful writers with
affinity); the **noetl-server stays stateless** and owns **delivery only**.

**Rejected — (a) server embeds EHDB / becomes stateful.** Rationale: it breaks
the stateless-edge property from ai-meta#115 and re-builds storage the
per-shard writers #166 already own.

### Component split

| Component | State | Owns |
|---|---|---|
| **Per-shard writer** (system pool) | **Stateful** (#166 affinity) | The EHDB durable log shard (#254) + append + a bounded **change-feed / `Watch(shard, cursor)`** primitive; single-writer-per-shard ordering |
| **noetl-server** | **Stateless** (#115) | Delivery only: **tails** the writer's change-feed, consumer-group assignment, ack (the existing HTTP `claim_command` **is** the ack), ack_wait redelivery, SSE fan-out via `ConnectionHub` |
| **worker** | Stateless compute | An **SSE push subscription** (replaces the NATS pull consumer) + the existing HTTP claim |

Flow: `worker completes → per-shard writer appends to its EHDB log →
change-feed emits → stateless server tails it → server pushes to one worker
over SSE → worker claims over HTTP`. Per-execution ordering is the **#166
single-writer-per-shard** property; the server never embeds EHDB (it is a
network client of the writer's read-only change-feed), so the stateless edge
(#115) is preserved. The only new **EHDB** primitive is a networked per-shard
change-feed over the #254 log (in-process append-notify + a bounded `Watch`
server-stream); consumer-groups / ack / redelivery live in the server, not in
EHDB.

---

## Two tracks

### Track S — storage cutover (in flight; the existing Phases 6–10)

Per-tier `shadow → primary`, each reversible by flag, kind before GKE:
event-log (S1), projection (S2, primary merged), KV (S3), object (S4), vector
(S5). The durable log lives in the per-shard writer. See
[Roadmap](Roadmap) Phases 6–10. After Track S, NATS carries only transport.

### Track T — transport (co-locate topology; NEW, unbuilt)

| Phase | What it does | Reversible? |
|---|---|---|
| **T0** | Writer change-feed → stateless-server tail → SSE push to **one** worker, **SHADOW**; **NATS still authoritative**; comparison only. | flags off |
| **T1** | Consumer groups + ack_wait redelivery + shard routing (HTTP claim = ack; NAK+delay steering), in the server. | flag |
| **T2** | Server per-shard pending gauge + KEDA `type: prometheus` ScaledObject in **shadow** (parity vs `nats-jetstream`). | shadow |
| **T3** | Gateway/SPA feed cutover off `noetl.events.>` (rides the same change-feed tail). | dual-path |
| **T4** | Command-bus cutover (workers on SSE feed; writer drive + server delivery replace NATS; KEDA on `prometheus`); dual-run bake. | flag |
| **T5 — POINT OF NO RETURN** | Delete the NATS StatefulSet + PVC. Self-sufficiency (k8s-only for platform functionality). | — |

Everything through T4 is reversible with NATS resident. T5 is the point of no
return.

---

## Cost (honest)

- **Track S:** mostly built; remaining is per-tier primary cutover + S1 prod
  disk format + tunable drivers — weeks to a couple months, in flight.
- **Track T: ~1.5 quarters.** Less than a standalone broker (1–3 quarters); a
  touch more than a hypothetical "server pushes from its own DB state" because
  the writer must expose a **networked per-shard `Watch`** the stateless server
  tails. No new service, no bus-consensus story — reuses the `ConnectionHub`
  SSE fan-out, the server's affinity, the DB command queue, and the #166
  per-shard writers. New code: the writer's `Watch` server-stream
  (append-notify + bounded tail) + the server's tail/assign/ack/redelivery
  delivery layer.
- EHDB durable-log multi-node HA is a **separate Track-S concern** (quarters);
  the transport's delivery HA is inherited (stateless server + DB queue).

---

## Open sub-decisions (need the user; not decided here)

1. **HA timing.** For the EHDB durable log (Track S): accept single-node writer
   log at S1 primary (parity with today's 1-replica NATS store) + fund
   replication as a fast-follow, or gate S1 primary on multi-node durability?
2. **KEDA-before-command-cutover — HARD ORDERING RULE.** The `prometheus`
   scaler (T2) must land and validate **before** the command-bus cutover (T4),
   or autoscaling breaks. A sequencing constraint, not a preference.
3. **Delivery-latency go/no-go budget — needs a number.** Set the acceptable
   drive-hop **p99** for the **two-hop** writer→server→worker feed. If T0/T1
   cannot hit it on kind, T4 does not proceed.

---

## First buildable slice — T0 (spec; NOT built)

**Proves:** the **append → change-feed → server-tail → SSE-push → worker** path
works end-to-end at acceptable latency over the durable log, **with per-shard
ordering preserved**, entirely in the noetl stack, while **NATS stays fully
authoritative** — an observed shadow, changing no prod behavior, reversible by
flags.

**Scope:** the per-shard writer exposes a bounded read-only
`Watch(shard, cursor)` over its #254 log (in-process append-notify behind a
flag); the stateless server tails one shard and pushes to **one** worker over
SSE (reusing `ConnectionHub`); the worker opens a shadow SSE subscription
alongside its live NATS pull and **records the SSE delivery for comparison
only** (does not claim off it).

**Exit criteria (all on kind, NATS authoritative throughout):**

- **Parity** — every command NATS delivered also arrived on the SSE shadow with
  a matching `event_id` (0 missed, 0 spurious).
- **Ordering** — shadow deliveries arrived in per-shard **append order** (the
  #166 single-writer property holds end-to-end) — 0 inversions.
- **Latency** — append→worker p99 (+ the two per-hop p99s) captured against the
  open latency budget *(placeholder pending the user's p99 number)*.
- **Reconnect / cursor-resume** — kill + reconnect the server's change-feed
  tail; it resumes from the durable #254 cursor with no missed / no duplicated
  shadow delivery (duplicates acceptable only if the DB claim gate would
  collapse them).
- **Reversibility** — flags off ⇒ byte-identical `/metrics` + behavior; worker
  on NATS alone.
- **Boundary** — server embeds no EHDB engine, holds no durable state; the
  change-feed + log stay in the data-plane writer.
- **No prod/GKE change; kind-only.**

T0 is a `noetl/server` + `noetl/worker` change reusing
`gateway/src/connection_hub.rs` as the fan-out template. It opens per-round
sub-issues under the umbrella when it goes to build.

---

## Related

- Program umbrella: [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
- Storage program: [ehdb#241](https://github.com/noetl/ehdb/issues/241)
  (completion), [ehdb#254](https://github.com/noetl/ehdb/issues/254) (durable
  event-log backend — the per-shard writer's log + change-feed hook point),
  [ehdb#234](https://github.com/noetl/ehdb/issues/234) (integration umbrella).
- [RFC: EHDB Completion Program — Coupling + Storage Substrate](RFC-Server-EHDB-Coupling-and-Storage-Substrate)
  — the loose-coupling decisions the co-locate split preserves.
- [Roadmap](Roadmap) — Track S is Phases 6–10.
- [RFC: External EHDB Driver](RFC-External-EHDB-Driver) — outward-facing read
  driver (distinct concern; not the NATS transport).
