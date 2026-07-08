# Kind Full-Functionality Validation

**Phase 1 — Inventory, baseline, first run (2026-07-07).**

Alesha's directive: *complete full functionality in the LOCAL kind
cluster first — test all playbooks — before any GKE deployment.* This
page is the living test matrix that defines what "done in kind" means.
It is the single source Alesha uses to scope the remaining work before
GKE.

- **Cluster:** `kind-noetl` (podman machine `noetl-dev`), namespace
  `noetl`. Nothing else runs here — free to redeploy.
- **Scope:** LOCAL kind only. No GKE / prod action in this track.
- **Ground truth:** `kubectl` + Postgres `noetl.event`/`noetl.command`
  + NATS JetStream + the server HTTP API. The immutable `noetl.event`
  log (Postgres) is never purged.

---

## 0. Headline

> **Update 2026-07-08 — both platform bugs FIXED + kind-revalidated.**
> BUG-1 (pagination self-loop wedge) and BUG-2 (large-result artifact-get
> resolve 404) are fixed and merged: `noetl/server#278` → **v3.53.1**,
> `noetl/worker#173` → **v5.70.2** (umbrella `noetl/ai-meta#179`). All five
> affected fixtures reach terminal `COMPLETED` in kind on the fix build
> (server `v3.54.0-rc2` / worker `v5.71.0-rc1`, code-equivalent to the
> released versions). Evidence in §3a/§5. Core gate is now **65/65**.

| Set | Run | PASS | FAIL/blocked | Notes |
| :-- | --: | --: | --: | :-- |
| Core self-contained gate | 65 | **65** | 0 | both platform bugs FIXED (pagination-continuation, large-result-resolve) |
| Extended in-cluster-infra | 20 | **10** | 10 | resolve bug FIXED; remaining = 4 setup, 6 fixture-drift |
| EHDB probes | 2 | **2** | 0 | pft_sql_probe_v2, large_tabular_result_test |
| **Distinct green** | | **~73** | | platform execution model is healthy in kind |

**The two platform bugs first surfaced here are now FIXED** (see §5 for the
root cause + fix of each). Remaining non-green is credential setup or
fixture DSL drift, not a platform defect. The core execution model
(offserver drive + orchestrate + materialize + save/loop/iterator/
playbook-composition + container/k8s-job dispatch + NATS KV +
large-tabular offload) is **green in kind**.

---

## 1. Established baseline

> **Baseline left after the 2026-07-08 bug-fix session:** server
> `noetl-server:v3.54.0-rc2`, all four worker pools `noetl-worker:v5.71.0-rc1`
> — local builds of the merged fix branches, **code-equivalent to released
> server v3.53.1 / worker v5.70.2** (`noetl/server#278` + `noetl/worker#173`).
> EHDB config, `durable_segment` on the user pool, and
> `NOETL_STATE_BUILDER=offserver` are unchanged from the 2026-07-07 baseline
> below. This is the clean, uniform baseline the follow-up external-integration
> sweep runs on.

Baseline as first standardised (2026-07-07); versions below superseded by the
fix build noted above.

| Component | Image | EHDB config |
| :-- | :-- | :-- |
| `noetl-server-rust` | `noetl-server:v3.53.0` | `/api/ehdb/*` query interface live |
| `noetl-worker-rust` (user pool) | `noetl-worker:v5.70.0` | EHDB tiers **shadow**; event-log backend **durable_segment** on `/ehdb-durable` PVC |
| `noetl-worker-system-pool` | `noetl-worker:v5.70.0` | EHDB tiers **shadow**; default (in-memory) event-log backend |
| `noetl-worker-rust-subscription-pool` | `noetl-worker:v5.70.0` | EHDB tiers **shadow** |
| `noetl-subscription-runtime` | `noetl-worker:v5.70.0` | subscription/spool harness |

**Recommended kind baseline (standardise on this):**

- **One worker version across all pools — v5.70.0.** Before this
  session only the user pool was on v5.70.0; the other three ran
  v5.69.0. v5.70.0 is byte-identical to v5.69.0 on the non-durable
  path, so unifying removes a variable at zero behavioural cost.
