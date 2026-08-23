---
name: state-management
description: Choose and structure frontend state using an escalation-based model that starts with framework-native/local state and adds shared/server-state tooling only when complexity justifies it.
---

# State Management

Use when a frontend feature has non-trivial local, shared, server, URL, offline, or synchronized state.

## Escalation model

1. Derived values—compute rather than store when practical.
2. Local/component state.
3. Lift state to the nearest meaningful shared owner.
4. URL/navigation state for shareable/navigable state.
5. Server-state mechanisms appropriate to the framework.
6. Dedicated client-state library only when the problem genuinely requires it.

A new dependency requires approval.

## Principles

- Separate state by lifecycle and source of truth.
- Avoid mirroring server data into multiple client stores without need.
- Keep transitions predictable and invalid states difficult to represent.
- Treat optimistic updates, caching, synchronization, and persistence as explicit design choices.
- Do not introduce global state to avoid passing a small number of well-scoped props.

## Workflow

1. List state values and identify their source of truth.
2. Classify each as derived/local/shared/URL/server/persistent.
3. Choose the lowest-complexity ownership model that fits.
4. Define transitions, failure behavior, and synchronization where needed.
5. Implement and test important transitions/edge cases.

Load `references/state-decision-guide.md` for complex state choices.

Follow `references/shared/approval-gates.md`, `references/shared/engineering-principles.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when state ownership and transitions are explicit, minimal, testable, and free of unnecessary synchronization layers.
