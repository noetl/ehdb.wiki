# Sessions Log

## 2026-06-20: Bootstrap EHDB Into NoETL

Context:

- `noetl/ehdb` was created as the future Event Horizon Database.
- `ai-meta` added the code repository and wiki as submodules.
- EHDB is positioned as the core database storage layer for the NoETL
  multitenant distributed operating-system cloud platform.

Design decisions:

- EHDB stores both operational metadata/catalog data and historical
  analytical data.
- The catalog lives inside EHDB as first-class transactional metadata.
- Object storage holds immutable data files: Arrow IPC, Parquet,
  Iceberg-compatible tables, and blobs.
- Metadata is native EHDB state, not an external PostgreSQL dependency
  once EHDB reaches self-hosting.
- Early implementation starts with Rust workspace boundaries and local
  reference adapters before distributed consensus.

Initial mission statement:

> EHDB is an Arrow-native distributed database and catalog platform that
> stores metadata transactionally and data in multi-cloud object storage,
> providing a unified foundation for operational, analytical, and
> historical workloads.

Next actions:

- Create and track bootstrap/design issues in `noetl/ehdb`.
- Scaffold Rust crates and local tests.
- Keep the wiki current as the code shape changes.

Issues opened:

- [#1 Bootstrap EHDB Rust workspace and CI](https://github.com/noetl/ehdb/issues/1)
- [#2 Design catalog-as-database metadata model](https://github.com/noetl/ehdb/issues/2)
- [#3 Define immutable object storage layer](https://github.com/noetl/ehdb/issues/3)
- [#4 Define transaction log and MVCC snapshot boundary](https://github.com/noetl/ehdb/issues/4)
- [#5 Plan NoETL integration path for EHDB system store](https://github.com/noetl/ehdb/issues/5)

## 2026-06-20: Domain-Specific NoETL Storage Direction

Direction update:

- EHDB should be a NoETL-domain-specific storage system, not a generic
  database that happens to serve NoETL.
- EHDB should grow to absorb the NoETL platform roles currently served
  by PostgreSQL, NATS JetStream, external object stores, Qdrant, and
  ClickHouse.
- RAG support is first-class: documents, chunks, embedding metadata,
  vector index metadata, retrieval policies, tenant context, and
  execution lineage belong in the EHDB model.
- NATS JetStream functionality should be represented as EHDB-native
  stream logs, durable consumers, replay cursors, ack state, and
  retention policy. A NATS bridge may exist for migration, but the target
  state is EHDB-owned stream durability.

Architectural implication:

> NoETL should see EHDB as the storage system. Cloud object APIs,
> vector-index files, analytical columnar layouts, and stream persistence
> may exist internally, but they should not remain separate permanent
> NoETL platform dependencies.

Tracking issue:

- [#6 Define NoETL-native storage scope: streams, RAG, and dependency collapse](https://github.com/noetl/ehdb/issues/6)

## 2026-06-20: Stream And Retrieval Foundation Branch

Implementation branch:

- `kadyapam/ehdb-stream-retrieval-foundation`

Implemented first local reference models:

- `ehdb-stream`: typed NoETL stream records, subjects, retention policy,
  durable consumers, replay cursors, and ack state.
- `ehdb-retrieval`: documents, chunks, embedding metadata, model
  identity, dimension validation, and tenant/namespace-scoped text
  lookup fixtures.
- `ehdb-core`: shared stream, consumer, document, chunk, and embedding
  model identifiers.

Validation:

- `cargo fmt --all --check`
- `cargo test --workspace`

This is intentionally pre-distributed and pre-service. The point is to
make the NoETL-native replacement surfaces concrete before adding
network protocols, consensus, or persistence adapters.
