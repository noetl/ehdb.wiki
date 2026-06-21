# Roadmap

This roadmap turns the EHDB vision into issue-sized phases. GitHub
issues are the executable source of truth for active work; this page is
the durable design index.

## Phase 0: Project Bootstrap

Tracking issue: [#1 Bootstrap EHDB Rust workspace and CI](https://github.com/noetl/ehdb/issues/1)

Goals:

- Add `noetl/ehdb` and `noetl/ehdb.wiki` to `ai-meta` as submodules.
- Create the initial wiki design pages.
- Create initial tracking issues and add them to the EHDB development
  project.
- Scaffold a Rust workspace with stable crate boundaries.
- Add CI-ready formatting, linting, and tests.

Acceptance:

- `cargo test --workspace` passes locally.
- README explains mission, boundaries, and first developer workflow.
- Wiki has Home, Architecture, Roadmap, and Sessions Log pages.

## Phase 1: Typed Core And Catalog Model

Tracking issue: [#2 Design catalog-as-database metadata model](https://github.com/noetl/ehdb/issues/2)

Goals:

- Define durable identifiers for tenant, namespace, table, snapshot,
  transaction, and object references.
- Define Arrow-native column/type metadata.
- Implement an in-memory transactional catalog reference model.
- Add MVCC-style snapshot IDs and optimistic transaction records.

Acceptance:

- Catalog table create/read/update tests pass.
- Snapshot metadata is immutable after commit.
- Catalog mutations produce typed transaction records.

## Phase 2: Object Storage Layer

Tracking issue: [#3 Define immutable object storage layer](https://github.com/noetl/ehdb/issues/3)

Goals:

- Define an object-store trait for put/get/list/delete-free immutable
  writes.
- Implement local filesystem adapter for tests.
- Add S3-compatible, GCS, and Azure Blob designs before implementation.
- Define object naming layout for tenant/namespace/table/snapshot.

Acceptance:

- Local adapter can write/read immutable Arrow IPC and Parquet test
  objects.
- Object references are catalog-addressable and content-checked.
- Delete behavior is explicit and conservative.

## Phase 3: Transaction Log Boundary

Tracking issue: [#4 Define transaction log and MVCC snapshot boundary](https://github.com/noetl/ehdb/issues/4)

Goals:

- Define transaction log trait and append/read semantics.
- Implement local file or in-memory reference log.
- Keep consensus engine pluggable behind the trait.
- Model commit ordering and replay into catalog state.

Acceptance:

- Replay reconstructs catalog state from log records.
- Duplicate transaction IDs are rejected deterministically.
- Crash/restart simulation works for the local reference log.

## Phase 4: Arrow Flight Read Path

Goals:

- Add service crate boundary for catalog and scan APIs.
- Implement Arrow Flight read path for catalog/table scan fixtures.
- Add client smoke tests.

Acceptance:

- CLI can create a table, write a small batch, and read it back as an
  Arrow stream.
- Flight endpoint has bounded logging and avoids high-frequency INFO
  noise.

## Phase 5: NoETL Integration Prototype

Tracking issue: [#5 Plan NoETL integration path for EHDB system store](https://github.com/noetl/ehdb/issues/5)

Goals:

- Add NoETL playbook step integration for EHDB catalog operations.
- Run local kind validation before any GKE rollout.
- Keep gateway as gatekeeper and NoETL workers as atomic compute.

Acceptance:

- A NoETL playbook can write and read EHDB-backed metadata in local kind.
- No gateway direct database touch is introduced.
- Wiki and NoETL docs are updated with the public integration surface.

## Phase 6: PostgreSQL Replacement Path

Goals:

- Map current NoETL PostgreSQL tables to EHDB catalog/system tables.
- Define migration and dual-write/verify strategy.
- Add compatibility layer only where necessary.

Acceptance:

- NoETL can run a non-production execution flow with EHDB as the system
  store.
- Rollback path is documented.
- GKE rollout is gated by local kind validation.

## Standing Engineering Rules

- Rust-first implementation.
- Product code stays in `noetl/ehdb`, not `ai-meta`.
- Design is maintained in this wiki as public surfaces evolve.
- Issues track work; `ai-meta` memory tracks cross-repo platform
  decisions only.
- Logging changes include flood-check rationale.
- Container image work validates in local kind before GKE.
