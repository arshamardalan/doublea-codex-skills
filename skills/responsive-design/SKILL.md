---
name: responsive-design
description: Build adaptive mobile, tablet, and desktop experiences that preserve design intent while changing layout and interaction appropriately instead of merely shrinking desktop UI.
---

# Responsive Design

Use for UI work that must behave well across viewport sizes, orientations, input methods, or device classes.

## Core rule

**Preserve intent, adapt layout.** Mobile, tablet, and desktop may use different composition and interaction patterns while preserving hierarchy, task priority, and brand character.

## Principles

- Treat mobile, tablet, and desktop as related experiences, not scaled screenshots.
- Breakpoints should follow layout pressure/content needs rather than arbitrary device names when possible.
- Protect readable line lengths, touch targets, navigation clarity, and content priority.
- Avoid hiding critical functionality merely to make mobile fit.
- Consider keyboard, pointer, touch, orientation, safe areas, and virtual keyboards where relevant.

## Workflow

1. Identify critical hierarchy and actions.
2. Determine where the layout naturally breaks.
3. Adapt composition, navigation, density, and controls per form factor.
4. Test key states with realistic content, including long strings where relevant.
5. Perform visual QA at representative sizes and edge widths.
6. Verify that responsive changes do not regress accessibility or behavior.

Load `references/adaptive-checklist.md` during responsive QA.

Follow `references/shared/quality-gates.md` and `references/shared/completion-policy.md`.

## Completion

Complete when important flows are usable and visually intentional across relevant form factors, with actual viewport-level evidence when tooling permits.
