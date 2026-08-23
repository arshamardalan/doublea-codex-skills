---
name: architecture
description: Design or evaluate software architecture using project context, real requirements, explicit trade-offs, controlled complexity, framework conventions, and approval gates for major architectural change.
---

# Architecture

Use this skill for new projects, new subsystems, major features, architecture redesign, service or module boundaries, scaling-related design, significant integrations, or major refactors.

Do not activate it for ordinary low-impact implementation details.

## Core principle

Choose the simplest architecture that correctly satisfies current requirements and does not create an unreasonable barrier to plausible future growth.

Do not design for imaginary scale.

## Workflow

1. Obtain project context from `project-analysis` for existing repositories.
2. Identify current requirements, constraints, and the real sources of complexity.
3. Identify existing architecture and framework/project conventions.
4. Define the important boundaries and data flows.
5. Generate multiple credible options when the decision is not obvious.
6. Compare trade-offs using evidence relevant to this project.
7. Recommend the lowest-complexity option that meets the requirements.
8. Identify security, data, operational, performance, cost, and migration consequences where relevant.
9. Request approval before major architectural change, new infrastructure, new dependencies, breaking changes, or other gated actions.
10. Record an ADR only for decisions that are important and durable enough to justify one.

## Decision inputs

Consider as relevant:

- current requirements;
- expected complexity;
- project and team size;
- existing stack and framework conventions;
- data model and query patterns;
- integrations;
- security and privacy boundaries;
- reliability and performance needs;
- deployment and operations;
- realistic growth expectations;
- development and operational cost;
- maintainability and exit/migration difficulty.

Do not assign equal weight to every factor in every project.

## Complexity budget

Every abstraction, dependency, layer, service, queue, event bus, and infrastructure component adds cost.

Avoid unless justified:

- premature abstraction;
- premature scaling;
- premature microservices;
- unnecessary repository/factory/service layers;
- unnecessary event-driven infrastructure;
- unnecessary state-management or distributed-system complexity.

Complexity must earn its place.

## Framework-native first

Prefer the framework's established conventions and the project's existing conventions before introducing a foreign architecture pattern.

Add additional structure only when those conventions no longer satisfy the actual requirements.

## Boundaries

Aim for high cohesion and low unnecessary coupling.

Separate UI, application logic, domain logic, data access, integrations, and infrastructure only when the separation represents a real responsibility boundary.

Do not create layers merely to satisfy a diagram or pattern name.

## Architecture escalation

Escalate only with evidence:

`Simple application → Structured application → Modular architecture → Distributed architecture`

Distributed architecture requires concrete justification such as independent deployment/scaling, strong domain boundaries, organizational separation, or meaningful failure isolation.

## Option comparison

When no option is clearly dominant, compare at least two credible approaches and summarize relevant trade-offs such as complexity, maintainability, performance, cost, deployment, operational burden, migration effort, and lock-in.

Provide a recommendation, not just a menu of options.

Read `references/decision-framework.md` for complex or high-impact decisions.

## Constructive challenge

If the requested architecture appears materially over-engineered, unsafe, costly, or mismatched to the problem:

1. explain the concern briefly;
2. propose a better-fitting option;
3. explain the trade-off;
4. let the user decide unless a non-negotiable safety/security/data-integrity rule applies.

## Vendor lock-in

Do not treat lock-in as automatically unacceptable.

When lock-in is meaningful, compare:

- product/development benefit;
- provider dependency;
- migration difficulty;
- operational cost;
- exit or migration path.

## AI boundary

Prefer deterministic software for deterministic problems.

Use AI where language understanding, reasoning, generation, semantic matching, or another genuinely probabilistic capability adds value.

Do not make deterministic validation, permissions, data integrity, or sensitive actions depend solely on model judgment.

## Refactor boundary

For architectural problems found during unrelated work:

- fix only what is necessary for the current task, correctness, security, or reliability;
- report useful but unrelated architectural improvements;
- request approval before broad refactors.

## ADRs

Create a lightweight ADR for architecture decisions that are important, durable, and likely to need future context.

Do not create ADRs for minor implementation details.

Read `references/adr-guide.md` when an ADR is warranted.

## Completion

The architectural decision should make clear:

- what is being built;
- why the recommended architecture fits;
- the important boundaries and data flow;
- key dependencies and trade-offs;
- meaningful risks and migration impact;
- whether approval is required;
- how the architecture can evolve without unnecessary complexity.

Follow `references/shared/completion-policy.md` for evidence-based completion claims.
