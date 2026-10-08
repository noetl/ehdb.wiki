# Measures: the L0 engine

The first measurements of **`ehdb-l0`**, the engine on the production path. Numbers as of
**2026-10-08**; re-measure rather than quoting them.

```bash
cargo bench -p ehdb-l0 --bench l0_engine
cargo test  -p ehdb-l0 --test invariant_measures -- --nocapture
```

Methodology, hardware and the full table live in the repo at
[`docs/measures/l0-benchmarks.md`](https://github.com/noetl/ehdb/blob/main/docs/measures/l0-benchmarks.md).
Landed by [noetl/ehdb#381](https://github.com/noetl/ehdb/pull/381).

## Why these are the first

| crate | `.rs` files | bench files |
| :-- | --: | --: |
| **`ehdb-l0`** — the production engine | **88** | **0** |
| `ehdb-feed` | 36 | 0 |
| `ehdb-reference` — the *reference* model | 22 | **2** |
| `ehdb-service` / `-transaction` / `-catalog` / `-storage` | 3/3/2/2 | 1 each |

**82% of the workspace had no benchmark, and the production engine had none while the
reference implementation had two.** [Design: Performance and load
testing](Design-Performance-and-Load-Testing) measures `ehdb-reference`
(`cargo bench -p ehdb-reference`), so every number on that page is about the model. These are
about the engine.

⭐ **And the two agree where they overlap.** That page measured durable append as
"`fsync`-bound at ~3.9 ms → ~256 appends/s"; the production engine measures **3.749 ms →
267 appends/s** — within **4%**, from a different crate and a different harness. Two
independent instruments converging on one figure is the strongest form this evidence takes.

## Result 1 — the fsync is ~95% of posture-A write cost

| path | records/s | µs/record |
| :-- | --: | --: |
| posture A (`EveryAppend`) | **267** | 3749 |
| group commit (`CallerDriven`), batch 8 | **1 010** | 990 |
| group commit (`CallerDriven`), batch 80 | **5 450** | 184 |

**20.4x.** This is new — the reference page has no group-commit figure.

⚠ Group commit requires `engine.set_flush_policy(FlushPolicy::CallerDriven)`. `FeedWriter`
does; a bare `L0Engine` caller must too, and **without it batching costs *more*** (the batch
sync becomes a second fsync on top of the per-append ones).

## Result 2 — a read steps 15.6x per record at `seal_max_records = 1024`

| records on one index key | time | ns/record |
| --: | --: | --: |
| 10 | 711 ns | 71.2 |
| 100 | 5.52 µs | 55.2 |
| **900** | **49.1 µs** | **54.6** |
| **1 100** | **933.8 µs** | **848.9** |
| 2 200 | 1.888 ms | 858.3 |
| 4 400 | 3.760 ms | 854.6 |

**A 22% increase in length costs 19x.** Below `DEFAULT_SEAL_MAX_RECORDS` a key's records sit
in the in-memory active part; above it, in a sealed part on disk. Per-record cost steps
**15.6x** and is then **flat** — a one-time step, **not** quadratic.

⚠⚠ **An execution chain over 1024 events costs ~13x what extrapolating from the sub-1024
figures predicts.** See [Design: Execution chain store](Design-Execution-Chain-Store) —
a long-running execution is exactly the case that crosses the boundary. Tracked as
[noetl/ai-meta#453](https://github.com/noetl/ai-meta/issues/453), where whether the step is
*acceptable* is an open judgement call, not an assumed defect.

## Invariant measures

Quantified, with a **planted defect** on each so a clean result is evidence rather than an
absence of it. See [Consistency invariants](Consistency-Invariants) for what the invariants
are; this is how they are *measured*.

| measure | healthy | planted control |
| :-- | :-- | :-- |
| ordering | 0 descending pairs over **500** records, `compared == population` | a reversed read must flag **every** adjacent pair; a single swap **exactly one** |
| fold determinism | **1** distinct digest over 5 reads of 300 records | the fold must change on one **swap** *and* on one **dropped** record, or determinism over it is vacuous |
| reopen parity | **set equality** over 400 records | removing **one** element must fail the comparison |

Each prints `population=N`, because **zero violations over zero records is what a broken
measure looks like.**

## ⚠ Three of three append instruments were wrong before they were right

Recorded because it is the method, not an anecdote:

1. `iter_batched` rebuilt the engine per batch → setup dominated at 8.3 ms/append. Caught by
   its **own control failing**: a 10x payload came out *faster*, CIs overlapping.
2. `iter_custom` fixed it; 267/s still looked implausible — until the engine's own docs
   confirmed `fsync-per-append, posture A` at "~4 ms". The number was right.
3. Group commit read **flat** because the posture was left at `EveryAppend`. **The instrument
   was wrong, not the engine** — "EHDB's batching doesn't amortise" was nearly published.

A timing measure written as a `cargo test` was **removed**: debug builds put a ~100 µs fixed
floor under it, so a 10x length step cost 1.4x and failed its control. Timing belongs in the
release benchmark.

## What is not measured yet

**p99** (criterion gives mean/median with CIs, not tails) · **memory** ·
**seal/merge/reclaim cost** — the merge path is the one that grew a prod manifest
quadratically (2026-09-01) · **multi-shard and concurrent writers** — every figure here is
single-shard, single-threaded · **`ehdb-feed`**, still 0 benches over 36 files.
