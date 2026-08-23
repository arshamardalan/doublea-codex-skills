---
name: refactoring
description: Refactor existing code safely and incrementally while preserving behavior, controlling scope, protecting compatibility, validating regressions, and requiring approval for broad or high-impact structural change.
---

# Refactoring

Use this skill when restructuring existing code without intentionally changing externally observable behavior, or when a limited refactor is necessary to complete another task correctly.

## Core principle

Improve structure without disguising a behavior change as a refactor.

## Workflow

1. Define the refactor goal and non-goals.
2. Identify current behavior and relevant contracts.
3. Inspect tests and existing usage before changing structure.
4. Establish a recovery path for broad or risky refactors.
5. Choose the smallest structural change that resolves the demonstrated problem.
6. Refactor incrementally.
7. Validate behavior after meaningful steps.
8. Review the final diff for accidental scope expansion.
9. Report architectural improvements that remain outside scope.

## Scope rule

For issues discovered during unrelated work:

- refactor what is directly necessary for the task;
- fix reliability or security blockers that cannot safely remain;
- report broad cleanup or redesign opportunities;
- request approval before a major out-of-scope refactor.

Follow `references/shared/approval-gates.md`.

## Behavior preservation

Before refactoring, identify what must remain stable:

- public interfaces;
- API contracts;
- data shape and persistence semantics;
- UI behavior where relevant;
- side effects;
- error behavior relied upon by consumers;
- compatibility requirements.

If behavior must change, separate that decision from the refactor and treat it as an explicit feature/fix with appropriate approval and validation.

## Safe sequencing

Prefer transformations that are easy to review and reverse.

For large refactors, use phases such as:

`Characterize behavior → Add/adjust tests → Isolate responsibility → Move/rename → Simplify → Remove obsolete path → Validate`

Do not combine broad renaming, architecture changes, dependency upgrades, and functional changes into one opaque diff unless the task truly requires it.

## Compatibility

Search relevant call sites before changing contracts.

Preserve backward compatibility where practical. If a breaking change is the better design, explain impact and migration path and request approval before proceeding.

## Tests

Use risk-based testing. Characterization or regression tests are especially valuable when existing behavior is poorly specified.

Never weaken tests merely because the old implementation was easier to satisfy.

## Completion

The refactor is complete when the targeted structural problem is improved, expected behavior remains intact, relevant tests/checks pass, and the diff does not contain unexplained functional change or unrelated cleanup.
