# Program: EHDB Layered Platform (L0→L3) — NATS Takeover is L1

**Status: L0.1–L0.7 MERGED to `main` (2026-07-17); D2–D10 + L1/L2/L3 ahead.** This
page tracks EHDB's evolution into a layered platform. The **NATS takeover is
now L1** of that platform, not the whole program — it sits on an **L0
noetl-native replicated object store** that provides durability/replication.

### L0 build status (dataset D1, the event log)

New self-contained crate `crates/ehdb-l0` — **noetl-native object store**: the
immutable parts, ClickHouse-style manifest, sparse index, and replication are
implemented in-crate (extending the #254 durable-segment store), over a
**pluggable `DurableSubstrate` byte-sink** (local filesystem now — noetl's own
store on disk / a PVC / a block device). It is **not** MinIO or an external S3
server; noetl never delegates the manifest/index/replication to a third-party
product. All additive + shadow, kind/local, no NATS, no prod.

| Slice | What | Status |
| :-- | :-- | :-- |
| **L0.1** | immutable parts + meta-catalog (manifest + sparse index) + hot-local/durable-async tiering + cold-load | **MERGED** ([#273](https://github.com/noetl/ehdb/pull/273), `05f4d5c`) |
| **L0.2** | fixed per-dataset inverted index (execution-id blooms) + index-first pruning | **MERGED** ([#278](https://github.com/noetl/ehdb/pull/278), `3c5e394`) |
| **L0.3** | background small→big merge/compaction | **MERGED** ([#278](https://github.com/noetl/ehdb/pull/278)) |
| **L0.5** | retention (drop-partition) + orphan reclaim/GC | **MERGED** ([#278](https://github.com/noetl/ehdb/pull/278)) |
| **L0.4** | columnar-per-field codec (payload isolated) | **MERGED** ([#278](https://github.com/noetl/ehdb/pull/278)) |
| **L0.6** | **N-way replication of immutable parts** (no consensus) | **MERGED** ([#279](https://github.com/noetl/ehdb/pull/279), `3eb2eff`) |
| **L0.7** | **dataset-generic engine** (`Dataset` trait + `L0Engine<D>`) — prerequisite for D2–D10 | **MERGED** ([#280](https://github.com/noetl/ehdb/pull/280), `bb05cf7`) |

`main` = `bb05cf7`; 52 tests green (fmt + clippy `-D warnings` + test, rustc 1.97.1).

**Replication** is noetl-native and **implemented** (L0.6): every immutable part
and the durable manifest is written write-once to N `DurableSubstrate` replicas;
`PartMeta.replicas: Vec<ReplicaLocation>` records every copy; reads fall back
across replicas; orphan-reclaim vacuums all of them. Immutable parts never
conflict ⇒ **no consensus / no Raft** (HDFS/block-replication). Proven: 24 events
→ 3 parts each replicated 3-way, then `replica-0` deleted → a fresh node
cold-loads from the survivors and reproduces the exact 24 records.

**Next:** D2 (command queue) — `impl Dataset` with sort key `command_id`;
enqueue / claim-by-id / unclaimed-scan modeled as a fold over immutable parts
(queue state is a projection; parts stay immutable). One dataset per slice on
the generic `L0Engine<D>`.

**Program umbrella:** [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
**Master RFC:** `docs/rfc/ehdb-layered-platform.md` in
[noetl/ai-meta](https://github.com/noetl/ai-meta). **L1 (streaming) detail:**
`docs/rfc/ehdb-nats-takeover-plan.md` (the (c) delivery design; its HA section
is superseded by L0).

---

## ⛔ PROGRAM INVARIANT — EHDB is NOT a general-purpose database

**EHDB is a noetl-centric internal store. It exists solely to hold the internal
information noetl requires to operate, over a FIXED set of predefined
datasets** (below). It is not a hosted/user-facing DB. Binding on every layer:
optimize for noetl's known access patterns; **no arbitrary schemas, no SQL DDL,
no cost-based query planner, no secondary indexing on arbitrary columns, no
multi-tenant hosted-DB surface**; **business/domain data is never in EHDB**.
This invariant **shrinks each layer's design** — it is the guardrail against
scope creep. The external Flight-SQL surface (#178/#184) is a **read-only
export** of noetl's own data, not a general DB.

**The fixed dataset set (the whole scope):** D1 event log (`noetl.event`) ·
D2 command queue (`noetl.command`/`outbox`) · D3 execution/projection
read-models · D4 KV/coherence (chain heads, exec descriptors, circuit, leases,
cursors) · D5 object/blob (state shards, result tier, Arrow-IPC) · D6
vector/RAG · D7 catalog (`noetl.catalog`) · D8 runtime registration
(`noetl.runtime`) · D9 system-WASM store · D10 provider facts (#189). Each has
a **fixed schema, fixed sort key, and fixed access patterns**. Secret values
(`noetl.credential`/`keychain`) and all business data stay out of EHDB.

---

## The reframe

"Remove NATS" kept hitting the same wall — durability, replication, HA — and
the prior (c) design ended in a deferred, quarters-long **per-shard Raft**
("T-RF") to give the writer HA. That is the wrong layer to solve durability.
The program is restructured into **four layers**, with **all
storage/durability/replication in the bottom layer**:

| Layer | Role | Analog | On |
|---|---|---|---|
| **L0** | **Replicated object store** — durable, replicated, immutable-part storage + index | VictoriaMetrics/Logs engine **over** S3/GCS-grade object storage | the object store |
| **L1** | **Streaming / subscriptions** — the NATS takeover (event log, ordering, delivery) | NATS JetStream / Kafka | L0 |
| **L2** | **KV** — coherence state, leases, cursors | Redis / NATS-KV | L0 |
| **L3** | **Append-log SQL** — queries over event/log columns | Postgres / ClickHouse / LogsQL | L0 |

**Build L0 first** (explicit sequencing). L1/L2/L3 are undurable without it.

**L0 resolves the HA debate.** Durability + replication come from a replicated
**object store** (multi-region / erasure-coded), so a per-shard writer's local
data is a **hot cache**, not the source of truth. Writers become **fungible**
(any node cold-loads sealed parts from L0 and resumes) — the per-shard **Raft
build (T-RF) is retired**. What remains at L1 is a lightweight **ordering
lease** (who sequences shard N now), not consensus over a replicated log.

---

## L0 design — on the VictoriaMetrics / VictoriaLogs model

**Adopt VM's engine principles** (well-documented, open source): buffered
in-memory writes → flush to **immutable parts** → **background tiered merge**
(small→big, per-partition) → **inverted index (IndexDB) queried first** to
prune → **columnar on-disk** with high compression. VictoriaLogs is the closer
reference for EHDB's event/log data: **per-field columnar** (each field its own
column + a **bloom filter** pre-filter), **streams** grouping, per-day
partitions.

**Honest departure — VM keeps the hot path on LOCAL DISK.** In open-source VM
*and* VictoriaLogs, object storage is **backup-only** (`vmbackup`); a native
object-storage tier for live parts is an **unbuilt roadmap item** even for
VictoriaLogs ([VictoriaLogs#48](https://github.com/VictoriaMetrics/VictoriaLogs/issues/48)),
and VM's own durability is local disk × cluster replication + backup. So EHDB
L0 = **VM's engine + a live object-store durability tier VM does not itself
ship**. That is the plan and it resolves our HA debate — but it is **net-new
engineering beyond VM**, the highest-risk L0 piece, not a copy of a proven
model.

**Hot-local / durable-async composite (the low-latency key):**

```
append → in-memory buffer (served immediately)
       → sealed immutable part on LOCAL disk (hot tier, fsync)
       → async uploader → REPLICATED OBJECT STORE (durable/replicated tier)
read  → merge { buffer, local parts, object-store parts }
```

The hot path never blocks on object-store latency (writes/recent reads hit
RAM + local parts, single-digit ms); the upload is background. **Durability-
window knob:** VM buys speed by not fsyncing per append (loses the last few
seconds on hard crash) — acceptable for metrics, **not** for a source-of-truth
event log. EHDB's #254 already **fsyncs per append**; keep that (posture A) for
L1's log, allow VM-style buffered flush (B) for derived/metrics tiers.

**Generalize by data type — don't force blobs into the metrics layout:**
append/event data → VictoriaLogs columnar+bloom; KV → small parts + index;
metrics → VM TSID+Gorilla+zstd; **blobs → content-addressed object mapping**
(bytes whole in the object store, L0 holds metadata+pointer only — Phase-8's
object tier already is this).

**ClickHouse-style meta-catalog (table format over object storage).** VM writes
the parts but doesn't give a good pointer catalog over object storage. Because
datasets are predefined, L0 adds a **ClickHouse-MergeTree-style** catalog (like
Iceberg/Delta manifests, but fixed-schema): per dataset, (1) a **manifest** —
one row per immutable part `{ part_id, partition, min_key, max_key,
record_count, byte_size, object_store_uri }` (the pointer catalog VM lacks,
versioned), and (2) a **sparse primary index** per part (one entry per granule
over the fixed sort key → mark/byte-offset) + per-part min/max. **Lookup** (e.g.
D1 "events for execution E after seq S"): manifest-prune parts by partition +
min/max (zero I/O on non-matching parts) → binary-search the sparse index to the
granule → **ranged GET** only that block from the part's `object_store_uri` →
decode. A fixed compiled path per dataset — **no scan, no planner**. VM's
seal/merge writes the sparse index + appends a manifest version; the async
uploader records the object-store URI. This is what makes "recent = local part,
older = object store" transparent (same catalog, different URI).

**The noetl-only invariant CUTS scope** vs a general DB: no query planner (fixed
per-dataset resolution paths), no DDL (10 compiled-in schemas), **no general
inverted index** (only a few fixed per-dataset indexes on known dims — this
collapses the "biggest gap" below), no full-text over arbitrary fields, no SQL
engine (L3 = fixed reads + read-only export), no multi-tenant hosted-DB. It
shrinks every layer.

---

## Reuse — what EHDB already has vs the real gap

| L0 principle | EHDB today | Gap |
|---|---|---|
| Immutable parts | **Strong** — #254 immutable `seg-*.eslog` (8 MiB rollover), archivable/replicable | reshape segment→part, partition by day/shard |
| Buffered flush→parts | **Opposite** — #254 fsyncs per append | add the in-memory buffer→flush hot tier (posture knob) |
| Background merge (small→big) | **Weak** — has rollover + GC/retention, no merge | the merge engine (net-new) |
| Meta-catalog + index-first | **Weak** — offset index (seq→loc), not the manifest/sparse-index catalog | §meta-catalog (manifest + sparse index → pointer) + a **few fixed per-dataset** indexes (NOT a general IndexDB — invariant shrinks it); largest gap but bounded |
| Columnar per-field + blooms | **Partial** — Arrow columnar for result/state tiers; event log is row-framed | per-field columnar for the event tier |
| Object-store durability tier | **Partial (seam exists!)** — `durable_eventlog_shared.rs` ships segments to a shared store + cold-load; `ehdb-storage` S3/GCS adapters | the async uploader + read-merge + object-store-as-live-tier (§ high risk) |
| Blob content-addressed map | **Strong** — Phase-8 `ObjectBlobDriver` | wire as L0 blob shape |
| KV / projection | **Strong** — Phase-8 `KvStateDriver`, Phase-7 projection (primary merged) | latency tier / L3 wiring |
| Replication | **External (the plan)** — from the object store, not EHDB consensus | inherit from object store |

**Real net-new for L0:** (1) the **inverted index + index-first pruning**
(biggest gap), (2) the **small→big merge engine**, (3) the **object store as a
live async-durability tier** (beyond-VM) + columnar-per-field for events. The
immutable-part, blob, KV, projection, and shared-store-shipping pieces are
substantially present (#254 + Phase-7/8). A focused build, not from scratch.

---

## Re-sequenced roadmap + cost

**L0 (BUILD FIRST) — ~2–4 quarters** (a production storage engine):
L0.0 part model (reuse #254) · **L0.1 async object-store durability tier + read-merge + cold-load (first slice, highest-risk)** · L0.2 meta-catalog + fixed per-dataset indexes (§ — NOT a general IndexDB) · L0.3 merge engine (fixed per-dataset policy) · L0.4 columnar-per-field + blob shape · L0.5 retention-as-drop-partition.

**L1 (streaming / NATS takeover) — ~1.5 quarters, gated behind L0.** The (c)
one-hop delivery design **minus its HA section** (now L0's job): per-shard
ordering lease + change-feed + one-hop delivery + consumer-group/ack + KEDA
`prometheus` lag, over fungible writers. **Cheaper than before** — the
PVC/Raft work moved to L0. L1 cutover (delete NATS) only on a mature L0.

**L2 (KV) — ~1 quarter, gated.** Coherence + leases + cursors on L0. Reuse
Phase-8 `KvStateDriver`.

**L3 (fixed reads + read-only export) — ~1 quarter, gated. NOT a SQL engine**
(invariant cut): the fixed control-plane read queries over the Phase-7
projection read-models + the §meta-catalog, plus the #178/#184 read-only
Flight-SQL export. No planner, no DDL (down from ~2–3q — the SQL-engine ambition
is cut).

Multi-year program; L0-first because every layer above is undurable until L0
exists.

---

## First build slice — L0.1 (spec; NOT built) — replaces the old T0

**Async part-uploader + read-merge over local + replicated object store,
SHADOW, on #254 segments.**

**Proves:** a writer appends to a **local immutable part (fsync, hot,
single-digit ms)**, **asynchronously uploads sealed parts to a replicated
object store**, and **serves reads by merging local + object-store parts** —
so (a) the hot path never blocks on object-store latency, and (b) a **fresh
node with no local data cold-loads the parts from the object store and
reproduces the exact log** (the fungible-writer property that retires T-RF).
All shadow; the authoritative path is untouched.

**Exit criteria (kind):** **hot-path isolation** (append p99 with upload on ≈
off — async upload doesn't regress append latency); **durability** (every
sealed part lands in the object store, bounded upload lag); **cold-load
correctness** (a fresh empty-local store cold-loads from the object store and
reproduces the exact records + global sequence); **reversibility** (flag off ⇒
byte-identical); **boundary** (data-plane only, secret-free); **no prod/GKE**.

**Why this slice first:** it proves the novel, beyond-VM claim (object store as
a live durability tier at no hot-path latency cost) on which the HA resolution
and the whole layered bet depend. Prove the risky thing first.

---

## Decisions

**Locked (2026-07-15):** **PROGRAM INVARIANT — EHDB is noetl-internal-only,
fixed predefined datasets, NOT a general DB** (shrinks every layer); layered
platform, L0-first; L0 = **VM/VictoriaLogs write engine + ClickHouse-style
meta-catalog**; HA via **L0 object-store replication + L1 ordering lease**
(per-shard-Raft "T-RF" **retired**); **L3 is NOT a SQL engine** (fixed reads +
read-only export).

**Open (need the user):**

1. **L0 durability-window posture** — fsync-per-append (A) for the event log
   vs buffered flush (B) for derived/metrics tiers (recommend A for the log).
2. **The replicated object store backend** — GCS multi-region? S3 + erasure?
   in-cluster MinIO/Ceph? — now the platform's durability foundation.
3. **L1 latency budget** — the drive-hop p99 gating the L1 cutover (still a
   number).
4. **Sequencing confirmation** — L0 is a ~2–4 quarter build before L1 (NATS
   removal) can begin; NATS stays fully in place throughout L0.

---

## Related

- Master RFC `docs/rfc/ehdb-layered-platform.md`; L1 detail
  `docs/rfc/ehdb-nats-takeover-plan.md`.
- Program umbrella [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
- EHDB tiers L0 reuses: [Event-Log Core Engine](Design-Event-Log-Core-Engine),
  [Durable Event-Log Backend](Design-Durable-EventLog-Backend),
  [KV/Object/Vector (Phase 8)](Design-KV-Object-Vector-Engines-Phase-8),
  [Projection Read-Model](Design-Projection-Read-Model-Engine),
  [Performance & Load Testing](Design-Performance-and-Load-Testing).
- [ehdb#241](https://github.com/noetl/ehdb/issues/241),
  [ehdb#254](https://github.com/noetl/ehdb/issues/254),
  [ehdb#234](https://github.com/noetl/ehdb/issues/234).