- **EHDB tiers = shadow everywhere.** Event-log / projection / KV /
  object / vector run as read-only, secret-free mirrors. Shadow proves
  EHDB observation without changing playbook behaviour — the right
  default for functional validation.
- **Durable event-log backend stays shadow (non-primary).** The
  `durable_segment` disk substrate runs only on the user pool where the
  `/ehdb-durable` PVC is mounted; it is byte-identical and
  non-authoritative (`noetl.event` in Postgres remains source of
  truth). Segments grew 26.9 MB → 32.3 MB across this session's runs —
  live proof it writes, still non-primary.
- **State builder = offserver** (the production execution shape).

**Why:** the smallest, most boring config that still exercises the real
production execution model (offserver + EHDB shadow), so playbook
results are attributable to the platform, not a config permutation.

### Baseline reset performed this session

The cluster arrived carrying a full day of experiment residue that was
**starving new executions** (they wedged after step 1). Root cause and
fix:

- **Symptom:** self-contained playbooks (`test/actions`, `hello_world`)
  never reached a terminal event — stuck after the first
  `command.completed`, `completed_at: null`.
- **Cause:** the system pool's NATS command consumer
  (`noetl_worker_pool_system` on `NOETL_COMMANDS`) carried a ~720-deep
  backlog of stale `__orchestrate__` (wasm) re-drives from the day's
  experiments, draining at ~0.6 hops/sec → new executions queued behind
  it ~20 min. Leaked consumers held stream retention:
  `noetl_worker_pool_drifttest` (23,992 msgs, never delivered, orphaned
  since 2026-06-18) and 8 abandoned ephemeral consumers on
  `noetl_events` (39,258 msgs each) from prior tail-attach /
  state-builder experiments.
- **Fix (kind disposable; Postgres `noetl.event` untouched):** purged
  the stale `NOETL_COMMANDS` backlog (→ 0), deleted the leaked
  `drifttest` + 8 orphaned `noetl_events` consumers, rolled all pools to
  v5.70.0 (fresh consumer binds).
- **Result:** `hello_world` end-to-end in **4 s**; EHDB projection query
  returns fresh executions as `COMPLETED`/terminal with no lag.

> **Baseline-hygiene finding:** kind accumulates NATS consumer +
> command-stream cruft across experiment sessions that silently
> throttles execution throughput. A *purge-backlog + drop-leaked-
> consumers + assert-single-worker-version* step belongs in the
> kind-validation runbook. Transport hygiene only — the Postgres event
> log is the durable record and is never touched.

---

## 2. Playbook catalog (inventory)

Full corpus across the repos, categorised by kind-runnability.

### Grand totals

| Source tree | Files | Self-contained | Cred-blocked | Needs-setup | Infra/deploy | GKE-only |
| :-- | --: | --: | --: | --: | --: | --: |
| `repos/e2e/fixtures/playbooks` + `repos/noetl/tests/fixtures` | 166 | 93 | 70¹ | 3 | — | — |
| `repos/ops/automation` + `repos/travel` | 102 | 49² | 5 | — | 46 | 2 |
| **Total** | **268** | | | | | |

¹ The e2e "cred-blocked" bucket over-counts: any fixture using `http`
was marked cred-blocked, but many hit the **in-cluster** test-server
(`paginated-api`, `:30555`) or public no-auth APIs and run in kind with
no external creds (proven — the core set's `http_test`, most
`pagination/*`, and `http_retry_*` are green). The genuine external-cred
set: Auth0, OpenAI/Anthropic, Amadeus, Duffel, HotelBeds, Google
Places/Maps, Firestore, Snowflake, IBKR, real GCS/Secret-Manager (WI),
quantum/CUDA-Q.

² The ops "self-contained" bucket includes shell/agent automation and
MCP-backend templates that aren't data-playbook validations (`ai_os/*`,
`mcp/*`, `slm/*` templates). The meaningful runnable-in-kind ops set is
the `development/validate-*` routing/credential fixtures + examples.

### Category legend

- **SELF-CONTAINED** — python, duckdb, in-cluster postgres/nats, loop/
  save/iterator, playbook composition, container/k8s-job dispatch.
