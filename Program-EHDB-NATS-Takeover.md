# Program: EHDB Layered Platform (L0→L3) — NATS Takeover is L1

**Status: DECISION + PLAN recorded (2026-07-15). Nothing built yet.** This
page tracks EHDB's evolution into a layered platform. The **NATS takeover is
now L1** of that platform, not the whole program — it sits on an L0 replicated
object store that provides durability/replication. Nothing has been built; no
prod/kind change made.

**Program umbrella:** [noetl/ai-meta#194](https://github.com/noetl/ai-meta/issues/194).
**Master RFC:** `docs/rfc/ehdb-layered-platform.md` in
[noetl/ai-meta](https://github.com/noetl/ai-meta). **L1 (streaming) detail:**
`docs/rfc/ehdb-nats-takeover-plan.md` (the (c) delivery design; its HA section
is superseded by L0).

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

---

## Reuse — what EHDB already has vs the real gap

| L0 principle | EHDB today | Gap |
|---|---|---|
| Immutable parts | **Strong** — #254 immutable `seg-*.eslog` (8 MiB rollover), archivable/replicable | reshape segment→part, partition by day/shard |
| Buffered flush→parts | **Opposite** — #254 fsyncs per append | add the in-memory buffer→flush hot tier (posture knob) |
| Background merge (small→big) | **Weak** — has rollover + GC/retention, no merge | the merge engine (net-new) |
| Inverted index, index-first | **Weak** — offset index (seq→loc), not value→id | **the biggest gap** — IndexDB + pruning + blooms |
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
L0.0 part model (reuse #254) · **L0.1 async object-store durability tier + read-merge + cold-load (first slice, highest-risk)** · L0.2 inverted index · L0.3 merge engine · L0.4 columnar-per-field + blob shape · L0.5 retention-as-drop-partition.

**L1 (streaming / NATS takeover) — ~1.5 quarters, gated behind L0.** The (c)
one-hop delivery design **minus its HA section** (now L0's job): per-shard
ordering lease + change-feed + one-hop delivery + consumer-group/ack + KEDA
`prometheus` lag, over fungible writers. **Cheaper than before** — the
PVC/Raft work moved to L0. L1 cutover (delete NATS) only on a mature L0.

**L2 (KV) — ~1 quarter, gated.** Coherence + leases + cursors on L0. Reuse
Phase-8 `KvStateDriver`.

**L3 (append-log SQL) — ~2–3 quarters, gated.** LogsQL/ClickHouse-shaped reads
over columnar parts + inverted index; home of the #178 query interface.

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

**Locked (2026-07-15):** layered platform, L0-first; L0 modeled on VM/VictoriaLogs
principles (with the object-store departure); HA via **L0 object-store
replication + L1 ordering lease** — per-shard-Raft (T-RF) **retired**.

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
