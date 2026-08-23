---
name: accessibility
description: Apply accessibility by default with WCAG 2.2 AA as the normal target for relevant interfaces, covering semantics, keyboard use, focus, contrast, forms, assistive technology, touch targets, and reduced motion.
---

# Accessibility

Use for user-facing interfaces and especially forms, navigation, interactive widgets, content-heavy screens, and final frontend validation.

## Target

Aim for **WCAG 2.2 AA** where relevant to the product and platform. Accessibility is part of design and implementation, not a late cosmetic audit.

## Principles

- Prefer native semantic elements before ARIA.
- All meaningful functionality must be keyboard operable where keyboard interaction applies.
- Focus must be visible, logical, and managed intentionally for overlays/navigation changes.
- Inputs need programmatic labels and actionable errors.
- Do not encode meaning by color alone.
- Respect reduced motion preferences.
- Maintain appropriate text/UI contrast and touch target sizing.
- Dynamic state changes should be communicated appropriately to assistive technologies.

## Workflow

1. Inspect semantics and interaction model.
2. Verify keyboard navigation and focus behavior.
3. Check labels, names, roles, states, and errors.
4. Check contrast, zoom/reflow, touch targets, and motion preferences.
5. Use automated accessibility tooling when available, but do not treat it as complete coverage.
6. Manually test critical flows when possible.
7. Fix task-related issues and report unrelated systemic issues without silently expanding scope.

Load `references/wcag-aa-checklist.md` for a fuller audit.

Follow `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/security-baseline.md`.

## Completion

Complete when relevant WCAG 2.2 AA concerns have been addressed and the validation evidence is accurately reported.
