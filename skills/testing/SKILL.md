---
name: testing
description: Design risk-based tests that target important behavior, regressions, boundaries, integrations, and failure modes without optimizing for artificial coverage metrics.
---

# Testing
Use this skill when creating or revising automated tests, test strategy, regression coverage, integration tests, or risk-sensitive verification.

## Principles
- Test according to risk and behavior, not coverage percentage alone.
- Prefer deterministic, focused tests with clear failure meaning.
- Use the lowest test level that provides sufficient confidence, then add integration/end-to-end coverage where boundaries create meaningful risk.
- Do not test framework internals or duplicate low-value assertions.
- Never weaken tests merely to make a change pass.

## Workflow
1. Identify critical behaviors, invariants, regressions, and failure modes.
2. Choose appropriate unit, integration, contract, end-to-end, concurrency, or manual validation.
3. Cover happy path plus meaningful boundaries and failures.
4. Keep fixtures and mocks representative; avoid mocks that erase the behavior under test.
5. Run targeted tests first, then broader relevant suites.
6. Investigate flaky or failing tests instead of automatically retrying them away.
7. Report test areas that could not be executed.

## References
Load `references/risk-based-testing.md` for substantial features.
Follow `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/engineering-principles.md`.

## Completion
Complete when tests provide evidence proportional to the risk of the changed behavior.
