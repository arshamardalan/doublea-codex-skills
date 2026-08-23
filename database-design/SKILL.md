---
name: database-design
description: Select and design databases from workload, data model, consistency, transaction, query, search, scale, latency, operational complexity, and cost requirements without trend-driven choices.
---

# Database Design

Use this skill for new database selection, schema design, major query/data-model changes, indexing strategy, or storage architecture decisions.

## Principles

- Choose storage from workload and invariants, not trend or personal preference.
- Prefer the simplest datastore that satisfies consistency, query, transaction, scale, and operational needs.
- Model constraints explicitly; do not rely only on application code for critical invariants.
- Consider query patterns before schema and index decisions.
- Avoid premature sharding, polyglot persistence, or vector databases.
- Treat managed services and vendor lock-in as trade-offs, not automatic positives or negatives.
- Preserve data integrity first.

## Workflow

1. Identify data entities, relationships, invariants, lifecycle, sensitivity, and retention.
2. Identify read/write/query/search patterns, consistency and transaction requirements.
3. Estimate realistic scale, latency, availability, and operational constraints.
4. Compare credible datastore options only when the choice is non-trivial.
5. Choose schema, constraints, indexes, and access patterns that match the workload.
6. Identify failure, backup/restore, privacy, and migration consequences.
7. Request approval before introducing a new database service, paid infrastructure, or major storage migration.
8. Validate representative queries and integrity constraints where tooling permits.

## Selection dimensions

Consider as relevant:

- relational vs document/key-value/embedded/vector/search needs;
- transactions and consistency;
- joins/relations and query flexibility;
- write/read patterns and contention;
- indexing and search behavior;
- expected scale and data growth;
- latency and regional requirements;
- backup/restore and durability;
- operational complexity and cost;
- portability and migration/exit path.

## References

Load `references/database-selection.md` for non-trivial datastore choices.
Load `references/schema-integrity.md` for important schema design.

Follow `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when the chosen storage and schema fit real workload requirements, important invariants are enforced, and operational/data-safety consequences are explicit.
