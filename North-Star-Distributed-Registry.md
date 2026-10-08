# North star: EHDB as NoETL's distributed registry

**"etcd, but truly distributed"** — plus an append log, catalog relations, a topology /
service registry with discovery, secret *references*, and vectors for AI.

Spec: [`design/north-star-distributed-registry.md`](https://github.com/noetl/ehdb/blob/main/design/north-star-distributed-registry.md)
(noetl/ehdb#384) · anchor issue [noetl/ai-meta#455](https://github.com/noetl/ai-meta/issues/455).

## ⚠ The inventory corrected three prior claims

A spec built on a bad inventory specifies work that is already done, so every "exists" was
checked against `origin/main` rather than recalled — and three of my own notes were wrong:

- **D8 `RuntimeDataset` is not "implemented and never wired"** — it is in the **production**
  `ehdb-l0` crate, exported from `lib.rs`, with `register`/`heartbeat`/`deregister`/`get`/
  `list_live`/`list_live_since` already present.
- **Vectors are not a greenfield hard part** — `cosine` in `ehdb-l0`, `cosine_similarity`
  plus a cosine-ranked upsert/query in `ehdb-reference`, and `ehdb-retrieval` has its own.
- **Four of the seven capabilities are substantially built.**

| capability | state |
| :-- | :-- |
| Append log | ✅ done, and now [measured](Measures-L0-Engine) |
| Catalog relations | ✅ done — `noetl/catalog` on EHDB |
| Service registry | ✅ largely done — D8 |
| Vectors | ✅ arithmetic exists; **integration** does not |
| Gossip membership | ⚠ crate exists; **foca** chosen |
| Replication | ⚠ sealed parts N-way; **unsealed tail is RF=1** |
| Leases / TTL | ✅ **P1 landed** (was a heartbeat counter) |
| **Watch / subscribe** | ❌ **zero** `pub fn watch`/`subscribe` in the workspace |
| Ephemeral runtime units | ❌ D8 is worker-shaped |
| Secret references | ⚠ no reference *type* |

## The honest distributed lower bound

A coordination-free data path gives CALM-style availability and **not** linearizable
cross-shard reads. **"etcd semantics, distributed better" is wrong.** The accurate claim:
**per-shard ordered, coordination-free, with explicitly-typed staleness at the read
boundary** — weaker than etcd in places, traded for **no external service and no quorum to
operate**. `ehdb-core`'s plan layer already models `nearest` vs `bounded` and **refuses
rather than silently serving from a non-owner**.

## Phases

| phase | work | risk |
| :-- | :-- | :-- |
| **P1** | wall-clock TTL liveness on D8 | low — ✅ **done** |
| P2 | generic `(kind, id)` registration | low–med |
| P3 | `watch(kind, after_seq)` + stated latency | low |
| P4 | ephemeral execution registration with TTL | low |
| P5 | `secret_ref` type + refuse-material validation | low |
| P6 | vectors on catalog objects + **recall@k** | med |
| **P7** | **unsealed-tail replication** | **high** |
| **P8** | writer election + fencing on the production path | **high** |

**P7 and P8 are the hard parts** — not vectors, not the registry. Both change durability or
safety semantics and want their own spec plus prod sign-off.

## P1, landed

`list_live_at(now, ttl)` replaces the judgement `list_live_since(min_heartbeat)` pushed onto
the caller in units of an opaque monotonic counter. `register_at`/`heartbeat_at` stamp
`last_seen_micros`, and **the clock is a parameter, not ambient** — a registry whose liveness
depends on an ambient clock cannot be tested without sleeping.

⚠⚠ **The upgrade hazard, pinned by a test.** A record written before the field decodes with
`last_seen_micros = 0`. Treating that as expired would make the first `list_live_at` after an
upgrade **evict the entire fleet** — a total outage caused by a *liveness improvement*. So
`0` is **unknown, not dead**, and `liveness_coverage` reports how much of the answer rests on
such records: an answer resting on incomplete information must be **visible**, not inferred.

5 mutants, 5 caught — including `<=` for `<` (the off-by-one between a stable registry and a
flapping one) and treating unknown as dead.

## Scope boundary

**Internal EHDB** — self-sufficient, no external datastore, ever. The **business catalog**
(travel's domain data in Firestore) is explicitly *not* this.
