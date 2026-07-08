# Design: Performance & Load Testing

Status: **Phase 1 landed** (2026-07-08). The engine micro-benchmarks are
merged in `ehdb-reference::benches::engine_micro`
([noetl/ehdb#261](https://github.com/noetl/ehdb/issues/261)), with a
committed baseline captured on a dev box (below). The in-cluster
end-to-end load layer and the EHDB-vs-incumbent head-to-head are the next
phase, pending scoping.

Tracks: [noetl/ehdb#261](https://github.com/noetl/ehdb/issues/261)
(perf/load-test workstream) ·
[noetl/ehdb#241](https://github.com/noetl/ehdb/issues/241)
(completion program) ·
[Design: Event-Log Core Engine (Phase 6)](Design-Event-Log-Core-Engine) ·
[Design: Durable Event-Log Backend](Design-Durable-EventLog-Backend)
(the durability work these benches quantify) ·
[Roadmap](Roadmap).

## Goals

Give EHDB a repeatable performance signal so its founding claim — *fixing
NoETL's event-sourcing log bottleneck* — is measured, not asserted. Three
concrete goals:

1. **Quantify the event-log bottleneck fix.** Put a number on the durable
   event-log tier against the incumbent it replaces (the
   **PostgreSQL + NATS JetStream** log-and-store path). The headline
   question: *how much throughput and tail-latency headroom does EHDB's
   durable event-log/replay path buy over the incumbent on the same
   append + replay workload?*
2. **Catch regressions in-engine, cheaply.** Deterministic Rust
   micro-benchmarks per tier that run in CI-adjacent time and fail loudly
   when a change moves append latency, replay speed, or fold rate.
3. **Set SLO targets** the prod-cutover runbooks can gate on — per-tier
   throughput / latency budgets, confirmed by the platform owner rather
   than pulled from thin air.

### The boundary this respects

Platform data only. Every payload in these benches is a synthetic,
secret-free platform event / KV entry / object / vector — never business
data. EHDB serves NoETL's internal platform tiers (event log, projections,
platform KV/state, platform artifacts, catalog embeddings); tenant data
stays in real business DBs behind playbook connectors. See
[RFC](RFC-Server-EHDB-Coupling-and-Storage-Substrate).

## The two test layers

Performance evidence comes in two layers with very different reliability.

### Layer A — engine micro-benchmarks (Rust, deterministic) — **this phase**

In-process [criterion](https://github.com/bheisler/criterion.rs) benches
that drive each engine tier directly, no NATS, no Postgres, no cluster.
Seeded payloads, fixed workload sizes, isolated temp dirs. This is the
**reliable signal**: same box, same seed, same numbers, run-to-run. It
isolates the engine's own cost (append + fsync, replay, fold, cosine)
from everything around it.

Entry point:

```bash
cargo bench -p ehdb-reference --bench engine_micro
# a single tier:
cargo bench -p ehdb-reference --bench engine_micro -- eventlog
cargo bench -p ehdb-reference --bench engine_micro -- vector
```

### Layer B — in-cluster end-to-end load (kind) — **next phase, design only**

Drive real traffic through the worker's live `emit_event` / KV / object
paths in the local kind cluster with the `NOETL_EHDB_*` shadow/primary
flags armed, then read the `noetl_ehdb_*` runtime metrics (append counts,
outcome labels, `last_ok`, degraded gauges) and end-to-end latency. This
is where the **EHDB-vs-incumbent head-to-head** lives: the same drive
workload run with the event-log tier served by (a) the incumbent
Postgres+JetStream path and (b) EHDB durable-primary, comparing sustained
event throughput and replay/recovery time.

Layer B is **directional, not authoritative.** The podman-machine VM that
backs kind on developer hardware is resource-constrained and flaky under
sustained load (CPU-starved builds, swap pressure, occasional pod
evictions — see the kind-validation history). It is good enough to show
*shape* (EHDB keeps up / pulls ahead / falls behind) and to exercise the
real metric wiring, but the absolute numbers carry a wide error bar. When
Layer A and Layer B disagree, **Layer A wins** for engine-cost claims;
Layer B is trusted for integration behavior (does the shadow mirror fire,
do metrics advance, does recovery complete) rather than for precise
throughput.

The head-to-head against a *production-representative* Postgres+JetStream
(managed Cloud SQL sizing, real network) is a GKE-side exercise and is out
of scope until the platform owner scopes it — this page designs it but
does not run it.

## Metrics per tier

What each tier's benches report, and why it matters.

| Tier | Metrics | Why |
| :-- | :-- | :-- |
| **Event-log** | append throughput (ev/s), single-append latency incl. `fsync`, durable-vs-local delta, segment-rotation overhead, cold-replay speed (ev/s) | The headline. Append latency is `fsync`-bound and sets the single-writer-per-shard ceiling; replay speed bounds pod-restart recovery time. |
| **Projection** | fold/materialize rate (ev/s), checkpoint-advance/read cost | Read-model build rate off the event-log tail — the PostgreSQL-materializer replacement. |
| **KV** | put / get / bucket-scan / CAS-check rates | Platform NATS-KV state tier (circuit records, spool state). |
| **Object** | content-addressed put (small + large blob) throughput (MiB/s), get-verify, locate, list | Platform artifact / result-tier externalization. Large-blob put is bytes-moved-per-sec; small ops are registry-bound. |
| **Vector** | upsert latency, cosine top-k query latency at a few catalog sizes | Platform RAG / catalog-embedding tier. |

Across tiers the same three shapes recur: **throughput** (ops or events
per second on a sustained workload), **latency** (p50/p95/p99 per single
op — criterion reports the confidence interval; the median is the p50
proxy and the high bound approximates p95/p99 at this sample size), and
**cost-vs-size** (how a per-op cost scales as the store grows — the
property that separates a bounded-index engine from a replay-per-op
reference driver).

### A caveat that shapes every number: the reference drivers replay per op

Each `LocalReference*` driver is the **correctness reference
implementation of its driver contract**, not a production-serving engine.
Every operation reopens the pod-local JSONL log and **replays it in full**
to rebuild in-memory state, so every op is `O(n)` in the current log size
and an `N`-op sequence is `O(N²)`. That is correct for `shadow` mode (a
derived, disposable mirror the incumbent still fronts) but it means the
reference throughput numbers **degrade as the store grows** — a property
these benches surface deliberately.

The `durable_segment` event-log backend (`DurableEventLogDriver`) is the
opposite: a bounded in-memory offset index over CRC-framed append
segments, `fsync`-per-append, `O(1)` amortized append. **Only the
event-log tier has a durable backend today.** The KV / object / vector
tiers are still reference-only — their numbers below are shadow-mode
figures, not primary-serve figures.

## Baseline — first data point (2026-07-08)

**Hardware / environment (a dev box, not a benchmark rig):** Apple M1 Max,
10 cores, 32 GiB RAM, macOS 26.3.1, APFS SSD, `rustc` 1.92.0, criterion
0.5, `sample_size = 10`. Benches ran on the macOS host directly (not the
podman VM), so `fsync` lands on the local APFS SSD. Treat these as an
order-of-magnitude baseline + a regression tripwire, **not** a datacenter
projection — a Cloud SQL / PVC-backed prod path will differ (usually
slower `fsync`, faster aggregate via sharding).

### Event-log — the headline (local_reference JSONL vs durable_segment)

| Benchmark | local_reference | durable_segment | Read |
| :-- | --: | --: | :-- |
| sustained append, K=200 (fresh store) | 143 ev/s | **260 ev/s** | durable **1.8×** |
| sustained append, K=1000 (fresh store) | 96 ev/s | **255 ev/s** | durable **2.7×** |
| single append @ store size 100 | 9.3 ms | — | local rises with size |
| single append @ store size 1000 | 15.9 ms | **3.99 ms** | durable **4× faster** |
| single append @ store size 5000 | — | **3.87 ms** | durable **flat** |
| segment rotation, K=1000 (8 MiB seg) | — | 257 ev/s | baseline |
| segment rotation, K=1000 (16 KiB seg, ~many rotations) | — | 251 ev/s | **~2% overhead** |
| cold replay open, 5000 events | — | 27.1 ms | **≈185 K ev/s** |

Reading the headline:

- **Durable is faster *and* safer at sustained append.** The naive
  expectation ("durable pays `fsync`, so it's slower") is wrong here: the
  `local_reference` driver re-reads and replays the whole JSONL **twice**
  per append, so it's `O(n)` per op and collapses as the log grows
  (143 → 96 ev/s from K=200 → K=1000, and single-append 9.3 → 15.9 ms from
  size 100 → 1000). Durable holds a bounded index and stays flat
  (~3.9 ms/append at both size 1000 and 5000).
- **Durable append is `fsync`-bound at ~3.9 ms → ~256 appends/s** on this
  SSD. Sustained (255 ev/s) and single-op (3.87–3.99 ms) agree, confirming
  the ceiling is the per-append `sync_data()`, not CPU. This is the
  single-writer-per-shard limit; aggregate scales with shard count, and
  group-commit (batched `fsync`) is the obvious lever if a single shard
  must exceed ~256/s.
- **Segment rotation is cheap** — ~2% throughput cost even when forced
  every ~40 events (16 KiB segments) vs the default 8 MiB. Rollover is not
  a scaling concern.
- **Cold replay is fast** — ~185 K events/s to scan segments, verify CRCs,
  and rebuild the offset index. A 100 K-event shard recovers in ~0.5 s;
  this bounds pod-restart recovery time.

### Projection

| Benchmark | Result |
| :-- | --: |
| fold/materialize, 500-event batch | 1.48 K ev/s |
| fold/materialize, 2000-event batch | 1.50 K ev/s |
| checkpoint read @ 1000 applied | 4.2 ms |

Fold rate is flat per-event (~1.48 K ev/s) — one JSONL reopen amortized
over the batch. This is the reference driver; a native projection engine
target should be higher.

### KV (reference driver, at store size 1000)

| Benchmark | Result |
| :-- | --: |
| put sustained, K=200 | 167 put/s |
| put sustained, K=1000 | 120 put/s (degrades with size) |
| get | 5.2 ms (~192/s) |
| bucket scan (prefix, limit 128) | 5.9 ms (~168/s) |
| CAS-check (create-only conflict) | 5.2 ms (~191/s) |

All KV ops are reopen-bound at ~5 ms at size 1000; put degrades with size
(the `O(n²)` reference property).

### Object (reference driver)

| Benchmark | Result |
| :-- | --: |
| put small (4 KiB) | 5.9 ms (~680 KiB/s) |
| put large (1 MiB) | 13.7 ms (**≈73 MiB/s**) |
| get-verify small @ 200 | 1.1 ms (~900/s) |
| locate @ 200 | 1.1 ms (~920/s) |
| list prefix @ 200 | 1.2 ms (~857/s) |

Large-blob put moves bytes at ~73 MiB/s (blob write + SHA-256 digest
bound) — the real throughput story for the result-tier externalization
path. `get-verify` reads the blob back and re-hashes it (integrity
check), so it is heavier than a raw read would be, by design.

### Vector (reference driver, dim=1536, model text-embedding-3-small)

| Benchmark | Result |
| :-- | --: |
| upsert @ catalog 256 | 143 ms (~7/s) |
| cosine top-k=10 @ catalog 128 | 28.9 ms (~35/s) |
| cosine top-k=10 @ catalog 512 | 115 ms (~8.7/s) |

The slowest tier per op, and the clearest "measured slower than expected"
finding — see below.

## Honest findings — what measured slower than expected

- **The vector reference driver is not a serving index.** At dim=1536 it
  re-parses the entire float-array JSONL on every op, so cost is
  `O(catalog × dim)`: a top-k query at catalog 512 already costs 115 ms,
  and query time scales ~linearly with catalog size (28.9 ms → 115 ms from
  128 → 512). Fine as a shadow correctness fixture; **not viable for
  primary serve.** A real vector index (HNSW / IVF, memory-resident) is
  future work — this is the tier furthest from a production backend.
- **The reference `O(n²)` sustained cost is real and large** — it is the
  entire reason the durable event-log backend exists, and these benches
  quantify it (durable 2.7× faster at K=1000 and the gap widens with N).
  The KV / object / vector tiers still carry this cost because they have
  no durable backend yet.
- **Durable append is `fsync`-ceilinged at ~256/s per writer.** Not slow
  for a single writer, but the per-append `sync_data()` is the throughput
  wall. If per-shard throughput must exceed a few hundred/s, group-commit
  (batch multiple appends behind one `fsync`) is the design lever — worth
  a follow-up if Layer B shows a single hot shard saturating.

## Proposed SLO strawman — for @alesha to confirm (NOT final)

A starting point, grounded in the baseline, framed **per shard** (the
durable event-log is single-writer-per-shard; aggregate = per-shard ×
`shard_count`). These are proposals to react to, not commitments.

| Tier / metric | Proposed target | Baseline (this box) |
| :-- | :-- | :-- |
| Event-log durable append, p99 latency | ≤ 10 ms | ~4 ms |
| Event-log durable append, sustained | ≥ 200 appends/s/shard | 255/s |
| Event-log cold replay | ≥ 100 K events/s | 185 K/s |
| Segment-rotation overhead | ≤ 5% of append throughput | ~2% |
| Projection fold | ≥ 1 K events/s/consumer | 1.48 K/s |
| KV / object / vector primary-serve | *deferred* — no durable backend yet | n/a |

Open questions for the platform owner:

1. Are the event-log targets right for the prod storage medium (PVC vs
   Cloud SQL vs EHDB object-tier shared segments)? `fsync` latency there
   will differ from local APFS.
2. Should projection / KV / object / vector get primary-serve SLOs now
   (implying native backends are on the roadmap), or stay shadow-only with
   the incumbent authoritative?
3. Is per-shard the right SLO unit, and what shard count does prod target?
4. Does Layer B need a production-representative Postgres+JetStream
   head-to-head before Stage-C cutover, or is the Layer-A engine delta +
   in-kind directional evidence sufficient?

## Harness & reproducibility

- **Determinism.** Payloads are generated from a fixed-seed xorshift64\*
  PRNG defined in the bench file (no `rand` dependency, no wall-clock, no
  `Math.random`), so a given box produces stable numbers run-to-run.
- **Isolation.** Every bench allocates a unique temp dir under a single
  bench root (`$TMPDIR/ehdb-engine-micro-bench`) and cleans it up; nothing
  leaks between tiers or persists after the run.
- **Workload shapes.** Realistic platform payloads: ~400-byte event
  envelopes, circuit-state KV entries, 4 KiB / 1 MiB blobs, 1536-dim
  embedding vectors. Sizes are `const`s at the top of each tier's bench so
  they're easy to scale.
- **Two measurement patterns.** *Sustained-batch* (fresh store, append K,
  report ev/s via `Throughput::Elements`) exposes the growing-log cost;
  *fixed-size single-op* (pre-load size S once, measure one op) gives a
  clean per-op latency at a known store size. Reads use the fixed-size
  pattern (non-mutating); writes use whichever the metric needs.
- **Reporting.** criterion emits the median + 95% CI per benchmark and
  writes HTML reports under `target/criterion/`. Capture the console
  `time:` / `thrpt:` lines into the session log; paste the baseline table
  (above) into this page as the first data point and diff future runs
  against it.
- **No engine changes for measurement.** All helpers are bench-local; no
  tier's semantics were altered to make a number look good. Where a tier
  measured slow, it's reported slow.

### Cost / runtime note

The full suite takes several minutes on the M1 Max, dominated by the
`O(n²)` sustained-append reference benches and the `fsync`-per-append
durable benches. `sample_size` is pinned to 10 to keep it tractable; the
vector tier uses a fixed-catalog single-op probe (rather than a sustained
loop) because a sustained `O(n²)` loop over 1536-float records needed
~220 s for 10 samples. Run a single tier (`-- eventlog`) for a fast
inner-loop check.

## Next phase

1. **Scope confirmation** from the platform owner on the SLO strawman and
   the head-to-head question above.
2. **Layer B harness** — a kind-side drive workload (reuse
   `automation/pft_sql_probe_v2` + a large-result drive) with the EHDB
   shadow/primary flags armed, a metrics-scrape + latency-capture wrapper,
   and a runbook for the EHDB-vs-incumbent A/B. Directional; podman-VM
   caveats documented inline.
3. **Group-commit spike** (conditional) if Layer B surfaces a single hot
   shard hitting the `fsync` ceiling.

## Related

- [Design: Durable Event-Log Backend](Design-Durable-EventLog-Backend) —
  the segment store + fsync + replay these benches measure.
- [Design: Event-Log Core Engine (Phase 6)](Design-Event-Log-Core-Engine)
  — the `EventLogDriver` contract both drivers implement.
- [Backend Configuration](Backend-Configuration) — the `NOETL_EHDB_*`
  surface Layer B arms.
- [Runbook: Durable Event-Log Prod Sign-off](Runbook-Durable-EventLog-Prod-Signoff)
  — the §C durability gate the SLOs feed.
- [Roadmap](Roadmap) · [Home](Home).
