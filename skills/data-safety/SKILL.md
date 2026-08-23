---
name: data-safety
description: Protect data integrity, privacy, backup and restore capability, retention, deletion, transaction safety, and sensitive-data handling across application and operational workflows.
---

# Data Safety

Use this skill when data loss, corruption, privacy, retention, deletion, backup/restore, or sensitive user/business data materially affects a task.

## Principles

- Data integrity is non-negotiable.
- Collect and retain only data with a clear purpose.
- Backup is not enough; recovery must be plausible and understood.
- Minimize sensitive data exposure in logs, analytics, exports, and third-party services.
- Prefer least privilege for data access.
- Treat destructive operations as approval-gated.
- Define deletion and retention semantics deliberately when relevant.

## Workflow

1. Identify important data, sensitivity, owners, lifecycle, and legal/product constraints supplied by the project.
2. Identify integrity invariants and destructive failure modes.
3. Review access boundaries, secrets, logging, exports, and third-party exposure.
4. Review backup, retention, recovery objectives, and restore path where production data matters.
5. Define transaction/atomicity needs for multi-step writes.
6. Define retention, archival, expiration, or deletion behavior based on purpose.
7. Require approval before destructive cleanup, restore, production mutation, or high-impact retention changes.
8. Validate controls and recovery assumptions with evidence available in the environment.

## Restore-aware safety

For important production data, ask:

- What is backed up?
- How often?
- How long is it retained?
- What is the recovery path?
- What data loss window is acceptable?
- Has restore behavior been tested or otherwise evidenced?

Do not claim recoverability solely from the existence of a backup setting.

## References

Load `references/data-lifecycle.md` for retention/deletion design.
Load `references/restore-readiness.md` for production recovery-sensitive work.

Follow `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when relevant integrity, privacy, retention, deletion, backup, and recovery risks are explicitly handled and unsupported safety claims are avoided.
