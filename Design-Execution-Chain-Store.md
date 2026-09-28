# The execution-partitioned chain store

`ehdb-l0`'s `DurableChainStore` plus `ChainPopulator`. Added for the
event-store redesign (RFC [noetl/ai-meta#355](https://github.com/noetl/ai-meta/issues/355)),
whose diagnosis is that the event store is ordered by a global sequence and
partitioned by nothing, so *"read this execution's chain"* costs O(total store)
— and a timed-out chain read is indistinguishable from a short chain, which is
what makes the drive re-drive.

Status: **built, flag-gated, default OFF, and NOT safe to serve from yet.**
See [noetl/ai-meta#357](https://github.com/noetl/ai-meta/issues/357).

## Key layout

```
chain/<execution_id>/ev/<event_id>          -> the serialised ChainEvent
chain/<execution_id>/seq/<020-pad exec_seq> -> that event's id
chain/<execution_id>/head                   -> "<seq>:<event_id>"
chain/<execution_id>/wm                     -> "<first_seq>:<through_seq>"
```

`head` carries its **own** sequence so one read serves both the I1 head check
and the next sequence number. It did not originally, and the append was O(k) in
the partition's length as a result — 308s → 45s on the scaling test once it did.

## The watermark, and the three states it exists to separate

An empty partition and an execution the store has never been told about are the
**same bytes on disk**. Both answer "no events". A reader that cannot tell them
apart concludes a *running* execution has not started.

So `wm` marks an execution as populated, and `chain_if_authoritative` is the
function a reader must call instead of `chain` directly:

| state | guarded read | meaning |
| :-- | :-- | :-- |
| no `wm` | `None` | **cannot answer** — fall through to the authoritative log |
| `wm` present, agrees with content | `Some(events)` | answerable |
| `wm` present, ahead of content | `None` | the log moved on without us |

`None` never means "no events". `Some(vec![])` does.

## ⚠⚠ Never create authority out of a failure

The append/watermark ordering is **asymmetric**, and the asymmetry is a fix, not
an accident:

- **never-seen execution** → append FIRST, mark after. A crash between them
  leaves events with no marker: invisible, but **safe** (it reads as *cannot
  answer*), and nothing is lost because the authoritative log still has them.
- **already-authoritative execution** → mark FIRST, append after. There is
  already content, so a crash must not make the store under-report it.

The first draft marked before *every* append. On an execution the store had
never seen, an append that then failed left `Authoritative{1,1}` over **zero
events**, so the guarded read returned `Some([])` and a reader concluded a
running execution had no events — the exact cliff the watermark exists to
prevent, reintroduced through the failure path.

And it is the **common** case, not an edge one: arming the populator mid-flight
means the first row seen for an already-running execution carries a `prev` the
empty store does not have, so the append fails with `NotHead` on essentially
every in-flight execution.

**`v0.4.1` carries that bug and must not be adopted. `v0.4.2` is the first tag
with the asymmetric ordering.**

## ⚠⚠ Why it cannot serve yet — two measured defects

Measured in kind 2026-09-28 with Postgres as an independent oracle
([noetl/ai-meta#357](https://github.com/noetl/ai-meta/issues/357)).

Shared cause: the consumer stamps `prev_event_id` from an **in-memory** head
map with no DB hydration, so after a restart the next event for a running
execution carries `prev = NULL` — and **the store cannot tell that pseudo-root
from a genuine one.** In the kind database, 534 of 595 executions already carry
more than one null-prev root.

- **Mid-flight arming truncates, confidently.** Postgres 3 events, store 1,
  `authoritative first=1 through=1`, guarded read `Some(1)` with
  `root_prev=None`. `first=1` is true of the *store* and false of the
  *execution*, and the answer is indistinguishable from a complete chain:
  contiguous sequences, the gap check passes, the root reports no predecessor.
  **Open.** Needs a root-coverage marker — and note the root signal cannot be
  `playbook_started`: only 62 of 595 executions start with it, 533 start with
  `playbook.initialized`.
- **A restart freezes the chain while the watermark advances.** Postgres 7,
  store 6, watermark `1:7`. Every later event is rejected for the same
  not-the-head reason, so the prefix is permanently stale and still
  authoritative. **Fixed** (ehdb#374) — the guarded read now reads that
  disagreement and refuses, because it is the only evidence the store has that
  the log moved on without it.

## Completeness is about internal gaps, not truncation

`chain_is_complete` compares the walk against the partition's **span**, not a
record count. That catches a hole in the middle. It does **not** catch a chain
whose beginning is missing — which is why the first defect above is not
detectable from inside the store and needs the coverage marker.

## Replication

`apply_replicated` is the follower path and deliberately does **not** enforce
the head: async replication delivers out of order, so a follower must be able to
accept seq 5 before seq 3. `append` enforces the head; the two are not
interchangeable. This asymmetry was found by a mutation test that could not
construct a gap at all — because every write path refused one.

## Related

- [RFC — server/EHDB coupling and storage substrate](RFC-Server-EHDB-Coupling-and-Storage-Substrate)
- [Consistency invariants](Consistency-Invariants)
- [Design — durable event-log backend](Design-Durable-EventLog-Backend)