- **IN-CLUSTER-INFRA** — needs an in-cluster backend that IS
  provisioned here (minio for gcs/s3, kafka, pubsub emulator, ducklake).
- **CRED-BLOCKED** — needs a real external third-party credential.
- **INFRA/DEPLOY** — an ops recipe that builds/deploys infra.
- **GKE-only** — explicit GKE cluster management.

### Credential inventory (34 registered in kind)

In-cluster/local aliases that make IN-CLUSTER-INFRA runnable: `pg_k8s`,
`pg_local`, `pg_demo`, `gcs_hmac_local`, `s3_spool_minio`, `kafka_e2e`*,
`pubsub_e2e`*, `nats_e2e`, `noetl_ducklake_catalog`, `nats_system`.
External creds present but pointing at real services (still
cred-blocked for self-contained): `sf_test`, `ib_paper`/`ib_gateway`,
`auth0_client`, `duffel_token`, `google_oauth`, `tradetrend_noetl`.
(* `kafka_e2e`/`pubsub_e2e` currently fail decryption — see §5.C.)

---

## 3. Test matrix — runs executed this session

All runs via register → execute → poll
(`repos/e2e/scripts/rust_regression_run.sh`) against
`http://localhost:8082` on the v5.70.0 baseline. RUNNING-at-poll-cap
fixtures were re-checked to their **true terminal state** via
`/api/ehdb/executions/{id}` (the 48s harness poll window under-scores
heavy/long fixtures).

### 3a. Core self-contained gate — 61 PASS / 4 FAIL (65 run)

**PASS (61):** all of — basic python/args/loops/vars, control-flow
routing + workbook, fanout/reduce, GUI widget render tree, duckdb,
postgres (jsonb, retry, iterator-save), http (test/retry/status),
most pagination (basic/cursor/offset/pipeline), heavy-payload &
OOM-stress chunk workers, heavy-loop-aggregation (527 events),
playbook composition, save-storage (all tiers/edge/delegation),
keychain google_id_token (comparison + test), large-result extraction,
lease-expiry, script-loading, json-serialization.

Three of these (`heavy_payload_pipeline_in_step`,
`heavy_loop_aggregation`, `playbook_composition`) were marked RUNNING by
the harness but verified **COMPLETED/terminal** by event inspection —
counted PASS.

**FAIL (4) — two platform root causes — ALL FIXED 2026-07-08 (now PASS):**

| Playbook | Category | Was | Now (fix build) |
| :-- | :-- | :-- | :-- |
| `tests/pagination/max_iterations` | SELF-CONTAINED | **BUG-1** wedged at 14 events | ✅ COMPLETED (34 ev) — eid 333161728579735552 |
| `tests/pagination/retry` | SELF-CONTAINED | **BUG-1** wedged at 14 events | ✅ COMPLETED (48 ev) — eid 333161730580418560 |
| `tests/output_select_test` | SELF-CONTAINED | **BUG-2** `/api/result/resolve` → 404 | ✅ COMPLETED (31 ev) — eid 333161732509798400 |
| `tests/storage_tiers_test` | SELF-CONTAINED | **BUG-2** `/api/result/resolve` → 404 | ✅ COMPLETED (55 ev) — eid 333161735034769408 |

### 3b. Extended in-cluster-infra + coverage — 10 PASS / 10 non-green (20 run)

**PASS (10):** `test_nats_kv` (NATS KV), `oversize_command_context`,
`resolve_by_urn_test`, `side_effect_barrier`,
`container_callback_happy_path` (**container / k8s-job dispatch**),
`keychain_test`, `large_tabular_result_test`, `playbook_composition`
(verified COMPLETED), `control_flow_workbook`, and now
`tests/gcs_storage_test` (**BUG-2 fixed** — COMPLETED, 25 ev, eid
333161736813154304).

**Non-green (10), triaged:**

