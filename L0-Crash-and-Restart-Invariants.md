# L0 crash and restart invariants

What `ehdb-l0` and the local JSONL journals guarantee across a crash, an I/O
failure, and a restart, and the guard that holds each guarantee. Every guard on
this page closes a defect found in the [noetl/ehdb#426](https://github.com/noetl/ehdb/issues/426)
design review. If you are about to delete one of these as noise, read why it
exists first.

Tracking: [noetl/ai-meta#516](https://github.com/noetl/ai-meta/issues/516).
Landed in ehdb `v0.14.3`–`v0.14.11` (PRs #427–#436, 2026-11-03/04).

## Substrate writes (`crates/ehdb-l0/src/substrate.rs`)

| Invariant | Guard | Without it |
| :-- | :-- | :-- |
| Two writers never share a temp file | Temp path is `.<name>.<pid>.<seq>.tmp`, opened `create_new` | `x.eslog` and `x.idx` (or two writes of `LATEST`) shared `x.tmp`; one writer published the other's bytes |
| `put_if_absent` has exactly one winner | Publish with `hard_link`, which fails `AlreadyExists` atomically. The `exists()` check is a fast path only | Every racer passed `exists()`, each renamed over the last, all returned `true` |
| A rename or link survives power loss | Parent directory `fsync` after it | The directory entry could roll back to the old object |

## Manifest publication (`crates/ehdb-l0/src/engine.rs`)

| Invariant | Guard | Without it |
| :-- | :-- | :-- |
| `LATEST` only moves forward | `published` lock + high-water mark in `write_manifest_to_all`. A view whose version is not above the last published one is dropped, because the later view was taken under the manifest lock after it and already contains it | The uploader thread and the merge/retention path could write `LATEST` in the opposite order to the one they allocated versions in. A restart then loaded the older catalog |
| A restart loads the newest manifest any replica holds | `load_durable_manifest` reads `LATEST` on every replica and keeps the highest version that decodes | The first replica with a `LATEST` won, even one that missed the newest writes |
| One damaged copy does not fail the open | On any unreadable `LATEST`, the versioned snapshots are consulted too | One undecodable copy failed the open even when another replica held a good one |
| A store with an unreadable manifest is never opened as empty | Some manifest exists and none decodes → error | Opening as empty would orphan every part |

The publish lock is separate from the manifest lock on purpose: substrate I/O
still never blocks appends or reads.

## Append path (`crates/ehdb-l0/src/part.rs`)

| Invariant | Guard | Without it |
| :-- | :-- | :-- |
| The active file holds exactly the frames the writer counts | A failed `write_all` or `sync` truncates the file back to the last counted frame (`roll_back_to`) | A partial frame stayed on disk and every later mark pointed at the wrong offset. A whole frame whose sync failed came back on restart, although the caller was told it failed |
| The writer never writes at a wrong offset | If that truncate fails, the writer drops its file handle; later appends error until reopen | Silent divergence between file and index |
| The chain certificate describes what is on disk | Absorb after the write succeeds | A failed record was in a chain that claimed to cover it |
| A failed seal leaves a working writer | A failed seal rename reopens the active file | Every later append failed with "no active file" until restart |
| A seal rename is durable | Part directory `fsync` after the rename | Power loss could bring back `part-N.active` and lose the `.eslog` |

And in the engine:

- **A durable append always reports success.** A seal or registration failure
  after the record is on disk is counted in **`seal_failed`** instead of being
  returned. Returning it told the caller the append failed; a caller that
  retried wrote the record twice unless its dataset dedupes. Non-zero
  `seal_failed` means parts are not sealing: the active part keeps growing.
- **The shard-tail canary advances only after a successful append**, so a
  retry is not counted in `out_of_order_appends`.

Fault seams for these paths: `fault::fail_next_writes_partway(n)` (half a frame
reaches the file, then the write fails) and `fault::fail_next_syncs(n)`. Tests:
`tests/append_rollback.rs`.

## Restart recovery

| Invariant | Guard | Without it |
| :-- | :-- | :-- |
| The live active part is recovered whatever its id | `choose_live_active`: continue the `part-*.active` whose last record has the **highest sort key** | `next_local_id` restarted at 0, so the writer reopened `part-000000.active`, gone since the first seal. The part holding the last acked records was stranded. This is how prod accumulated the files in [ehdb#396](https://github.com/noetl/ehdb/issues/396) |
| ⚠ A stale active part is never resumed as the live one (v0.14.12, [ehdb#437](https://github.com/noetl/ehdb/pull/437)) | `choose_live_active(part_dir, sealed_max)`: a part whose **first** key is at or below the highest sealed key (the manifest's for that shard, and every `.eslog` name in the directory) is not a candidate. With no candidate the writer opens a fresh id, and the stale part goes to `seal_stranded_active_parts` | When the live writer has just sealed, its active part is **empty**, and an empty file carries no key. So "newest last key" picked an older incarnation's part instead, the writer appended new records to a part that began a day earlier, and its seal **overlapped every part sealed in between**. The ordered reads assume parts never overlap. Found on prod by the [ai-meta#516](https://github.com/noetl/ai-meta/issues/516) pre-flight: an empty live `part-000041` next to a stale non-empty `part-000071`. Guard tests: `a_stale_active_part_below_the_sealed_range_is_never_resumed`, `a_stale_active_part_overlapping_a_sealed_part_is_left_and_reported` |
| A new active part never reuses an old incarnation's id | `fresh_id_floor`: seals skip every id an existing file uses | A long-lived writer eventually reopened an old stranded file and replayed its stale records as its own |
| A sealed-but-unuploaded part survives a restart | `adopt_unregistered_sealed_parts` on open re-registers it and re-enqueues its upload | The durable manifest lists only uploaded parts, so the part vanished from the catalog |
| Retention never deletes acked data it did not mean to | `reclaim_orphans` deletes an unreferenced part only when the manifest provably covers its records (`Coverage::superseded`): below the retention floor, or inside the union of the partition's part ranges. Also a local copy of a durable part, and a merge output under `merged/` | `reclaim_orphans` runs at the end of **every** `apply_retention`, and it deleted every unreferenced part — including the sealed part above, after a restart |
| An older incarnation's active part is recovered when that is safe | `seal_stranded_active_parts` on open seals it in place (intact frames only) and the adoption pass registers it, **only if its key range overlaps nothing**: no manifest part, not the live active part, not another part sealed in the same pass, nothing at or below the retention floor | Its acked records were in no manifest and reached by no read |

An older active part that **does** overlap is left exactly where it is, and
`stranded_active()` keeps reporting it. Overlap is real: the incarnation after a
crash resumed from the manifest's maximum key, below the stranded records, and
may have reused their range. Disposing of it is the caller's decision
([ehdb#396](https://github.com/noetl/ehdb/issues/396)).

⚠ Recovered records come back at their original, older keys. A follower whose
cursor has passed those keys is not re-sent them; reads by index
(`read_index_after`) see them.

⚠ **Bit-rot in any `*.active` file fails the open**, naming the file. Before,
only `part-000000.active` was read; now every active part is read to decide
which one is live, so a corrupt stranded file blocks startup instead of being
ignored. A torn tail is not bit-rot and is handled as before.

⚠ The coverage rule assumes the ascending-key contract within a partition. An
out-of-order append (counted by `out_of_order_appends`) can place a genuine
part inside another part's range, which would then read as covered.

Tests: `tests/restart_recovery_426.rs`.

## JSONL journals (`crates/ehdb-core/src/journal.rs`)

The transaction log, the stream log, and the system library catalog all read
through `ehdb_core::journal::read_jsonl`:

- A **truncated final record** is skipped and counted on every read.
- A **complete final record with no newline** is read normally.
- Either one is repaired (`TailRepair`: truncate the torn line / restore the
  newline) **immediately before the next append** — the only point the bytes do
  harm, because the append would be glued onto them. Without the repair, one
  crash plus one append made the log unopenable (the reopen saw a torn middle).
- ⚠⚠ **Reading never changes the file** (ehdb v0.14.11, #436). v0.14.6 (#430)
  repaired during open; open is also a read path, including sealed segments that
  are never appended to, so the first read erased the tear and every later read
  reported clean. Only noetl/worker's
  `a_torn_sealed_segment_is_reported_by_every_read_path` caught it. Do not move
  the repair back onto the open path.
- A torn record with records after it, or a complete record that fails
  validation, still fails the open. Those records were acknowledged.
- Lines are read as bytes, so a tail torn inside a UTF-8 character counts as a
  torn tail rather than invalid text.

Before this, only the transaction log tolerated a torn tail at all
([ehdb#262](https://github.com/noetl/ehdb/issues/262)).

## Related

- [Event-Log Core Engine](Design-Event-Log-Core-Engine)
- [Design: Tail Replication](Design-Tail-Replication) — closes the remaining
  single-copy window for unsealed records
- [Measures: L0 engine](Measures-L0-Engine)
