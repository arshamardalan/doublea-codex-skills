---
name: mobile
description: Design and implement mobile applications using native or cross-platform technology selected from product requirements, platform capabilities, team constraints, performance, accessibility, offline behavior, and long-term maintenance rather than a fixed stack.
---

# Mobile

Use this skill for iOS, Android, or cross-platform mobile applications and substantial mobile-specific features.

## Principles
- Choose native versus cross-platform from product requirements, not ideology.
- Respect platform conventions while preserving product identity.
- Design for touch, small screens, interruptions, variable networks, permissions, and lifecycle changes.
- Treat accessibility, privacy, battery, startup time, and perceived performance as product requirements when relevant.
- Request only permissions the feature actually needs.
- Prefer platform-native capabilities before adding unnecessary abstraction or plugins.
- Test important behavior on representative device/platform conditions when tooling permits.

## Workflow
1. Identify target platforms, minimum versions, product requirements, existing stack, and team constraints.
2. Identify platform-specific capabilities: camera, files, notifications, background work, biometrics, media, deep links, payments, etc.
3. Compare native and credible cross-platform approaches if stack choice is genuinely open.
4. Define navigation, state, persistence, network/offline behavior, permissions, and lifecycle handling.
5. Implement using existing platform conventions and design system.
6. Validate responsive/adaptive layouts, accessibility, error/offline states, and lifecycle transitions.
7. Review privacy, sensitive storage, permissions, and platform security.
8. Validate on representative devices/simulators when available; report anything not device-verified.

## Stack choice
Consider:
- platform-specific feature depth;
- performance and startup requirements;
- UI fidelity;
- shared-code value;
- team expertise;
- ecosystem/plugin maturity;
- maintenance horizon;
- release cadence;
- app size and operational complexity.

A new framework, major dependency, or platform strategy change requires approval.

## References
Load `references/mobile-platform-decision.md` when selecting a mobile stack.
Load `references/mobile-quality-checklist.md` for substantial mobile features.

Follow `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when mobile behavior fits platform constraints, relevant lifecycle/permission/accessibility paths are handled, and device-level verification is reported accurately.