| Playbook | Failure | Class |
| :-- | :-- | :-- |
| ~~`tests/gcs_storage_test`~~ | ~~`/api/result/resolve` 404~~ | **BUG-2 FIXED** (now PASS — see above) |
| `subscription_kafka_drain` | `credential fetch 'kafka_e2e' HTTP 500 Decryption failed` | **SETUP-C** cred-store decryption |
| `subscription_pubsub_drain` | `credential fetch 'pubsub_e2e' HTTP 500 Decryption failed` | **SETUP-C** |
| `internet_postgres_gcs_hmac` | `Credential alias 'pg_tutorial' not found` | **SETUP-D** missing alias (trivial) |
| `ducklake_test` | `Credential alias 'noetl_connection' not found` | **SETUP-D** missing alias (trivial) |
| `multi_playbook_batch` | malformed tool config (pre-dispatch deserialization) | **FIXTURE-E** DSL drift |
| `http_to_postgres_transfer` | `Target connection string required` (no `auth:` on transfer) | **FIXTURE-E** (no-default-connection) |
| `container_postgres_init` | `Invalid container config: invalid type: map, expected a seq` | **FIXTURE-E** schema drift |
| `tradedb/create-db` | `Invalid postgres config: missing field 'query'` | **FIXTURE-E** schema drift |
| `tradedb/bootstrap` | `Invalid postgres config: missing field 'query'` | **FIXTURE-E** |
| `spike/spike_e2e_test` | EXEC_FAIL (agent tool; register/execute failed) | **FIXTURE-E** |

### 3c. EHDB probes (task-called-out) — 2 PASS

| Playbook | Result | Evidence |
| :-- | :-- | :-- |
| `automation/pft_sql_probe_v2` | **PASS** | eid 333126210773061632 COMPLETED |
| `tests/large_tabular_result_test` | **PASS** | eid 333126229416742912 COMPLETED |

### 3d. EHDB tier liveness (shadow)

| Tier | State | Evidence |
| :-- | :-- | :-- |
| Event-log (durable_segment) | **live** (user pool) | `/ehdb-durable` 26.9→32.3 MB across runs |
| Projection / read-model | **live + queryable** | `/api/ehdb/executions/{id}` returns fresh execs COMPLETED/terminal; `/events` returns rows |
| KV / Object / Vector | shadow | tiers `shadow` on all pools |
| Query interface | **live** | `/api/ehdb/executions[/{id}[/events]]` end-to-end |

---

## 4. Cred-blocked playbooks (real external secrets — deferred)

Not part of the kind-green gate. Deferred until run with real creds or
a provider sandbox bundle:

- **Auth (external IdP):** `api_integration/auth0/*` — real Auth0 tenant.
- **LLM:** `ops/{execution_ai_analyze,playbook_ai_explain,playbook_ai_generate}`,
  Muno planner OpenAI dispatch.
- **Travel providers:** Amadeus, Duffel, HotelBeds
  (hotels/activities/transfers), Google Places/Maps, Firestore MCP.
- **Data warehouse:** `snowflake_postgres`, `http_to_databases`,
  `tooling_non_blocking` (real Snowflake).
- **Brokerage:** `interactive_brokers/*` (live IBKR gateway).
- **Real cloud identity:** `keychain/google_id_token/*`, `oauth/google_*`,
  `test_gcs_storage` (WI variant), `test_gke_lifecycle`, `quantum_cudaq`.

The Muno/travel SPA end-to-end (planner v66) is the flagship
cred-blocked flow — needs OpenAI + Google Places + Duffel + HotelBeds +
the gcs keychain simultaneously. Validating it in kind requires a
provider-sandbox credential bundle (Phase 2 decision for Alesha).

---

## 5. Remaining work to "all playbooks green in kind"

### Platform bugs — BOTH FIXED 2026-07-08 (umbrella `noetl/ai-meta#179`)

- **BUG-1 — pagination self-loop continuation wedge. ✅ FIXED**
  (`noetl/server#278` → orchestrate-core, **v3.53.1**). Root cause: a step
  whose own `next` arc re-enters itself (`src == target`, e.g.
  `fetch_with_limit → fetch_with_limit`) was never classified as a loop
  back-edge — the `#85` classifier gates on a **strict** recency test
  (`src.completed_at > target.completed_at`), which for a self-loop
  compares one step's `completed_at` to itself (`s > s` = false), so the
  arc fell through and the step wedged `Completed` with its exit arc left
  Pending (the 14-event stall). Two-cycle loops
  (`work → gate → work`) were unaffected, which is why only these two
  self-looping fixtures failed. Fix: treat a self-loop as a back-edge
  directly; termination stays guard-driven. Regression test
  `test_self_loop_reenters_and_terminates`. Revalidated:
  `max_iterations` COMPLETED (34 ev, 333161728579735552),
  `retry` COMPLETED (48 ev, 333161730580418560).
