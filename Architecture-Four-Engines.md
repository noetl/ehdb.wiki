# Architecture — the four engines

**Scope authority:** [`docs/SCOPE.md`](https://github.com/noetl/ehdb/blob/main/docs/SCOPE.md)
([#320](https://github.com/noetl/ehdb/issues/320), under
[#324](https://github.com/noetl/ehdb/issues/324)).
**Invariants:** [Consistency Invariants](Consistency-Invariants).

> This page supersedes the five-tier engine list. EHDB owns **four** engines.
> OLAP and a standalone ANN/vector engine are **removed from scope** — a
> removal, not an externalisation: no external engine is introduced in their
> place.

## The four

```mermaid
flowchart TB
  subgraph W["writer — one per shard"]
    EL["<b>1. event log</b><br/>source of truth<br/>append-only · single-writer/shard<br/>global_sequence total order"]
  end

  EL -->|fold| PR["<b>2. projection</b><br/>every read model<br/>analytical views AND<br/>vectorized retrieval"]
  EL -->|fold| KV["<b>3. KV</b><br/>keyed lookup<br/>clock-free fold"]
  EL -->|seal → upload| OB["<b>4. object</b><br/>immutable parts<br/>content-addressed"]

  PR --> CAT["catalog<br/><i>a projection,<br/>not a fifth engine</i>"]
  PR --> VEC["vectorized retrieval<br/><i>bounded cosine over an<br/>execution-scoped candidate set —<br/>no ANN index</i>"]

  classDef serve fill:#1f6f3f,stroke:#0d3,color:#fff
  classDef shadow fill:#5a4a1f,stroke:#c93,color:#fff
  classDef derived fill:#2b3a55,stroke:#68a,color:#fff
  class EL,PR serve
  class KV,OB shadow
  class CAT,VEC derived
```

**Green = has a runtime serve path. Amber = no serve path exists.** That
distinction is not cosmetic; see below.

| # | engine | owns |
| :-- | :-- | :-- |
| 1 | **event log** | the source of truth; append-only, single-writer-per-shard, `global_sequence` total order |
| 2 | **projection** | every read model — including analytical views **and** vectorized retrieval |
| 3 | **KV** | keyed lookup |
| 4 | **object** | immutable parts in an object store |

## ⚠ Only two tiers can actually serve

```rust
pub const SERVE_WIRED_TIERS: &[&str] = &["eventlog", "projection"];
```

The [Backend Configuration](Backend-Configuration) page presents five tiers each
with an `off` / `shadow` / `primary` mode, which reads as though setting
`primary` makes any of them serve. **It does not.** Only `eventlog` and
`projection` have a runtime serve path; `tier_serves_primary` is the guard that
keeps a tier from *reporting* it serves when nothing calls it.

Setting `NOETL_EHDB_KV=primary` or `NOETL_EHDB_OBJECT=primary` does not promote
anything. Treat the mode table as *configuration surface*, and this list as
*capability*.

## Why vector and OLAP collapse in

EHDB stores a fixed set of internal datasets with **predefined access paths**, so
the analytical questions and retrieval queries over them are known in advance —
which is exactly what a read model materialises.

- **Analytics become projections.** A new analytical question is a new
  projection, not a new query planner.
- **Vector retrieval becomes a vectorized projection.** Embeddings are
  materialised as read models and searched over **bounded, execution-scoped
  candidate sets** (tenant / namespace / model / execution). Retrieval is always
  scoped to a small slice, so **exact cosine is sufficient and no ANN index is
  needed**.

This matches what is built. `ehdb-reference/src/vector.rs` is already "a bounded
cosine-similarity search over the collection's live points" — **there is no ANN
index to remove.** The gap was in the *promise*, not the implementation: the
README and roadmap still committed to absorbing Qdrant and ClickHouse.
"Future surface" and "out of scope" are different commitments, and only one of
them was true.

## Engine ≠ tier ≠ StoreTier

Three vocabularies overlap here and are routinely conflated:

| term | what it is |
| :-- | :-- |
| **engine** | one of the four above — an owned storage capability |
| **tier** (`NOETL_EHDB_<TIER>`) | a configuration selector with `off`/`shadow`/`primary` |
| **`StoreTier`** | a worker-side durable store: `EventLog`, `Projection`, `Catalog` |
| **`QueryTier`** | a worker-side shadow *read* surface; also names `kv`, `object`, `vector` |

`catalog` has a `StoreTier` but is **a projection, not a fifth engine** — a
thing gains a `StoreTier` when it gains a store; it does not thereby gain an
engine. `vector` has **no** `StoreTier`, no durable store, and is absent from
`SERVE_WIRED_TIERS`.

## Related

[Consistency Invariants](Consistency-Invariants) · [Backend Configuration](Backend-Configuration) ·
[Architecture](Architecture) · [Roadmap](Roadmap) ·
[spec: election + fencing](https://github.com/noetl/ehdb/blob/main/docs/spec/writer-election-and-fencing.md) ·
[spec: durability window](https://github.com/noetl/ehdb/blob/main/docs/spec/durability-window.md)
