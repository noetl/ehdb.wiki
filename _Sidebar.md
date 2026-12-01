# EHDB

- [Home](Home)
- [Architecture](Architecture)
- [Architecture — the four engines](Architecture-Four-Engines)
- [Architecture — resilient KV core](Architecture-Resilient-KV-Core)
- [Consistency Invariants (per tier)](Consistency-Invariants)
- [Roadmap](Roadmap)
- [Sessions Log](Sessions-Log)
- [Claude Handoff](Claude-Handoff-EHDB-NoETL-Integration)
- [RFC: Completion Program](RFC-Server-EHDB-Coupling-and-Storage-Substrate)
- [RFC: External EHDB Driver](RFC-External-EHDB-Driver)

## Programs

- [Layered Platform (L0→L3; NATS takeover = L1)](Program-EHDB-NATS-Takeover)

## Kind validation

- [Kind Full-Functionality Validation](Kind-Full-Functionality-Validation)

## Query interface

- [EHDB Query Interface](EHDB-Query-Interface)

## Runbooks

- [L1 Command-Bus Cutover (T4/T5 — prepared, human-gated)](Runbook-L1-Command-Bus-Cutover)
- [Prod Cutover — Event-Log Tier (Phase 9, Tier 1)](Runbook-Prod-Cutover-EventLog)
- [Runbook: Async Event-Log Mirror](Runbook-Async-Event-Log-Mirror)
- [Incident: 2026-11-28 EHDB alert flood](Incident-2026-11-28-EHDB-Alert-Flood)
- [Durable Event-Log — Prod Durability Sign-off (§C, slice 6)](Runbook-Durable-EventLog-Prod-Signoff)

## Design notes

- [Event-Log Core Engine (Phase 6)](Design-Event-Log-Core-Engine)
- [Bloom filters (scheme 2, #438)](Bloom-Filters)
- [L0 crash & restart invariants (#426)](L0-Crash-and-Restart-Invariants)
- [Durable Event-Log Backend (Phase 9 prereq)](Design-Durable-EventLog-Backend)
- [Projection / Read-Model Engine (Phase 7)](Design-Projection-Read-Model-Engine)
- [KV/State + Object/Blob + Vector Engines (Phase 8)](Design-KV-Object-Vector-Engines-Phase-8)
- [Backend Configuration (Phase 10)](Backend-Configuration)
- [Performance & Load Testing](Design-Performance-and-Load-Testing)
- [Measures: L0 engine](Measures-L0-Engine)

## GitHub

- [Repository](https://github.com/noetl/ehdb)
- [Issues](https://github.com/noetl/ehdb/issues)
- [Project](https://github.com/orgs/noetl/projects/4/views/1)
- [Embedded-State Foundations](Embedded-State-Foundations)
- [Design — Execution Chain Store](Design-Execution-Chain-Store)
- [Replica Backfill](Design-Replica-Backfill)
- [Tail Replication](Design-Tail-Replication)
- [North star: distributed registry](North-Star-Distributed-Registry)
