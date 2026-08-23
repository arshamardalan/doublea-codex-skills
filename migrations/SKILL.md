---
name: migrations
description: Plan and execute safe database/schema/data migrations with approval gates, recovery paths, compatibility, validation, and expand-migrate-contract sequencing when production risk requires it.
---

# Migrations

Use this skill for schema migrations, data backfills, destructive data changes, database engine moves, compatibility-sensitive storage changes, or production data transformation.

## Core rules

- Database/schema migrations are approval-gated.
- Establish a usable recovery path before risky production changes.
- Prefer reversible or safely forward-fixable changes.
- Separate schema change, data movement, validation, and cleanup when risk warrants it.
- Preserve compatibility during staged rollouts when multiple app versions may coexist.
- Never assume a backup is sufficient without considering restore usability.

## Workflow

1. Inspect current schema, data volume, consumers, deployment model, and migration tooling.
2. Define invariants, compatibility requirements, and failure modes.
3. Classify risk: additive, backfill, constraint-tightening, destructive, engine/provider migration.
4. Design recovery/rollback or forward-fix path.
5. For sensitive production changes, prefer:
   `Expand → Migrate → Validate → Contract`
6. Estimate lock time, write amplification, downtime, and data-copy cost where relevant.
7. Present plan, risks, and recovery path; request approval.
8. Execute only within approved scope.
9. Validate row counts/invariants/checksums or domain-specific correctness as appropriate.
10. Contract/remove old schema only after successful validation and compatibility checks.

## References

Load `references/expand-migrate-contract.md` for staged migrations.
Load `references/migration-validation.md` for important data moves.

Follow `references/shared/approval-gates.md`, `references/shared/security-baseline.md`, `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/git-policy.md`.

## Completion

Complete when migration outcome is validated, compatibility and recovery concerns are resolved, and destructive cleanup has not occurred before evidence supports it.
