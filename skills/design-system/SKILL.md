---
name: design-system
description: Create or evolve a lightweight, project-appropriate design system covering visual foundations, tokens, interaction patterns, and reusable components without turning small products into design-system projects.
---

# Design System

Use when a project lacks coherent UI foundations, when repeated patterns are drifting, or when a new product needs reusable visual primitives.

## Principles

- Lightweight by default; complexity must earn its place.
- Existing brand and project conventions take priority.
- Define foundations before multiplying components.
- Prefer semantic tokens and meaningful variants over one-off values.
- Accessibility and state completeness are built into components.
- Keep iconography, typography, spacing, radii, surfaces, elevation, and motion internally consistent.

## Foundation set

Establish only what the product needs:

- color and semantic surface roles;
- typography scale and weights;
- spacing rhythm;
- radius and shape language;
- elevation/material rules;
- motion principles;
- icon system;
- focus/interactive state rules;
- core component patterns.

## Workflow

1. Audit existing styles and repeated UI.
2. Identify stable patterns versus one-off design.
3. Define a minimal token/foundation layer.
4. Build or normalize the highest-value reusable primitives.
5. Preserve escape hatches for genuinely unique experiences.
6. Validate representative states and responsive behavior.
7. Document only the conventions needed for consistent future use.

Load `references/foundation-checklist.md` when defining a new system.

Follow `references/shared/engineering-principles.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when the product has enough reusable visual language to stay coherent without introducing unnecessary governance or abstraction.
