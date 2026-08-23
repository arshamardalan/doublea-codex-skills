---
name: dependency-management
description: Evaluate, add, update, replace, or remove project dependencies using project-native package management, security and license awareness, explicit trade-offs, reproducible lockfiles, and approval gates for new or major dependencies.
---

# Dependency Management

Use this skill when a task involves adding, updating, replacing, removing, auditing, or resolving conflicts among libraries, packages, SDKs, runtimes, or related tooling.

## Core principle

A dependency must justify its maintenance, security, compatibility, size, operational, and licensing cost.

## Workflow

1. Detect the project's package manager and lockfile strategy.
2. Inspect existing dependencies before proposing a new one.
3. Verify current official documentation and version compatibility when version-sensitive.
4. Compare external dependency versus limited in-house implementation where relevant.
5. Evaluate maturity, maintenance status, security, license, bundle/runtime cost, transitive dependencies, and migration risk.
6. Request approval before adding a new dependency or performing a major upgrade/migration.
7. Use the existing package manager to make changes reproducibly.
8. Update the appropriate lockfile.
9. Run relevant build, type, lint, and tests.
10. Review the dependency diff and report meaningful warnings.

## New dependency decision

Compare:

- complexity avoided;
- code that would otherwise need maintenance;
- security history and update cadence;
- project/community maturity;
- transitive dependency footprint;
- bundle/runtime impact;
- license and distribution constraints;
- vendor/API lock-in;
- compatibility with the current stack;
- cost, if the dependency connects to a paid service.

Do not add a library for a trivial helper that is safer and clearer to implement locally.

## Existing dependencies

Report meaningful issues such as:

- known security vulnerabilities;
- deprecated packages;
- unsupported versions;
- incompatible peer/runtime requirements;
- abandoned packages;
- major version drift that affects the task.

Fix low-risk task-relevant issues when appropriate. Request approval for major upgrades, migrations, broad dependency churn, or behavior-changing replacements.

## Package-manager awareness

Preserve the repository's existing package manager and lockfile strategy.

Do not introduce a second package manager or replace lockfiles without a specific approved reason.

Generated lockfiles should be updated through the official package-manager workflow rather than manually edited.

## Research and evidence

Follow `references/shared/research-policy.md`.

For APIs, SDKs, breaking changes, compatibility, or security-sensitive packages, prefer current official documentation, release notes, and source repositories over memory or community summaries.

## Security and licensing

Follow `references/shared/security-baseline.md`.

Do not use packages or assets with materially unclear or incompatible licensing without surfacing the issue and proposing a safer alternative.

## Completion

Dependency work is complete when the dependency decision is justified, the package manager and lockfile remain coherent, relevant compatibility/security/license concerns are addressed, and the project passes the appropriate validation checks.
