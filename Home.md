# EHDB Wiki

EHDB is the Event Horizon Database for the NoETL ecosystem: an
Arrow-native distributed database and catalog platform that stores
operational metadata transactionally and stores analytical/historical
data in multi-cloud object storage.

The goal is broader than a PostgreSQL replacement, Iceberg catalog,
ClickHouse-style analytical engine, or object-store adapter alone. EHDB
is intended to become the core storage substrate for the NoETL
multitenant distributed operating-system cloud platform.

## Mission

EHDB provides a unified foundation for:

- NoETL operational metadata and system-of-record state.
- First-class catalog data: tables, schemas, partitions, statistics,
  lineage, ACLs, tenants, and namespace bindings.
- Historical analytical data resident in object storage.
- Transaction logs, MVCC snapshots, and immutable data files.
- Arrow-native inter-service communication and serialization.
- Distributed read/write separation across regions, clusters, and
  clouds.

## Design Boundary

EHDB must stay aligned with the NoETL execution model:

```text
gateway = gatekeeper
worker = atomic compute
playbook = ephemeral blueprint
shared cache = state vehicle
event log = source of truth
```

No client or gateway should reach directly into EHDB internals. NoETL
data-touch behavior happens inside playbook steps or EHDB-owned service
boundaries. EHDB must not require persistent per-tenant AI-agent or MCP
server processes to hold state between requests.

## Initial Architecture

```text
EHDB
|-- Catalog
|   |-- Tables
|   |-- Schemas
|   |-- Partitions
|   |-- Statistics
|   |-- Lineage
|   `-- ACLs
|
|-- Transaction Log
|
|-- Object Storage
|   |-- Parquet
|   |-- Arrow IPC
|   |-- Iceberg-compatible tables
|   `-- Blobs
|
|-- Query Engine
|
`-- Replication Engine
```

The catalog itself lives inside EHDB. The design should avoid an
external PostgreSQL dependency for EHDB metadata durability once the
system reaches its self-hosting milestone.

## Core Pages

- [Architecture](Architecture): execution model, component boundaries,
  durability model, protocol direction.
- [Roadmap](Roadmap): phased implementation plan from Rust crate
  skeleton to NoETL system-of-record migration.
- [Sessions Log](Sessions-Log): chronological design and implementation
  notes.

## Repository Links

- Code: https://github.com/noetl/ehdb
- Wiki: https://github.com/noetl/ehdb/wiki
- Issues: https://github.com/noetl/ehdb/issues
- Project: https://github.com/orgs/noetl/projects/4/views/1

## Conventions

- Keep product code in `noetl/ehdb`.
- Keep durable design pages in this wiki.
- Track executable work in GitHub issues and the EHDB project board.
- Keep `ai-meta` limited to orchestration state, submodule pointers,
  cross-repo coordination notes, and compact platform memory.
- Validate containerized NoETL integration in local kind before GKE.
