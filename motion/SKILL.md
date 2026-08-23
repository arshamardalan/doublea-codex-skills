---
name: motion
description: Design hierarchy-based, purpose-driven motion and optional 3D/WebGL effects that improve feedback, navigation, storytelling, or spatial understanding without harming accessibility or performance.
---

# Motion

Use when transitions, micro-interactions, scroll behavior, hero storytelling, or 3D can materially improve the experience.

## Motion hierarchy

- Micro-interactions: subtle and fast.
- Navigation/state transitions: smooth and orienting.
- Cinematic motion: reserve for focal storytelling moments such as a hero when appropriate.

## Principles

- Motion must communicate feedback, continuity, hierarchy, or story—not merely prove animation exists.
- Respect `prefers-reduced-motion` and provide a coherent reduced-motion experience.
- Avoid animation that delays primary tasks or creates motion sickness risk.
- 3D/WebGL/shaders are purpose-driven and must justify performance/complexity cost.
- New motion/3D dependencies require approval under the dependency policy.
- Test on lower-power/mobile conditions when the effect is performance-sensitive.

## Workflow

1. Identify the communication purpose of motion.
2. Define motion hierarchy and reduced-motion behavior.
3. Use existing platform/CSS capabilities before adding dependencies when adequate.
4. Implement with compositing/performance awareness.
5. Inspect actual rendered motion and interaction interruption behavior.
6. Remove or simplify effects whose cost exceeds their UX/brand value.

Load `references/motion-checklist.md` for motion-heavy screens.

Follow `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/engineering-principles.md`.

## Completion

Complete when motion has a clear purpose, behaves coherently, respects accessibility, and has been visually/performance checked where relevant.
