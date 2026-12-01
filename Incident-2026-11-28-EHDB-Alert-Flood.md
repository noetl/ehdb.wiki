# Incident — 2026-11-28 to 11-30 EHDB alert flood (prod)

**Issue:** [noetl/ehdb#444](https://github.com/noetl/ehdb/issues/444).
**Cluster:** GCP `shastaratech-noetl-prod`, namespace `noetl`.
**Alerts:** `EhdbTierDemoted` (and lag / parity companions) to `shastaratech@gmail.com`, starting Sat Nov 28.

**Status (2026-11-30, America/Los_Angeles).** The cause is fixed on all three sides and is running in prod. The issue stays open for two owner-gated leftovers: the alert-expression work in [noetl/ops#402](https://github.com/noetl/ops/issues/402) (NOETL ops bot), and whether to turn async mirroring back on. Do not flip `MIRROR_ASYNC` without an explicit owner OK. Do not close #444 until those are decided.

Related ops runbook: [Runbook: Async Event-Log Mirror](Runbook-Async-Event-Log-Mirror).

---

## Root cause

One event, not a broken tier.

- Event `385141365035507712` in execution `385141293489070080`, created Sat Nov 28 at 10:53 AM PT. `EhdbTierDemoted` opened at 11:30 AM PT.
- Its frame was **1,259,070 bytes**, over the writer's **1,048,576-byte** request cap (`sts/noetl-cmdbus-writer`, still on worker 6.11.9).
- The worker answered **502**. The server treated that as transient, retried 8 times (~63 s per pass), recorded `dropped`, and hinted the repair sweep. The sweep re-sent the same event through the **live** async queue every 2 minutes.
- That produced about 240 `unavailable` outcomes per hour and kept DEMOTED open. Drain concurrency is 1, so the retries stalled everything else: 15% of events lagged over 60 s. Events still in flight were scored `missing_event` against the 30 s clock-only parity window.

Not the cause: inode pressure (server `/data` 20%, writer `/data` 27% and 2%), writer `shed_busy` (minor), or a code change in the window.

A second defect made the documented revert a no-op: the runbook and alert text targeted `deployment/noetl-server` / `deploy/noetl-server-rust` (0/0). Prod serves from `statefulset/noetl-server-rust-embedded`.

---

## Fixes

| Repo | PR | Release | What it does |
| :-- | :-- | :-- | :-- |
| noetl/worker | [#411](https://github.com/noetl/worker/pull/411) (merge `e2d23f5f`) | **v6.19.2** | An over-cap frame is a terminal refusal (`rejected` / 413 `refused_oversize`), not an outage. Relay body limit 64 MiB (also fixes worker#408). |
| noetl/server | [#608](https://github.com/noetl/server/pull/608) (merge `748c64d6`) | **v3.165.5** | `oversize` is terminal and is not hinted to repair. Repair runs outside the live queue. Per-execution retry lanes (`NOETL_EHDB_EVENTLOG_MIRROR_RETRY_LANES`, default 4). Lag is recorded after delivery, with 120/300/600 s buckets. Parity holds back in-flight events (10-minute hold-back). Also carries v3.165.3 and v3.165.4 (not previously deployed). |
| noetl/ops | [#403](https://github.com/noetl/ops/pull/403) (merge `b6402f8a`) | n/a | Mirror runbook and as-built STS manifest retargeted; `runbook-targets` CI check added. The 13:20 PT stopgap is recorded on the STS env. |

A follow-up ops PR (ledger rows for these rolls, plus the same STS retarget on `noetl-cqrs-publish-only-flip.md` and `noetl-state-builder-wedge.md`, with the CI check widened to cover them) was prepared as a `docs:` commit so it does not cut a release. See #444 for the PR link once it is open.

---

## Deploy timeline (America/Los_Angeles)

All rolls were `kubectl set image` by digest, after snapshotting the live spec. No schema, storage-format, or security change.

| Time (PT) | UTC | What |
| :-- | :-- | :-- |
| 13:20:29 | 2026-11-30T21:20:29Z | Owner-approved stopgap: `NOETL_EHDB_EVENTLOG_MIRROR_ASYNC=false` on `statefulset/noetl-server-rust-embedded`. Tolerance left at 30. |
| 13:20:54 | 2026-11-30T21:20:54Z | Stopgap rollout Ready, still on server **v3.165.2**. Worker `did not land` lines stopped at 13:20:31 PT. |
| 16:46:24–16:46:50 | 2026-12-01T00:46:24Z–00:46:50Z | Server **v3.165.5** (`server-rust@sha256:63d85999ca430e1345eb8a91dc77ed85f30e93d45c037205b66b941fe4a63136`) onto the STS. Revision `noetl-server-rust-embedded-867764468b`. Env unchanged (still `MIRROR_ASYNC=false`, tolerance 30). |
| 17:03:10–17:03:45 | 2026-12-01T01:03:10Z–01:03:45Z | `deploy/noetl-worker-system-pool-shard1` → worker **v6.19.2** (`noetl-worker-rust@sha256:28b4c5a50a7d281ba1b5c69ec6697ded07dcb3d045fb6ba10f935b26a840312c`). |
| 17:13:53–17:14:10 | 2026-12-01T01:13:53Z–01:14:10Z | `deploy/noetl-worker-system-pool` (the server's tier relay) → the same v6.19.2 digest, after ~10 min of a clean shard1. |
| 17:23 | 2026-12-01T01:23Z | Both pools 1/1 Ready, 0 restarts, 0 ERROR, 0 dropped, 0 oversize. Server mirrored 189→385 events. Parity 25 `match`, 0 `divergent`. |

**Not rolled, by design:**

- `sts/noetl-cmdbus-writer` stays **6.11.9** `sha256:f866f6140476c1ab9e17be888a9bbae8bb792ea0cbaa6666c4b89be1560a3081`. Protocol version is still 1 and the 1 MiB request cap is unchanged; the writer-side protocol did not change between 6.11.9 and 6.19.2.
- `deploy/noetl-worker-rust` stays **6.19.0** `0bdd9a47…`.
- `deploy/noetl-worker-auth-pool` stays **6.18.0** `e5b1d72c…`.

WASM limits are on by default in 6.19.2; no limit hits were observed in the post-roll window.

**Observation, not part of this cause:** the repair sweep twice filled the newest events of an execution that was still running (16:52 PT, before the worker roll, and 17:22 PT). Neither showed up as a recorded divergence. Worth a separate look.

---

## Rollback

The rollback target is the image that was running immediately before each roll, by digest:

- **Server:** v3.165.2 `sha256:3d5e6959967453f60f38071630f2c4dc2b8ac6577bb662589cca08f55e89cd58` on `statefulset/noetl-server-rust-embedded`.
- **System pools:** 6.11.9 `sha256:f866f6140476c1ab9e17be888a9bbae8bb792ea0cbaa6666c4b89be1560a3081` on `deploy/noetl-worker-system-pool` and `deploy/noetl-worker-system-pool-shard1`.

Those rows are being written to the ops release ledger (`ci/manifests/noetl/ledger/server-rust.tsv`, `noetl-worker-rust.tsv`).

Live-spec snapshots taken before the rolls (and the earlier stopgap) are on the shared agent box at `/workspace/ehdb-flood-rca-notes/rollback/`:

- `server-rollback-608.tgz` — STS and env before v3.165.5
- `pools-rollback-1701.tgz` — both system pools before v6.19.2
- `worker-rollback-6.19.2.tgz` and the individual `*.before-*.yaml` files, including the writer STS (unchanged)

Re-enable async only with an explicit owner OK, and keep that server rollback tarball ready.

---

## Open items

1. **[noetl/ops#402](https://github.com/noetl/ops/issues/402)** (NOETL ops bot): stop counting worker `rejected` / `refused_oversize` / `append_refused` as DEMOTED; give the server's new `oversize` outcome its own alert; fix the alert documentation's revert target. Until that lands, a refused oversize event can still page as a demotion even though it is no longer retried as an outage.
2. **Owner decision:** whether to set `MIRROR_ASYNC=true` again on `statefulset/noetl-server-rust-embedded`. It has been `false` since 13:20 PT on 2026-11-30.
3. Close [ehdb#444](https://github.com/noetl/ehdb/issues/444) only after (1) and (2).
