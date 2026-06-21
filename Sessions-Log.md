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
