---
name: frontend-architecture
description: Design maintainable frontend structure, component boundaries, data flow, state ownership, routing, and framework-native patterns without premature abstraction.
---

# Frontend Architecture

Use this skill for substantial frontend features, new applications, major UI flows, or refactors where component boundaries, data flow, routing, rendering strategy, or state ownership materially affect maintainability.

## Principles

- Preserve existing project conventions when they are sound.
- Prefer framework-native patterns before introducing architecture layers.
- Define boundaries by responsibility, reuse, and change frequency—not line count.
- Avoid both god components and over-componentization.
- Keep server, client, domain, and external-service responsibilities explicit when the framework distinguishes them.
- Escalate state-management complexity only when local/framework state is no longer sufficient.
- Preserve stable public contracts and compatibility where practical.

## Workflow

1. Read project instructions and inspect the existing frontend architecture.
2. Identify the user flow, data sources, rendering constraints, and ownership boundaries.
3. Reuse existing components, utilities, and patterns when doing so does not create harmful coupling.
4. Define component/module boundaries and state ownership.
5. Choose rendering/data-fetching patterns supported by the current framework and version.
6. Implement within the approved scope.
7. Run relevant type, lint, test, browser, responsive, and accessibility checks.
8. Report architectural trade-offs only when they materially affect future work.

## Component boundaries

Create a component when it has a coherent responsibility, meaningful reuse, independent state/behavior, or a boundary that improves readability/testing. Do not fragment markup merely to reduce file size.

## Data and state

Prefer a clear flow from source to consumer. Separate server state, local interaction state, URL/navigation state, and durable application state when their lifecycle differs. Do not introduce a state library without evidence and approval when it adds a new dependency.

## Rendering strategy

Use server/client/static/streaming patterns according to framework capability, user experience, data freshness, security, and performance. Verify version-sensitive APIs with official documentation.

## References

Load `references/frontend-decision-checklist.md` when a frontend architecture choice is non-trivial.

Follow `references/shared/engineering-principles.md`, `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when ownership boundaries, data flow, rendering/state choices, and validation are appropriate to the current product without unnecessary architecture.
