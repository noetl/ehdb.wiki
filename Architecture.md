# Architecture

EHDB is an Arrow-native distributed database and catalog platform for
NoETL. It is designed to store both operational metadata and historical
analytical data while separating transactional metadata from immutable
object-store-resident data.

## Product Shape

EHDB combines:

- FoundationDB-style small transactional metadata.
- Iceberg-style table metadata and snapshot semantics.
- Object-store-native immutable file storage.
- ClickHouse-style analytical read paths over columnar data.
- Arrow Flight and Arrow IPC as native data movement formats.
- Multi-cloud replication and placement policy.

EHDB should first serve NoETL as its durable system database, then
become a standalone open-source Rust database.

## NoETL Execution Model Fit

EHDB must honor the NoETL boundary:

```text
gateway = gatekeeper
worker = atomic compute
playbook = ephemeral blueprint
shared cache = state vehicle
event log = source of truth
```

Implications:

- Gateway routes and authorizes requests; it does not embed data-touch
  logic.
- Workers perform bounded compute units and do not hold slots while
  waiting for external callbacks.
- EHDB clients should use explicit APIs/protocols, not direct access to
  internal object layouts.
- Event logs and transaction logs are authoritative; caches are
  accelerators only.
- Tenant state must be explicit in catalog metadata, placement policy,
  and ACLs.

## First-Class Catalog

The catalog is not an external service bolted onto the database. It is
stored inside EHDB as native transactional tables.

Catalog domains:

- Tenants and namespaces.
- Databases, schemas, tables, and views.
- Columns and Arrow data types.
- Partitions, manifests, snapshots, and file references.
- Statistics, indexes, and data skipping metadata.
- Lineage and execution provenance.
- ACLs, grants, and policy bindings.

The catalog must be small, transactional, and strongly consistent for
metadata mutations. Analytical data files can be immutable and
eventually replicated under explicit placement rules.

## Storage Model

EHDB separates metadata and data:

| Layer | Shape | Durability |
|---|---|---|
| Transaction log | Ordered metadata mutations | Replicated consensus log |
| Catalog tables | Typed metadata state | MVCC over transactional metadata |
| Data files | Arrow IPC, Parquet, blobs | Object storage |
| Snapshots | Manifest and file sets | Catalog + object references |

Initial object stores:

- S3-compatible storage.
- Google Cloud Storage.
- Azure Blob Storage.
- Local filesystem adapter for tests.

## Compute Model

EHDB separates writes and reads:

- Write nodes validate catalog mutations, commit transaction log entries,
  and publish immutable data files.
- Read nodes serve snapshot-consistent scans, catalog lookups, and Arrow
  Flight streams.
- Compaction and maintenance workers run as bounded jobs.
- NoETL workers can call EHDB as atomic compute steps without becoming
  long-lived data services.

## Protocols

Required early protocols:

- Rust library API for internal crates.
- gRPC control API for catalog and transaction operations.
- Arrow Flight for columnar result movement.

Candidate later protocols:

- PostgreSQL wire compatibility for migration and tooling.
- SQL query endpoint once the planner/executor boundary is clear.
- Iceberg REST catalog compatibility if it does not force an external
  catalog dependency.

## Tenant And Region Model

EHDB is multitenant by design.

Every durable object should carry enough identity to route and audit:

- Tenant.
- Namespace.
- Region or placement scope.
- Table/snapshot identity.
- Data classification and residency policy.
- Writer identity and lineage origin.

## Initial Crate Boundaries

The first Rust workspace should keep boundaries explicit:

- `ehdb-core`: identifiers, error types, Arrow datatype helpers,
  transaction primitives.
- `ehdb-catalog`: typed catalog model and in-memory reference catalog.
- `ehdb-storage`: object-store abstraction and local adapter.
- `ehdb-server`: future service entry point.
- `ehdb-cli`: development CLI for smoke tests and admin workflows.

Early code should prioritize type contracts and testable behavior over
distributed consensus. Raft/Paxos integration belongs behind a
transaction-log trait once the metadata model is stable.

## Non-Goals For The First Milestone

- Full SQL engine.
- Production consensus implementation.
- PostgreSQL wire protocol.
- Multi-region replication.
- NoETL production cutover.
- Persistent per-tenant agent or MCP processes.

These are important later, but they should not block the first durable
Rust model and local developer loop.
