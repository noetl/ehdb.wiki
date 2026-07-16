# Program: EHDB Takeover of NATS

**Status: DECISION + PLAN recorded (2026-07-15). Nothing built yet.** This
page tracks the program to remove NATS from the NoETL platform, with EHDB
taking over. It records a decided approach and a phase plan; no transport
code has landed and no prod/kind change has been made.

**Program umbrella:** [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
**Master-plan RFC:**
`docs/rfc/ehdb-nats-takeover-plan.md` in
[noetl/ai-meta](https://github.com/noetl/ai-meta) (with the code-cited role
inventory in `docs/rfc/nats-vs-ehdb-transport-boundary.md`).

---

## The decision (locked §5.1, 2026-07-15)

NATS plays two families of role for NoETL: **storage** (durable event log, KV
coherence, object, vector, projections) and **transport** (real-time worker
wakeup, consumer-group work distribution, ack/redelivery, live subject
routing, the KEDA lag signal, the gateway event feed). EHDB already covers —
or is building as shadows — every storage role (Phases 6–10). The transport
roles are unbuilt, because EHDB is a storage library, not a broker: no
binary, a loopback-only Arrow Flight harness with `do_put`/`do_exchange`
unimplemented, no subscribe/watch, embedded in the worker.

**Chosen transport approach: noetl-server-owned push, reusing the gateway's
SSE `ConnectionHub`, over EHDB's durable log + a change-feed primitive.**

- **EHDB owns** the durable log (ehdb#254 segments) **plus an in-process
  append-notify change-feed** so the co-located drain consumers stop polling.
- **The noetl-server owns delivery** — it pushes command notifications and
  lifecycle events to workers and the SPA over the SSE fan-out the gateway
  already runs (`connection_hub.rs`), and owns consumer-group assignment,
  ack (the existing HTTP `claim_command` **is** the ack), and ack_wait
  redelivery, on top of the DB command queue + execution-affinity.

**Rejected alternative:** a standalone `ehdb-server` stream broker. Rationale
— it would re-implement JetStream's client-facing semantics (server-streaming
subscribe, consumer groups, ack_wait, a monitoring endpoint, a bus-consensus
story) as a new deployed service from zero (multi-quarter), when the
noetl-server + gateway SSE hub + DB command queue already provide the delivery
substrate. Do not relitigate; it returns only as a fallback if the
server-owned path misses the latency budget (open decision below).

**Why the split is clean:** it dissolves the control-plane/data-plane write
problem — the command transport carries no EHDB access (the server pushes from
its own DB-backed command state), and the EHDB change-feed is consumed only by
co-located data-plane drains. The server never touches EHDB. Transport HA is
inherited from the server's affinity + the durable DB queue.

---

## Two tracks

### Track S — storage cutover (in flight; the existing Phases 6–10)

Per-tier `shadow → primary`, each reversible by flag, kind before GKE:
event-log (S1), projection (S2, primary merged), KV (S3), object (S4), vector
(S5). This is the existing completion program (see
[Roadmap](Roadmap) Phases 6–10). After Track S, NATS carries only transport.

### Track T — transport (server-owned-push variant; NEW, unbuilt)

| Phase | What it does | Reversible? |
|---|---|---|
| **T0** | Command/lifecycle notification feed **SHADOW** over the SSE hub + EHDB append-notify; **NATS still authoritative**; comparison only. | flag off |
| **T1** | Consumer groups + ack_wait redelivery + shard routing (HTTP claim = ack; NAK+delay steering). | flag |
| **T2** | Server per-shard pending lag gauge + KEDA `type: prometheus` ScaledObject in **shadow** (parity vs `nats-jetstream`). | shadow |
| **T3** | Gateway/SPA feed cutover off `noetl.events.>`. | dual-path |
| **T4** | Command-bus cutover (workers on SSE feed; server stops publishing to NATS; KEDA on `prometheus`); dual-run bake. | flag |
| **T5 — POINT OF NO RETURN** | Delete the NATS StatefulSet + PVC. Self-sufficiency (k8s-only for platform functionality). | — |

Everything through T4 is reversible with NATS resident. T5 is the point of no
return. The only new EHDB primitive across Track T is the **in-process
append-notify** over the ehdb#254 segment log (a generalization of the
ai-meta#130 append-notify already used for the WAL index).

---

## Cost (honest)

- **Track S:** mostly built; remaining is per-tier primary cutover + S1
  production disk format + tunable drivers — weeks to a couple months,
  incremental, already in flight.
- **Track T:** **~1–1.5 quarters** — materially less than a standalone broker
  (which was estimated at 1–3 quarters). No new service, no bus-consensus
  story; it reuses the `ConnectionHub` SSE fan-out, the server's affinity, and
  the DB command queue. The effort is dominated by getting the
  in-flight/redelivery/latency behavior right under load and the KEDA swap.
- EHDB durable-log multi-node HA is a **separate Track-S concern** (quarters);
  the transport does not depend on it.

---

## Open sub-decisions (need the user; not decided here)

1. **HA timing.** Accept single-node EHDB durable log at S1 primary (parity
   with today's 1-replica NATS store) and fund replication as a fast-follow,
   or gate S1 primary on multi-node durability? A durability posture, not a
   regression either way.
2. **KEDA-before-command-cutover — HARD ORDERING RULE.** The `prometheus`
   scaler (T2) must land and validate **before** the command-bus cutover (T4),
   or autoscaling breaks at cutover. This is a sequencing constraint, not a
   preference.
3. **Delivery-latency go/no-go budget — needs a number.** Set the acceptable
   drive-hop **p99** for the SSE feed. If T0/T1 cannot hit it on kind, T4 does
   not proceed and the broker fallback is reconsidered.

---

## First buildable slice — T0 (spec; NOT built)

**Proves:** the append → notify → push path works end-to-end in the noetl
stack, with **NATS still fully authoritative**, as an observed shadow — a
command notification travels server→worker over the SSE feed (backed by the
server's own command state), a lifecycle event travels worker→server→SPA, and
an EHDB in-process append-notify wakes a co-located drain on commit — all
comparison-only, changing no prod behavior, reversible by a flag.

**Exit criteria (all on kind, NATS authoritative throughout):**

- **Parity** — every command NATS delivered also arrived on the SSE shadow
  feed with a matching `event_id` (0 missed, 0 spurious).
- **Latency** — server-push→worker-recv p99 and EHDB commit→notify→drain p99
  captured as evidence against the open latency budget.
- **Reversibility** — `NOETL_SHADOW_PUSH=off` ⇒ byte-identical `/metrics` and
  behavior; the worker runs on NATS alone.
- **Boundary** — the server holds SSE connections + its own command state
  only; zero EHDB reads/writes; the append-notify is consumed by a co-located
  data-plane drain only.
- **No prod/GKE change; kind-only.**

T0 is a `noetl/server` + `noetl/worker` change reusing
`gateway/src/connection_hub.rs` as the fan-out template. It opens per-round
sub-issues under the umbrella when it goes to build.

---

## Related

- Program umbrella: [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
- Storage program: [ehdb#241](https://github.com/noetl/ehdb/issues/241)
  (completion), [ehdb#254](https://github.com/noetl/ehdb/issues/254) (durable
  event-log backend), [ehdb#234](https://github.com/noetl/ehdb/issues/234)
  (integration umbrella).
- [RFC: EHDB Completion Program — Coupling + Storage Substrate](RFC-Server-EHDB-Coupling-and-Storage-Substrate)
  — the loose-coupling decisions the transport split preserves.
- [Roadmap](Roadmap) — Track S is Phases 6–10.
- [RFC: External EHDB Driver](RFC-External-EHDB-Driver) — the outward-facing
  read driver (distinct concern; not the NATS transport).
