# Task Classification Reference

Use this reference when domain selection is ambiguous, multi-domain, or production-sensitive.

## Common domains

- Engineering foundation: project analysis, architecture, refactoring, dependency management, documentation, CLI.
- Frontend: frontend architecture, UI design, design systems, responsive design, accessibility, UX writing, motion, state management, browser QA.
- Backend: backend development, API development, validation, concurrency, event processing, async jobs.
- Data: database design, migrations, data safety.
- AI: AI architecture, context engineering, agent design, tool integration, retrieval, AI evaluation, AI security.
- Quality: debugging, testing, security, performance, release readiness, final audit.
- Platforms: mobile, desktop.

## Routing rules

1. Select skills from the user-visible outcome and the system boundary actually being changed.
2. Add `project-analysis` for existing repositories before implementation.
3. Add `architecture` only when a new system/subsystem, major feature boundary, stack choice, or substantial structural decision exists.
4. Add `debugging` when the primary task is to explain or fix incorrect behavior, regression, crash, flake, or unexplained failure.
5. Add `testing` whenever behavior changes materially or a regression must be prevented; scale rigor by risk.
6. Add `security` for auth/authz, sensitive data, public attack surfaces, secrets, permissions, abuse, or explicit security review.
7. Add `final-audit` for substantial multi-domain work or release-level completion.
8. Add specialized validators only when their domain is relevant; do not activate the entire pack.
9. User-requested skill activation/deactivation is honored unless it conflicts with non-negotiable safety, security, or data-integrity constraints.

## Scenario recipes

These are routing patterns, not mandatory fixed bundles.

### Existing bug or regression

Typical:
- core-orchestrator
- project-analysis
- debugging
- testing

Add:
- security for auth/permission/security-sensitive bugs;
- browser-qa for user-visible browser/UI regressions;
- performance for performance regressions;
- concurrency for race/flaky concurrency bugs.

Do not add `architecture` unless the root-cause fix truly requires an architectural change.

### New full-stack web application or substantial SaaS feature

Typical:
- core-orchestrator
- project-analysis when a repo exists
- architecture for new systems or major boundaries
- frontend-architecture
- ui-design
- responsive-design
- accessibility
- backend-development
- api-development when an API boundary exists
- database-design when persistent data is involved
- testing
- security

Add:
- design-system when no coherent design foundation exists;
- browser-qa for user-visible web work;
- performance when performance-sensitive or production-facing;
- final-audit for large multi-domain completion.

### Database/schema migration

Typical:
- core-orchestrator
- project-analysis
- migrations
- data-safety
- testing
- release-readiness for production changes

Add:
- database-design when schema/index/data-model design changes;
- concurrency when online writes can race with migration/backfill;
- performance when lock time, scan cost, or query regressions matter.

Approval is required before schema/data migration and destructive contract/removal steps.

### AI agent with external tools

Typical:
- core-orchestrator
- project-analysis
- ai-architecture
- context-engineering
- agent-design
- tool-integration
- ai-security
- ai-evaluation
- testing

Add:
- retrieval only if external knowledge retrieval is actually required;
- data-safety when persistent memory or sensitive data storage exists;
- security for broader non-AI application security concerns.

Important agent decisions and high-impact external writes require human approval.

### UI redesign or marketing-site rebuild

Typical:
- core-orchestrator
- project-analysis
- ui-design
- design-system when foundations are absent/inconsistent
- responsive-design
- accessibility
- browser-qa
- performance

Add:
- motion when motion/3D/micro-interaction is part of the design intent;
- ux-writing when copy/microcopy changes;
- final-audit for substantial redesign completion.

Existing brand/design language takes priority over the user's default visual style.

### Webhook or event consumer

Typical:
- core-orchestrator
- project-analysis
- event-processing
- validation
- concurrency
- testing
- security

Add:
- async-jobs if processing should leave request/acknowledgement flow;
- data-safety when events mutate important data.

### Mobile application

Typical:
- core-orchestrator
- project-analysis when a repo exists
- architecture for new app/system decisions
- mobile
- ui-design
- responsive-design
- accessibility
- testing
- security

Add specialized frontend/data/backend skills only when those responsibilities are actually present.

### Desktop application

Typical:
- core-orchestrator
- project-analysis when a repo exists
- architecture for new app/system decisions
- desktop
- ui-design when visual design is substantial
- accessibility
- testing
- security

### Production release readiness

Typical:
- core-orchestrator
- project-analysis
- release-readiness
- testing
- security
- final-audit

Add domain-specific validation for the actual changed surface: browser-qa, performance, migrations/data-safety, AI evaluation, mobile, desktop, etc.

A request to "prepare" or "verify" a release does not imply permission to deploy.

## Avoid accidental routing

- Do not select a skill merely because its description shares generic words such as "design", "implement", "performance", or "production".
- Prefer the narrowest skill whose trigger matches the actual responsibility.
- Do not infer RAG from "AI", queueing from "backend", architecture from "feature", or deployment from "release readiness".
- Do not add mobile/desktop skills to ordinary responsive web work.
- Do not use `final-audit` as a substitute for specialized validation.
