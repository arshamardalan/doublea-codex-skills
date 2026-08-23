---
name: browser-qa
description: Verify important web flows in a real browser, including interaction, console behavior, visual states, responsive layouts, and regressions, with iterative fix-and-retest loops and evidence-based completion.
---

# Browser QA

Use after meaningful web UI changes, critical user flows, or fixes whose correctness depends on actual browser behavior.

## Core rule

Code inspection and a successful build are not substitutes for browser verification when browser behavior is part of the requirement.

## Workflow

1. Start the application using the repository's documented workflow.
2. Open the relevant route in an available browser automation/inspection environment.
3. Exercise the primary user flow with realistic input.
4. Check loading, empty, error, success, disabled, and permission states when relevant.
5. Inspect console errors/warnings related to the task.
6. Check representative mobile, tablet, and desktop widths for UI changes.
7. Check keyboard/focus behavior for important interactions.
8. Fix discovered issues.
9. Re-run the affected flow until validation is clean or a real blocker remains.

## Cross-browser policy

Target modern major browsers contextually. Use project analytics/requirements when available. Do not add legacy compatibility work without evidence.

## Evidence

Record what was actually tested: route/flow, viewport or browser class, relevant state, and result. Do not claim untested browser coverage.

Load `references/browser-qa-checklist.md` for significant flows.

Follow `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/security-baseline.md`.

## Completion

Complete when the relevant flow behaves correctly in the available browser environment, regressions found during QA are fixed/retested, and any unverified coverage is explicitly stated.
