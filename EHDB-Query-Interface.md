# EHDB Query Interface

The **EHDB Data Query Interface** is the read-only query surface over
NoETL **platform** data — executions, events, and derived state that
NoETL owns. It has two halves:

- a read-only HTTP API on the **noetl server** under `/api/ehdb/...`;
- a `noetl ehdb query ...` **CLI console** that is a thin client of
  that API.

Tracked by [noetl/ai-meta#178](https://github.com/noetl/ai-meta/issues/178);
first slice landed via
[noetl/server#277](https://github.com/noetl/server/pull/277) +
[noetl/cli#61](https://github.com/noetl/cli/pull/61). It is the read
counterpart to the write/serve path built across Phases 6–10 (see the
[Roadmap](Roadmap)).

## Live in the kind stack (2026-07-06)

The projection/read-model surface is now **running live end-to-end in
the local `kind-noetl` stack** (podman provider, LOCAL only — not GKE,
not prod). The full path is wired: a real drive lands events in
`noetl.event`, the worker's EHDB event-log **shadow** (worker v5.67.0,
`NOETL_EHDB_EVENTLOG=shadow` on both data-plane pools) mirrors those
events into the reference tier, and the **noetl server v3.53.0**
(carrying `/api/ehdb/*`) serves them back through `noetl ehdb query`.

Proof — the mirrored drive `execution 332760742153424896`
(`automation/pft_sql_probe_v2`, COMPLETED, 13 events) surfaced through
every endpoint:

- `GET /api/ehdb` → `200` (manifest, `read_only:true`, `control_plane:true`).
- `GET /api/ehdb/executions` → `200`, list includes `332760742153424896`.
- `GET /api/ehdb/executions/332760742153424896` → `200`, derived state
  (`status=COMPLETED`, `current_node=playbook`, `event_count=13`).
- `GET /api/ehdb/executions/332760742153424896/events` → `200`,
  read-model rows (projected columns only).
- `GET /api/ehdb/events` → `200` (global scan).
- `GET /api/ehdb/tiers/{eventlog,kv}` → `501` with the routing
  contract + `control_plane_guard` — the raw-tier seam is documented,
  not yet wired.

The **CLI** (`noetl ehdb query executions | execution <id> | events
<id>`, table + `--json`, built from cli v4.12.0) returns the same real
rows against the in-cluster server. Deploy shape stays control-plane:
the server carries **no** `NOETL_EHDB_*` env and opens no data-plane
tier storage — it serves read-models directly from `noetl.event` and
routes raw tiers to the worker. Reversible: roll the server image back
to the prior `localhost/noetl-server:auth-sync-167` to undo.

## Scope + guarantees

- **Read-only.** No endpoint or subcommand mutates. There are no
  write / delete / update routes in this surface.
- **Platform-only.** Queries NoETL's own operational data
  (executions, events, state) — the `noetl.*` read-model. It never
  reaches business data, which lives in external stores accessed
  through playbook connectors.
- **Secret-free by construction.** Every response carries only
  *projected read-model columns* — ids, status, node names, counts,
  timestamps, paths. The `result` / `error` / `context` / `workload`
  payload bodies (which can carry credential material) are never
  selected or surfaced, mirroring the payload-free
  [`ExecutionStateView`](Design-Projection-Read-Model-Engine) /
  `EventReadModelView` discipline. Secret-free is structural, not a
  post-hoc scrub.
- **Bounded.** Every list/scan is capped server-side (`limit` clamped
  to ≤ 1000) with a forward `after` cursor for pagination.

## Control-plane routing design (load-bearing)

The server stays **control-plane**. It splits query handling in two:

| Query class | How it is served |
| :-- | :-- |
| **Projection / read-model** (executions list, execution state, event read-model) | Served **directly** from the read-model store the server already reads (Postgres `noetl.event`), via the existing `ExecutionService`. |
| **Raw data-plane tier** (raw event-log scan, KV, object, vector) | **Routed** to the worker / system data-plane over the drive. The server does not open tier storage itself. |

The load-bearing rule: **the server never embeds the EHDB data-plane
engine.** No EHDB tier storage is opened in the server process — the
same guard the worker enforces
(`worker/src/ehdb/guard.rs`, roles `server` / `api` / `gateway`
refused data-plane access) holds on the server side by construction,
because the engine simply isn't linked in. This keeps the
loose-coupling boundary from the
[RFC](RFC-Server-EHDB-Coupling-and-Storage-Substrate) intact: the
control plane gatekeeps and read-serves the read-model; the data
plane owns tier storage.

```
noetl ehdb query ...            (CLI, thin read-only client)
        │  GET /api/ehdb/...
        ▼
   noetl server (control plane)
        ├── projection/read-model ──► Postgres read-model  (served DIRECT)
        └── raw data-plane tier ────► drive ──► worker/system data plane
                                                 └── ehdb_reference tier drivers
```

## Server API reference

Base namespace: `/api/ehdb`. All routes are `GET`. Auth follows the
same posture as the sibling `/api/executions` routes — the gateway is
the auth-enforcement point in front of the server; this surface
exposes the read-model read scope only.

### `GET /api/ehdb`

Interface manifest — advertises the endpoints and the per-tier
routing status (`served-direct` vs `routed`). Useful for discovery.

### `GET /api/ehdb/executions`

List executions from the projection read-model.

Query params: `status`, `path`, `catalog_id`, `limit` (default 50,
max 1000), `offset`.

```json
{
  "action": "ehdb.executions.list",
  "tier": "projection",
  "limit": 50, "offset": 0, "returned": 2,
  "executions": [
    {
      "execution_id": "1234567890", "catalog_id": "42",
      "path": "weather/forecast", "status": "COMPLETED",
      "terminal": true, "current_node": null,
      "parent_execution_id": null, "event_count": 7,
      "started_at": "2026-07-06T18:00:00Z",
      "completed_at": "2026-07-06T18:00:12Z"
    }
  ]
}
```

`current_node` / `parent_execution_id` are `null` in the list
projection (not loaded by the bounded list aggregation) — fetch the
single execution for those.

### `GET /api/ehdb/executions/{execution_id}`

One execution's derived-state read-model. `status` reuses the
server's existing terminal-priority derivation. Absent executions
return `exists: false` (read-model semantics), not a 404.

```json
{
  "action": "ehdb.execution.state",
  "tier": "projection",
  "execution_id": "1234567890", "exists": true,
  "state": {
    "execution_id": "1234567890", "catalog_id": "42",
    "path": "weather/forecast", "status": "COMPLETED",
    "terminal": true, "current_node": "end",
    "parent_execution_id": null, "event_count": 7,
    "started_at": "...", "completed_at": "..."
  }
}
```

### `GET /api/ehdb/executions/{execution_id}/events`

Event read-model scoped to one execution. Ordered ASC by `event_id`
(the application-side snowflake, the monotonic global-ordering key).

Query params: `limit` (default 100, max 1000), `after` (forward
cursor: `event_id > after`).

```json
{
  "action": "ehdb.execution.events",
  "tier": "projection",
  "execution_id": "1234567890", "exists": true,
  "limit": 100, "returned": 3, "next_cursor": null,
  "events": [
    {
      "event_id": "1234567891", "execution_id": "1234567890",
      "event_type": "playbook.started", "node_name": "start",
      "status": "RUNNING", "created_at": "..."
    }
  ]
}
```

### `GET /api/ehdb/events`

Event read-model scan by global sequence (across the log). Same
params + shape as the per-execution events endpoint, plus an
`execution_id` on each row. Served from the cluster-master pool; in
single-pool (kind / unsharded) deployments this is the whole log and
globally ordered. A globally-ordered scan under multi-shard prod
needs a per-shard fan-out + k-way merge (see
[Remaining slices](#remaining-slices)).

### `GET /api/ehdb/tiers/{tier}` — raw data-plane routing seam

`tier` ∈ `eventlog | kv | object | vector`. This is the documented
extension point for raw data-plane tier queries. Because the server
is barred from opening tier storage directly, a raw tier query is
routed to the worker/system data plane. Until that worker-side query
handler lands it returns **`501 Not Implemented`** with the routing
contract in the body:

1. Server validates `tier` + the bounded, read-only request.
2. Server enqueues an internal query command on the drive to the
   system data-plane pool (NATS), carrying `tier` + request +
   `execution_id`.
3. Worker guards (data-plane role only), resolves the tier backend
   (`worker/src/ehdb/backends.rs::resolve`), invokes the matching
   `ehdb_reference` driver read (`EventLogDriver::scan_global`,
   `KvStateDriver::get`/`scan`, `ObjectBlobDriver::get`/`list`,
   `VectorDriver::query`).
4. Worker returns the tier `*Outcome` (already `Serialize` +
   secret-free); the server relays it as the HTTP body.

## CLI usage

`noetl ehdb query ...` mirrors the endpoints. Table output by
default; `--json` for the raw response. The CLI resolves the server
URL, gateway-proxy mode, and session token exactly like the other
`noetl` subcommands.

```bash
# List executions (optionally filtered / paginated)
noetl ehdb query executions
noetl ehdb query executions --status RUNNING --limit 20 --offset 0
noetl ehdb query executions --json

# One execution's derived state
noetl ehdb query execution 1234567890
noetl ehdb query execution 1234567890 --json

# The event read-model for an execution
noetl ehdb query events 1234567890
noetl ehdb query events 1234567890 --limit 200 --after 1234567900 --json
```

Example table:

```
┌────────────┬───────────┬──────────────────┬────────┬──────────────────────┐
│ execution_id │ status    │ path             │ events │ started_at           │
├────────────┼───────────┼──────────────────┼────────┼──────────────────────┤
│ 1234567890 │ COMPLETED │ weather/forecast │ 7      │ 2026-07-06T18:00:00Z │
└────────────┴───────────┴──────────────────┴────────┴──────────────────────┘
(1 rows)
```

## Remaining slices

The first slice ships the projection/read-model surface + the raw
data-plane routing seam (stubbed). Follow-ups, each landing behind
the same `/api/ehdb/tiers/{tier}` seam:

1. **Worker-side query handler** — the drive command + worker
   dispatch that turns the `501` seam into a live route, invoking the
   `ehdb_reference` tier drivers under the data-plane guard.
2. **Raw event-log scan** (`tier=eventlog`) — `EventLogDriver::scan_global`
   / `read_execution` exposed as raw records (vs the projected
   read-model).
3. **KV** (`tier=kv`) — `KvStateDriver::get` / `scan` (bucket + prefix).
4. **Object** (`tier=object`) — `ObjectBlobDriver::get` / `list` /
   `locate` (metadata only; secret-free).
5. **Vector** (`tier=vector`) — `VectorDriver::query` (collection +
   top-k retrieval).
6. **Sharded global scan** — per-shard fan-out + k-way merge for
   `GET /api/ehdb/events` under multi-shard prod.

## Related

- [Projection / Read-Model Engine](Design-Projection-Read-Model-Engine)
  — the read-model views this API mirrors.
- [Event-Log Core Engine](Design-Event-Log-Core-Engine) — the raw
  event-log tier behind the routing seam.
- [Backend Configuration](Backend-Configuration) — per-tier backend
  resolution the worker uses when serving routed queries.
- [RFC: Completion Program](RFC-Server-EHDB-Coupling-and-Storage-Substrate)
  — the loose-coupling boundary this surface honours.
- [Roadmap](Roadmap) — phased plan.
