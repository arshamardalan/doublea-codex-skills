---
name: final-audit
description: Perform a final cross-domain audit of completed work, aggregating relevant validation for correctness, security, tests, performance, accessibility, UX, browser behavior, data safety, AI behavior, and release readiness without fabricating verification.
---

# Final Audit
Use this skill at the end of substantial multi-domain work or before declaring an important task/release complete.

## Purpose
Final Audit coordinates evidence; it does not replace specialized validators.

## Workflow
1. Re-read the approved goal, scope, constraints, and material decisions.
2. Review changed areas and identify which validation domains actually apply.
3. Collect results from relevant build, tests, security, performance, accessibility, browser/device, data, AI-eval, and release checks.
4. Check for scope drift, unresolved warnings, TODOs introduced by the change, and unsupported claims.
5. Distinguish implemented from verified.
6. Classify remaining issues by impact.
7. Produce concise final status with completed work, evidence, known limitations, unverified areas, and follow-ups.

## Status
Use evidence-based status such as:
- VERIFIED COMPLETE
- COMPLETE WITH KNOWN LIMITATIONS
- PARTIALLY VERIFIED
- BLOCKED

Never upgrade status merely because implementation appears plausible.

## References
Load `references/audit-matrix.md` for broad changes.
Follow `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, `references/shared/priority-hierarchy.md`, and `references/shared/security-baseline.md`.

## Completion
Complete when relevant evidence is reconciled and the final status accurately reflects what was and was not verified.
