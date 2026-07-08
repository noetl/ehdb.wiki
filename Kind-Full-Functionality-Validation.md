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

| Set | Run | PASS | FAIL/blocked | Notes |
| :-- | --: | --: | --: | :-- |
| Core self-contained gate | 65 | **61** | 4 | 2 platform bugs (pagination-continuation, large-result-resolve) |
| Extended in-cluster-infra | 20 | **9** | 11 | 1 platform (same resolve bug), 4 setup, 6 fixture-drift |
| EHDB probes | 2 | **2** | 0 | pft_sql_probe_v2, large_tabular_result_test |
| **Distinct green** | | **~70** | | platform execution model is healthy in kind |

**Two real platform bugs** surfaced (each hits multiple fixtures, one
root cause each). Everything else non-green is credential setup or
fixture DSL drift, not a platform defect. The core execution model
(offserver drive + orchestrate + materialize + save/loop/iterator/
playbook-composition + container/k8s-job dispatch + NATS KV +
large-tabular offload) is **green in kind**.

---

## 1. Established baseline (2026-07-07)

Before this session the data plane was version-skewed and backlogged.
It is now standardised to one coherent baseline:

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

**FAIL (4) — two platform root causes:**

| Playbook | Category | Failure | Root cause |
| :-- | :-- | :-- | :-- |
| `tests/pagination/max_iterations` | SELF-CONTAINED | wedged at first page (14 events, no advance past `fetch_with_limit`) | **BUG-1** pagination iteration/retry continuation |
| `tests/pagination/retry` | SELF-CONTAINED | wedged at first page (14 events) | **BUG-1** (same) |
| `tests/output_select_test` | SELF-CONTAINED | `call.error`: `/api/result/resolve` → 404 result-not-found | **BUG-2** large-result output_select resolve |
| `tests/storage_tiers_test` | SELF-CONTAINED | `/api/result/resolve` → 404 | **BUG-2** (same) |

### 3b. Extended in-cluster-infra + coverage — 9 PASS / 11 non-green (20 run)

**PASS (9):** `test_nats_kv` (NATS KV), `oversize_command_context`,
`resolve_by_urn_test`, `side_effect_barrier`,
`container_callback_happy_path` (**container / k8s-job dispatch**),
`keychain_test`, `large_tabular_result_test`, `playbook_composition`
(verified COMPLETED), `control_flow_workbook`.

**Non-green (11), triaged:**

| Playbook | Failure | Class |
| :-- | :-- | :-- |
| `tests/gcs_storage_test` | `/api/result/resolve` 404 | **BUG-2** (platform, 3rd fixture) |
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

### Platform bugs (need a code fix + kind revalidate)

- **BUG-1 — pagination iteration/retry continuation wedge.**
  `test_pagination_max_iterations` + `test_pagination_retry` stall after
  the first page: `fetch_with_limit` completes one iteration, then the
  orchestrator re-drives `__orchestrate__` repeatedly without advancing
  (14 events, no terminal). The simpler pagination fixtures
  (basic/cursor/offset/pipeline) pass, so it is specific to the
  iteration-count / retry continuation path. Owner: server/worker
  orchestrate. Both were green on 2026-06-14 → a regression since
  (server v3.53.0 / worker v5.70.0). **File a sub-issue.**
- **BUG-2 — large-result `output_select` / storage-tier resolve 404.**
  `output_select_test`, `storage_tiers_test`, `gcs_storage_test` all
  fail: the result is externalized, but a later `/api/result/resolve`
  returns `404 result not found`. Basic large-result extraction
  (`large_result_extraction`, `large_tabular_result`) passes, so it is
  specific to `output_select`-extracted results being resolved from a
  storage tier. Owner: server result-resolve + worker externalization.
  **File a sub-issue.**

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
