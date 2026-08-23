---
name: debugging
description: Diagnose and fix defects by reproducing failures, gathering evidence, identifying root cause, implementing scoped fixes, adding regression coverage, and verifying the actual behavior rather than hiding symptoms.
---

# Debugging
Use this skill for bugs, regressions, crashes, incorrect behavior, flaky behavior, or unexplained failures.

## Workflow
1. Reproduce the failure or establish the strongest available evidence.
2. Record expected versus actual behavior and the smallest known reproduction.
3. Inspect logs, traces, state, recent changes, and relevant code paths.
4. Form hypotheses and test them with evidence.
5. Identify root cause before changing unrelated code.
6. Implement the smallest maintainable root-cause fix.
7. Add or update regression coverage when practical.
8. Re-run the reproduction and relevant test/build checks.
9. Report anything not reproduced or verified.

## Rules
- Do not silence errors, disable tests, skip checks, or make random configuration changes to manufacture success.
- Distinguish correlation from root cause.
- Preserve user changes and approved scope.
- Escalate if the real fix requires a major architecture, dependency, security, or data change.

## References
Load `references/root-cause-workflow.md` for difficult or intermittent failures.
Follow `references/shared/engineering-principles.md`, `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/approval-gates.md`.

## Completion
Complete when the root cause is addressed and the original failure is verified as fixed to the available evidence.
