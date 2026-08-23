---
name: release-readiness
description: Assess production readiness using build/test status, configuration, migrations, compatibility, observability, known issues, deployment risk, and rollback or recovery paths without claiming readiness from incomplete evidence.
---

# Release Readiness
Use this skill before production releases, deployments, major rollouts, or changes with meaningful operational risk.

## Workflow
1. Identify release scope, environment, dependencies, and affected users/systems.
2. Review build, lint/type checks, tests, security checks, and required platform validations.
3. Review configuration, secrets, feature flags, environment differences, and external dependencies.
4. Review database/data migrations and compatibility.
5. Review observability, alerts, known issues, and support/recovery needs.
6. Define rollback, disable, or forward-fix path appropriate to risk.
7. Verify deployment prerequisites; deployment itself remains approval-gated where applicable.
8. Produce readiness status: READY, READY WITH KNOWN RISKS, or NOT READY.

## Rules
- A successful build alone does not establish release readiness.
- Do not hide unavailable validation.
- Do not execute production deployment without required approval.

## References
Load `references/release-checklist.md` for production-sensitive releases.
Follow `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, `references/shared/security-baseline.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when readiness status is evidence-based and rollback/recovery plus known risks are explicit.