- **BUG-2 — large-result `artifact get` resolve 404. ✅ FIXED**
  (`noetl/server#278` + `noetl/worker#173` → **v3.53.1 / v5.70.2**). Root
  cause: under dual-write retirement (`NOETL_RESULT_STORE_DUAL_WRITE=false`
  + `NOETL_RESULT_MINT_AUTHORITATIVE=true`, #104 OQ5, frozen) the
  `noetl.result_store` row is never written — the #104 object tier is
  authoritative — but the worker still exposed the **legacy**
  `noetl://execution/…` ref as `_ref` and `GET /api/result/resolve` read
  only `result_store`, so `{{ step._ref }}` → `artifact get` 404'd. Basic
  large-result extraction passed because it only checks `_ref is defined`
  (never *resolves*). Three coordinated fixes: (1) worker exposes the
  **canonical logical URI** as `_ref` when the tier is authoritative;
  (2) server `/api/result/resolve` accepts both ref shapes and resolves a
  Canonical ref from the JSON object tier (placement-independent suffix
  match); (3) server lifts the `/api/internal/objects/{key}` PUT body
  limit to 64 MB (matching the `result_store` PUT) — without it the
  producer-stage silently 413'd `test_storage_tiers`' 15 MB
  `test_large_storage` result. Frozen OQ5 dual-write untouched (read-side
  only). Revalidated: `output_select` COMPLETED (31 ev, 333161732509798400),
  `storage_tiers` COMPLETED (55 ev, 333161735034769408),
  `gcs_storage` COMPLETED (25 ev, 333161736813154304).

### Setup gaps (kind provisioning — no code change)

- **SETUP-C — cred-store decryption.** `kafka_e2e` and `pubsub_e2e`
  fetch fails with `HTTP 500 Decryption failed` (encrypted with a stale
  master key; `pg_k8s` etc. decrypt fine). Blocks Kafka + Pub/Sub
  subscription validation. Fix: re-register those two creds against the
  current server key.
- **SETUP-D — missing credential aliases (trivial).** Register
  `pg_tutorial` (→ in-cluster postgres) and `noetl_connection`
  (→ ducklake/noetl DB) so `internet_postgres_gcs_hmac` and
  `ducklake_test` resolve their `auth:` refs.

### Fixture maintenance (DSL/schema drift — not platform bugs)

- **FIXTURE-E (6 fixtures):** `multi_playbook_batch`,
  `http_to_postgres_transfer` (needs `auth:` per no-default-connection),
  `container_postgres_init` (container config now a sequence),
  `tradedb/create-db` + `tradedb/bootstrap` (postgres step needs a
  `query` field), `spike_e2e_test`. Update fixtures to the current DSL.

### Process

1. Finish the runnable tail — run every remaining SELF-CONTAINED +
   IN-CLUSTER-INFRA fixture not yet executed and extend §3.
2. Fix BUG-1 + BUG-2 via submodule PRs → kind-revalidate.
3. Clear SETUP-C/D (kind provisioning) and FIXTURE-E (fixture PRs).
4. **Decide cred-blocked policy:** (a) stand up a provider-sandbox
   credential bundle in kind and make external-integration playbooks
   green, or (b) scope "done in kind" to self-contained + in-cluster-
   infra and treat external integration as a separate credentialed tier.
5. Codify the baseline-hygiene step (§1) in the kind runbook.
6. **Then, and only then, GKE.** No GKE action until the kind matrix is
   green to the scope Alesha picks in (4).

---

## Related

- [Home](Home) · [Roadmap](Roadmap) · [Sessions Log](Sessions-Log)
- [EHDB Query Interface](EHDB-Query-Interface)
- Rule: `agents/rules/deployment-validation.md` (kind-before-GKE).
