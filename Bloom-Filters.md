# Bloom filters (`ehdb-l0::bloom`)

Source: [`crates/ehdb-l0/src/bloom.rs`](https://github.com/noetl/ehdb/blob/main/crates/ehdb-l0/src/bloom.rs).
Introduced as scheme 2 in **v0.15.0** ([#438](https://github.com/noetl/ehdb/pull/438), [noetl/ai-meta#517](https://github.com/noetl/ai-meta/issues/517)). Undecodable manifests refuse the open from **v0.15.1** ([#440](https://github.com/noetl/ehdb/pull/440)).

**Status (2026-11-07): scheme 2 is LIVE on NoETL prod** — Release B armed on the noetl-server embedded stores (16:09Z) and on the cmdbus-writer's buses (16:34Z), every reader on v0.15.1. See *Rollout record* below.

## What they are for

Every sealed part carries an `execution_bloom` over its `D::index_key` values (for D1, the `execution_id`), and each granule carries its own `granule_blooms`. The read path (`read_index_after`) skips any part or granule whose bloom says "absent", at zero I/O.

The invariant is **no false negatives**. A false positive costs one wasted part read. A false negative loses records from a read.

⚠ A consumer that uses the bloom for a *safety* decision inherits its false positives as a cost. noetl-server's retention floor (`hot_footprint`) treats an execution as present in every part whose bloom says "maybe", so a single false positive on an old part pins the floor there. That is why the server confirms the floor holder by exact read (`NOETL_EHDB_FLOOR_EXACT`).

## The two schemes

| `scheme` | probes | sizing | bits on the wire |
| :-- | :-- | :-- | :-- |
| 0 (legacy, default) | `(h1 + i·h2) mod m` | by **record** count, capped at 64 Ki bits | `"words": [u64, …]` |
| 2 (mixed) | `splitmix64(h1 ^ rotl(h2,32) ^ i·φ) mod m` | by **distinct key** count, capped at 256 Ki bits | `"b64"`: base64 of little-endian u64 words |

Both hash with XXH64, seeds `0` and `0x9E3779B97F4A7C15`. `k` is clamped to 1..12.

**Why scheme 0 is defective.** Double hashing with an unconstrained `h2` visits only `m / gcd(h2, m)` distinct bits, and `m` is always a multiple of 64. About 1 key in 2^j has its k probes collapse onto m/2^j bits. On prod one key's nine probes all landed on **bit 117**, so it false-hit every part whose bloom had that bit set, at about the bit's fill rate rather than fill^k. Forcing `h2` odd is not enough: small `m` leaves only about m²/2 probe sequences, and that measured 58 false positives in 200k. Scheme 2 uses an independent probe per `i`.

**What scheme 2 does not do** is make false positives impossible. A full filter runs at about 1% by design: 1.045% measured against a Rust-built filter, and 0.26% on a kind store. The fix removes the collapse; consumers that need exactness still need an exact read.

## Selecting the scheme

`EHDB_BLOOM_SCHEME=2` on the **writing** process selects scheme 2 for new parts. Any other value, or unset, means legacy. Readers accept both regardless. With the env unset, a legacy filter serializes byte-for-byte as before v0.15.0 (golden test on a real prod filter).

## ⚠⚠ Rollout constraint (expand first)

1. **Release A:** every reader of a store runs v0.15.0+ with the env unset. Nothing changes on disk.
2. **Release B:** set `EHDB_BLOOM_SCHEME=2` on that store's writer, one store at a time.
3. **After B, no reader of that store may run below v0.15.0** while any scheme-2 part exists in it.

The old `Bloom` has `deny_unknown_fields`, but **an old reader does not refuse**. On kind (2026-11-04), v0.14.12 opened a store with scheme-2 parts as follows:

- `load_durable_manifest` failed to decode `LATEST` and fell back to the newest *versioned* manifest that decodes, without logging;
- `adopt_unregistered_sealed_parts` re-registered the scheme-2 parts from local disk, with legacy blooms;
- `LATEST` was republished as a **different v105**.

Reads stayed correct only because every part was local. A part held only in the substrate would drop out of the manifest silently. [#439](https://github.com/noetl/ehdb/issues/439) made this a loud refusal in **v0.15.1** ([#440](https://github.com/noetl/ehdb/pull/440)): a manifest copy that is well-formed JSON but does not decode — in `LATEST` on any replica, or a versioned snapshot newer than the newest one that decodes — now fails the open with an error naming #439. Torn/garbage bytes still take the fallback. This protects only builds **from v0.15.1 on**: v0.14.x still falls back silently, which is why rule 3 forbids it.

Release B's rollback is **unsetting the env** (new parts go back to legacy), never downgrading a reader.

## Rollout record (NoETL prod)

| | date | what |
| :-- | :-- | :-- |
| Release A | 2026-11-06 | every reader → v0.15.0 (server v3.151.3, worker v6.11.8), env unset; 29 h soak |
| #439 fix | 2026-11-07 | every reader → **v0.15.1** (server v3.151.4, worker v6.11.9); these are the pinned rollback images |
| Release B | 2026-11-07 16:09Z / 16:34Z | `EHDB_BLOOM_SCHEME=2` on the server (embedded `d1_event_log`, `d8_runtime`) then the cmdbus-writer (cmdbus, eventbus, eventkv) |

Measured on prod right after the arm (`bloom_fp_check.py`, part bytes vs bloom):

| store | scheme | parts | false negatives | false positives |
| :-- | :-- | :-- | :-- | :-- |
| cmdbus | 2 | 29 | 0 | 0 / 2,460 |
| cmdbus | legacy (newest 200) | 200 | 0 | 63 / 16,973 = **0.37%** |
| eventbus | 2 | 33 | 0 | 0 / 2,798 |
| eventbus | legacy (newest 200) | 200 | 0 | 34 / 16,971 = **0.20%** |
| server d1 | 2 + legacy | 61 | 0 | 0 |

Kind rehearsal on a persisted writer store holding scheme-2 parts, each e2e 7/7: restart armed; un-armed on v0.15.1 (reads scheme 2, seals legacy); image rollback to v0.15.0 (kept all 19 scheme-2 parts, manifest advanced, no fallback). Legacy parts age out by retention; there is no rewrite of existing parts.

## Measuring

`playbooks/517-floor-exact/bloom_fp_check.py` in ai-meta tests every part's bloom against the part's actual bytes, per scheme. It fails on any false negative, which is its positive control. It includes a pure-Python XXH64 and scheme-2 port, checked against Rust-built filters.

## Related

- [L0 crash and restart invariants](L0-Crash-and-Restart-Invariants): the adoption path the downgrade relies on.
- [noetl/server deployment spec, `NOETL_EHDB_FLOOR_EXACT`](https://github.com/noetl/server/wiki/deployment-specification).
