# RFC: Server↔EHDB Coupling (Loose) + EHDB as Pluggable Storage Substrate

Status: **Proposed — up for review** (2026-07-05)
Author: Claude (ai-meta). Reviewer requested: Codex.
Tracks: [noetl/ehdb#234](https://github.com/noetl/ehdb/issues/234)

This RFC captures two related architecture decisions on how EHDB couples
to the NoETL server tier, and where EHDB sits under NoETL's storage
tiers in the final implementation phase. It is grounded against the
current [Architecture](Architecture) and [Roadmap](Roadmap) pages —
**Phase E (system WASM store + RAG retrieval) is complete (2026-07-05)**;
[Phase 6 (PostgreSQL Replacement Path)](Roadmap) and
[Phase 7 (Dependency Collapse Path)](Roadmap) are the roadmap ahead. It
adds a **Phase 8 (Pluggable Storage-Substrate Interface)** for Decision 2.

Both decisions restate the same boundary the wiki already enforces:

```text
gateway = gatekeeper
worker  = atomic compute
playbook = ephemeral blueprint
shared cache = state vehicle
event log = source of truth
```

EHDB is an **embedded, bounded data-plane** for worker/playbook/system
roles (in-process in `worker-rust` since the Phase B–D re-home); the
server/API/gateway tier is control-plane. Neither decision changes that.

---

## Decision 1 — Server↔EHDB coupling is LOOSE

**Decision: keep the NoETL server↔EHDB relationship loosely coupled.**
The server/API tier stays control-plane-only and stateless (the
stateless-server-edge shape from the off-server CQRS drive,
[noetl/ai-meta#115](https://github.com/noetl/ai-meta/issues/115)). EHDB
is bounded data-plane compute owned by the worker/playbook/system roles,
embedded in-process in `worker-rust`. The integration seam between the
two tiers is **the event log + the catalog/URN namespace**, not a wired
per-instance binding.

### What is rejected

- **Do NOT make the server API "also be an EHDB API."** The server does
  not grow a data-plane EHDB surface that clients call to read/write
  EHDB-backed domain data. Data-plane work stays on the worker/system
  pool under playbook policy.
- **Do NOT pin/map server instances 1:1 to EHDB instances.** No
  per-instance "this server owns that EHDB node" binding. That
  reintroduces state and affinity at the edge, couples the server's
  deploy/scale/failure domain to a storage node, and breaks independent
  horizontal scaling of the server tier — the exact opposite of what the
  off-server drive achieved.

### Why loose

- **Stateless, horizontally-scalable edge.** The server tier scales on
  request load independent of storage placement. Binding a server
  replica to an EHDB instance would re-pin state to the edge and cap
  server scale at storage-node count.
- **Independent failure/deploy/scale domains.** Server rollouts and
  EHDB rollouts stay decoupled. A storage-node event does not take a
  server replica with it, and vice versa.
- **The seam is already durable.** The event log is the append-only
  source of truth (NATS/object store today); the catalog/URN namespace
  is the logical name resolution surface. "Which cluster talks to which
  EHDB instance" is a **logical mapping resolved through URN
  resolution**, not a physical wire — so placement can change without
  re-deploying the edge.

### What the server MAY do

The server MAY expose a **thin EHDB control surface** — this is
control-plane, not a data plane:

- Health / readiness of the EHDB fabric.
- Publish / bind / resolve of **system-WASM library URNs** (the Phase E
  system store is manifest/catalog metadata, not bulk data-plane
  payload).
- Catalog / URN resolution.

For data-plane retrieval (RAG search, domain record read/append, stream
drain), the server **ROUTES** the request to the worker/system pool over
the drive. It MUST NOT embed an EHDB data plane in its own process.

### The one tighter-coupling exception

There is a single case where a tighter read path is defensible: an
**ultra-low-latency control-plane read**, or a **single-node
deployment** where the hop is pure overhead. The answer there is a
**control-plane read cache on the server**, not making the server the
EHDB data plane:

- A read-through/read-only cache of control-plane resolvable data
  (catalog, system-WASM manifest resolution, readiness) preserves the
  boundary — the server is still not the authoritative data-plane
  reader/writer, and workers still own data-plane compute.
- It removes the hop for the hot read without pinning a server replica
  to an EHDB node.

This is an **explicit exception, not the default.** A proposal that
reaches for it must say why the loose default is insufficient for that
specific read path.

---

## Decision 2 — EHDB as a pluggable storage substrate (final phase)

**Decision: in the final implementation phase, EHDB becomes the default
substrate under NoETL's event-log, KV, and object/blob tiers — replacing
NATS JetStream, NATS KV, and the external object store — behind a
storage-abstraction/driver interface that keeps every tier pluggable.**

This is the mechanism form of the roadmap's
[Phase 7 (Dependency Collapse Path)](Roadmap) intent ("replace NoETL's
ordinary platform dependence on PostgreSQL, NATS JetStream, external
object-store abstractions, Qdrant, and ClickHouse with EHDB-owned
capabilities"), stated as a concrete contract and added as
**Phase 8** on the Roadmap.

### Pluggability is a hard requirement — EHDB is the default, not a lock-in

Operators MUST still be able to back each tier with the existing engines
per deployment. The substrate is selected per tier, not globally:

| Tier | Default (final phase) | Must remain selectable |
|---|---|---|
| Event-log driver | EHDB | NATS JetStream |
| KV driver | EHDB | NATS KV |
| Object / blob driver | EHDB | External object store (GCS/S3), Postgres |
| Vector driver | EHDB | Qdrant |

EHDB being the default is a convenience + consolidation win (one durable
fabric instead of five dependencies), **not** a requirement to run
NoETL. A deployment can keep JetStream for the event log and EHDB for
vectors, or any other per-tier mix.

### Reconciliation: "EHDB never writes the event log" is a data-plane rule, not a substrate rule

The Phase C/D/E invariant — *EHDB is a derived, auxiliary consumer that
never writes back to `noetl.event`; the NoETL event log stays the
append-only source of truth* — is about the **data plane**: the RAG /
system-store / stream-drain helpers must not fabricate or mutate
event-log entries. That rule is unchanged and unaffected by Decision 2.

Decision 2 is about the **storage substrate** — the backend the event
log is *persisted on*. These are different layers and do not conflict:

- **Substrate is swappable.** JetStream today; EHDB (default) or any
  selected driver in the final phase. This is a durability/backend
  choice.
- **Event-log semantics are invariant.** Append-only, immutable, replay
  is the source of truth — identical regardless of which driver stores
  the bytes.
- **The data plane never authors events.** RAG/system-store/retrieval
  helpers read and write their own private fabric; they never write the
  event log, on any substrate.

So "EHDB becomes the substrate the event log is persisted on" is fully
consistent with "the EHDB data plane never writes the event log." The
first is the disk under the log; the second is a rule about who may
append records to the log. EHDB-as-substrate stores the append-only log
faithfully; it does not grant the data plane a back-door writer.

### Roadmap position and shape

This lands **after** the current Phase E-complete state, as a **large,
staged migration** behind the driver interface:

- A storage-abstraction layer with **per-tier backend selection**
  (event-log driver, KV driver, object/blob driver, vector driver).
- Each tier cuts over independently, with dual-run verification and a
  documented rollback per Phase 6/7 discipline.
- Kind validation precedes every containerized rollout; no big-bang
  substrate swap.

See the new **Phase 8 (Pluggable Storage-Substrate Interface)** entry on
the [Roadmap](Roadmap).

---

## What this means for server / worker / gateway

| Component | Decision 1 (coupling) | Decision 2 (substrate) |
|---|---|---|
| **server / API** | Control-plane only, stateless. MAY expose a thin EHDB control surface (health, system-WASM publish/bind/resolve, catalog) and route data-plane retrieval to the pool. MUST NOT embed an EHDB data plane or pin 1:1 to an EHDB instance. Exception: a control-plane read cache for an ultra-low-latency / single-node read path. | Selects the per-tier storage driver (config); reads/writes the event-log/KV/object tiers through the driver interface, same control-plane semantics on any backend. |
| **worker / playbook** | Owns EHDB data-plane compute in-process (`worker-rust src/ehdb`). Bounded, stateless, disabled-by-default, control-plane-guarded. Unchanged. | Data-plane helpers keep their event-log-authoritative rule on any substrate; ingest writes only the private EHDB fabric, never `noetl.event`. |
| **gateway** | Gatekeeper only. Control-plane role in the embedded policy; denied all EHDB data-plane capabilities. Unchanged. | No direct substrate access; unaffected. |

---

## Related

- [Architecture](Architecture) — *NoETL Execution Model Fit*, *Embedded
  NoETL Roles*, *Architecture Decision: Rust-first EHDB worker
  integration*.
- [Roadmap](Roadmap) — Phase 5 (integration, A–E complete), Phase 6
  (PostgreSQL replacement), Phase 7 (dependency collapse), Phase 8
  (pluggable storage-substrate interface — added by this RFC).
- [noetl/ehdb#234](https://github.com/noetl/ehdb/issues/234) — EHDB↔NoETL
  integration umbrella.
- [noetl/ai-meta#115](https://github.com/noetl/ai-meta/issues/115) —
  off-server CQRS drive / stateless server edge (the shape Decision 1
  preserves).
