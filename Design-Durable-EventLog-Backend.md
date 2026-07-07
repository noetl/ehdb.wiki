# Design: Durable Event-Log Backend (Phase 9 primary-serve prerequisite)

Status: **first slice landed** (2026-07-06). The durable **segment store +
crash recovery** is merged in `ehdb-reference::durable_eventlog`
([ehdb#253](https://github.com/noetl/ehdb/pull/253)) behind the
`EventLogStorageBackend` selector, disabled by default (`local_reference`
stays the default). Execution-affinity routing, the shared/object-store
tier, worker wiring, and kind soak are follow-up slices.

Tracks: [noetl/ehdb#254](https://github.com/noetl/ehdb/issues/254)
(durable-backend program + slice checklist) ·
[noetl/ehdb#241](https://github.com/noetl/ehdb/issues/241)
(completion program) ·
[Design: Event-Log Core Engine (Phase 6)](Design-Event-Log-Core-Engine) ·
[Prod Cutover Runbook §C](Runbook-Prod-Cutover-EventLog) (the durability
gate this resolves) · [Backend Configuration (Phase 10)](Backend-Configuration).

## Why this exists — the §C durability gate

The Phase-6 engine shipped the **contract** (`EventLogDriver`) and one
implementation, `LocalReferenceEventLogDriver`, over a **pod-local JSONL
file** (`local_reference`). That is correct and safe for `shadow` — a
derived, disposable mirror — but the Phase-6 design note and the
prod-cutover runbook both flag it as **not production-durable as the
authoritative store under `primary`**:

> *"Production hardening (segmented append files + a sparse offset index
> for O(log n) sequence seeks, compaction, and cross-node replication) is
> deferred to the primary-serve phase; the local-reference substrate is the
> reference implementation of the contract, not the production disk
> format."* — [Design: Event-Log Core Engine](Design-Event-Log-Core-Engine)

The runbook's **§C durability gate** is the hard blocker for Stage C
(primary cutover) and names two failures of the pod-local file:

1. **Restart durability.** A pod-local `emptyDir` log is lost on pod
   restart/reschedule. The authoritative event log cannot live on
   ephemeral pod storage.
2. **Multi-replica divergence.** If more than one pod on the flagged pool
   appends, each writes its own pod-local log → multiple divergent
   "authoritative" logs. It must be pinned to a single writer, or the
   backend must be shared.

This design builds a backend that is **durable** (survives restart) and
lays the groundwork for **coherent** (single-writer-per-shard). It is the
runbook's *"wait for a durable/shared EHDB log backend beyond
`local_reference`"* resolution option, made concrete.

## The boundary this preserves (unchanged)

Same as Phase 6: **event authorship is unchanged** — the gateway/server
remain the gatekeeper of *what* enters the log. This backend is the
disk-and-index *under* an append the producer already authorized. **Platform
event log only — never business data.** Secret-free outcomes.

## Storage medium + topology

Two axes: the **on-disk format** (this slice) and the **medium** it lives on
(a deployment decision — see *Assumptions* below).

### On-disk format — segmented append files + CRC framing + offset index

```
<store root>/
  seg-0000000000000001.eslog     append-only segment, rolls over at a size cap
  seg-0000000000000002.eslog     ...
```

Each **frame** in a segment:

```
| magic u32 (0xE5DB0001) | body_len u32 | crc32 u32 | body: JSON(SegmentFrame) |
        4 bytes               4 bytes       4 bytes          body_len bytes
```

`SegmentFrame` is one of `Event { global_sequence, execution_id,
transaction_id, payload }`, `ConsumerCreate { consumer }`, or `Ack {
consumer, sequence }` — events **and** durable-consumer state share the one
segment stream, so a single replay rebuilds the whole in-memory index
(including consumer cursors) from disk.

Why this shape over the incumbent single JSONL file:

- **Rollover** — a new segment starts once the active one would exceed a
  size cap (`DEFAULT_SEGMENT_MAX_BYTES` = 8 MiB); a single frame never spans
  two segments, so the offset index stays valid. A segment can be archived /
  GC'd / replicated as a unit without rewriting the whole log.
- **CRC + magic framing** — distinguishes a **torn tail** (a crash mid-append
  left a truncated frame at EOF → discarded on recovery) from **bit-rot** (a
  *complete* frame whose CRC/magic is wrong → a hard error, matching the
  incumbent JSONL log's reject-corrupt-records stance). This is the
  zero-loss recovery contract: every append that `fsync`'d before returning
  survives; a partial write that never returned success is discarded.

### In-memory offset index (bounded)

The store keeps, rebuilt on open:

- `events: Vec<(segment_id, byte offset)>` — index `i` locates the frame for
  global sequence `i + 1`. **O(1) locate by global sequence.**
- `by_execution: HashMap<execution_id, Vec<global_seq>>` — per-execution
  scope without a full scan.
- `consumer_acks: HashMap<consumer, acked_seq>` + `consumers_seen` — durable
  cursors.

The index holds **locations, not payloads.** A read locates the frame via
the index and **cold-loads** the payload bytes from the segment file on
demand. Index memory is `O(events)` in small fixed-size entries, **not**
`O(total payload bytes)` — the bounded-WAL-index property
[noetl/ai-meta#166](https://github.com/noetl/ai-meta/issues/166) chases (the
unbounded in-RAM WAL index that OOM'd the system pool).

## Durability guarantees

- **`fsync` per append.** `write_frame` appends the framed bytes then
  `sync_data()` before returning. The write is not acknowledged until it is
  on stable storage.
- **Crash recovery / replay on restart.** `open` lists the segment files in
  id order and replays each frame into the index. A torn tail (truncated at
  EOF) is discarded and the segment file is truncated to the last intact
  frame (idempotent — a second reopen sees a clean file). Replay-is-truth:
  the in-memory state is a pure function of the durable segments.
- **Zero-loss bar.** Every event whose `append` returned survives a restart,
  verbatim, in order, with per-execution scope intact and the durable
  consumer cursor preserved. Proven directly by `exercise_durable_recovery`.

## Semantics parity with the incumbents

`DurableEventLogDriver` implements the **same `EventLogDriver` trait** as
`LocalReferenceEventLogDriver`, so it is a drop-in behind the contract:

| Property | Guarantee |
|---|---|
| Global ordering | monotonic, **gapless from 1** (`next = events.len() + 1`) |
| Per-execution scope | `by_execution` index; scoped ordered reads |
| Tail / subscribe | durable consumer, created on first pull |
| Offset / ack | explicit `ack`-after-materialize, persisted `Ack` frame; cursor never moves backward |
| Append-only + immutable | frames never mutated; segments append-only |
| Replay is truth | in-memory index rebuilt from segments on open |

A dedicated test drives the **same op sequence** through both the durable
and local-reference drivers and asserts identical observable results
(sequence, `created_stream`, `log_record_count`, scan order, per-execution
scope).

## Single-writer-per-shard (execution-affinity — a later slice)

Coherence under multiple replicas needs exactly one writer per shard. The
plan (per runbook §C and the
[noetl/ai-meta#166](https://github.com/noetl/ai-meta/issues/166)
execution-affinity work — XxHash64 `ShardConfig::owns` ownership) is to make
each shard owned by exactly one replica = its sole writer, with reads routed
to the owner or **cold-loaded** from the durable segments on a miss.

**This slice assumes the caller is the shard owner** (single writer) and
does not wire affinity routing — that is the next slice. The segment format
+ recovery here is exactly *what a shard owner writes and what a cold-load
reads*, so the routing layer sits cleanly on top without reworking the disk
format. The driver holds the store open behind a mutex (the owner keeps its
index resident for O(1) locate); a genuine from-disk replay is a fresh
`open` over the same root — what a pod restart or a new owner cold-loading a
shard does.

## Backend selection (Phase-10 surface)

A new **storage-backend** axis, orthogonal to the Phase-10
[Backend Configuration](Backend-Configuration) `TierMode`
(`off`/`shadow`/`primary`) axis:

| Axis | Env var | Values | Meaning |
|---|---|---|---|
| Tier mode | `NOETL_EHDB_EVENTLOG` | `off` / `shadow` / `primary` | *Whether* EHDB serves the event-log tier |
| Storage backend | `NOETL_EHDB_EVENTLOG_BACKEND` | `local_reference` / `durable_segment` | *Which durable engine* serves when it does |

`EventLogStorageBackend::from_raw` is **fail-safe**: only the exact token
`durable_segment` selects the durable backend; unset / empty / unrecognised
→ `local_reference` (the default). So an unknown value never silently
changes the authoritative store, and **nothing changes until an operator
opts in.** Coexistence + migration from `local_reference` is a
forward-only cutover: run `durable_segment` as the primary backend on a
durable medium; the `local_reference` log stays readable for the shadow
window.

## CLI

`ehdb-local-reference` gains `durable-eventlog-recovery --root <dir>
[--consumer <name>]` — the crash-recovery drive: append a deterministic
event set + ack a durable-consumer cursor, **reopen a fresh driver over the
same root (simulated pod restart)**, and prove zero-loss + gapless ordering
+ per-execution scope + payload fidelity + durable-cursor survival. Exit 0
only when `DurableRecoveryReport::recovered()` holds. Example output:

```json
{"driver":"ehdb-durable-segment","recovered":true,
 "report":{"appended":3,"zero_loss":true,"ordering_ok":true,"scope_ok":true,
 "payloads_match":true,"cursor_survived":true,"pending_after_restart":2,
 "divergence":null}}
```

## Assumptions where the deploy/storage substrate is unclear (flag for the user)

The **on-disk format is durable**; where that format *lives* is a
deployment decision the runbook §C leaves open. The two viable media, with a
recommendation:

- **PVC-backed volume (recommended for bootstrapping).** Mount a
  PersistentVolume on a **single-writer StatefulSet-style pod** and point the
  store root at it. Simplest path to durability-that-survives-restart with a
  single writer; the segment format is unchanged. **Open assumptions:** PVC
  availability + a `ReadWriteOnce` class on the target cluster, and pinning
  the event-log-owning pool to a single writer (the system pool has run at 1
  **and** 2 replicas historically — §C A4).
- **Object-store-backed segments (the self-sufficiency end-state).** EHDB's
  own durable object tier (Phase 8 object engine) holds the segments so they
  are shared + cold-loadable by a new owner, aligning with the
  [#166](https://github.com/noetl/ai-meta/issues/166) Feather-state-shards-in-
  object-store + cold-load-on-miss machinery. **Tension:** EHDB aims to
  *replace* the external object store, so long-term the segments live on
  EHDB's own object tier — but for bootstrapping, a PVC (or the existing
  object store) is the pragmatic path. **Open assumptions:** object-store
  creds / workload-identity for the owning pool; the cold-load-on-miss read
  path is a later slice.

**Recommendation:** land the segment store + crash recovery now (this
slice, PVC-friendly since it is just a directory of files), then add the
execution-affinity single-writer routing + the shared object-store tier as
the next slices, so a PVC deployment can be validated on kind before the
shared-tier work.

**Scope note (deliberate).** This slice does **not** dedupe by
`transaction_id` (the incumbent JSONL transaction log rejects duplicate
transaction ids; the durable event store treats `transaction_id` as opaque
per-event metadata). Producer-side exactly-once by transaction id, if
required, is a follow-up — the real producer path assigns unique ids, and
the durability/ordering/scope contract this slice delivers does not depend
on it.

## Remaining durable-backend slices

1. **Segment store + crash recovery** — ✅ this slice
   ([ehdb#253](https://github.com/noetl/ehdb/pull/253)).
2. **Execution-affinity single-writer routing** — reuse XxHash64 ownership
   so each shard has exactly one writer; reads route-to-owner or cold-load.
3. **Shared / object-store segment tier** — segments on a shared durable
   medium (PVC → EHDB object tier) with cold-load-on-miss for a new owner.
4. **Worker wiring** — `NOETL_EHDB_EVENTLOG_BACKEND=durable_segment` resolved
   in `worker-rust src/ehdb`, `ehdb-selfcheck` durable verb in the image.
5. **Kind soak** — in-cluster dual-run + restart soak on `kind-noetl`.
6. **Prod-durability sign-off** — the §C gate cleared: durable + single-
   writer proven, then Stage C is unblocked (still user-gated, per tier).

## Related

- [Design: Event-Log Core Engine (Phase 6)](Design-Event-Log-Core-Engine)
  — the contract this backend implements.
- [Prod Cutover Runbook §C](Runbook-Prod-Cutover-EventLog) — the durability
  gate this resolves.
- [Backend Configuration (Phase 10)](Backend-Configuration) — the tier-mode
  axis this storage-backend axis is orthogonal to.
- [Roadmap](Roadmap) — Phase 9 primary-serve trajectory.
