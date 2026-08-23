---
name: backend-development
description: Implement maintainable backend application logic, service boundaries, authentication-aware flows, external integrations, resilience, and observability using the existing stack without unnecessary infrastructure.
---

# Backend Development
Use this skill for substantial server-side features, application services, authentication-aware flows, external integrations, or backend refactors.

## Principles
- Preserve sound project and framework conventions.
- Keep business rules explicit and separate from transport or persistence details when meaningful.
- Prefer simple synchronous flows before queues, distributed services, or event infrastructure.
- Treat external systems as failure-prone and define timeout/error behavior.
- Authentication does not imply authorization.
- Do not leak secrets or sensitive data through logs or errors.
- Preserve compatibility where practical; escalate meaningful breaking changes.

## Workflow
1. Inspect project instructions, backend structure, runtime, dependencies, data access, auth, and tests.
2. Identify requested behavior, trust boundaries, failure modes, and existing contracts.
3. Reuse coherent existing services and patterns.
4. Define business logic and integration boundaries.
5. Implement the smallest maintainable change within approved scope.
6. Add context-aware resilience; retry only safe transient failures and use fallback only when semantically valid.
7. Add or update relevant tests and observability.
8. Run relevant build, type, lint, test, integration, and security checks.
9. Report material trade-offs and unverified behavior.

## References
Load `references/backend-checklist.md` for substantial backend changes.
Follow `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when requested behavior, relevant failure paths, and boundaries are implemented and supported by appropriate validation.
