---
name: security
description: Review and improve application security across authentication, authorization, input boundaries, secrets, dependencies, data exposure, injection, permissions, abuse cases, and attack surface using risk-based evidence.
---

# Security
Use this skill for security-sensitive features, auth/permission changes, public attack surfaces, sensitive data, dependency risks, or explicit security reviews.

## Principles
- Security and data integrity are not ordinary trade-offs.
- Authentication and authorization are separate controls.
- Validate untrusted input at trust boundaries.
- Use least privilege and secure defaults.
- Keep secrets out of source, logs, client bundles, and unnecessary contexts.
- Reduce attack surface before adding compensating complexity.
- Treat dependency and configuration security as part of the system.

## Workflow
1. Map assets, actors, trust boundaries, sensitive data, entry points, and privileged actions.
2. Review authentication and authorization separately.
3. Review validation, injection paths, file/URL handling, serialization, and command/query construction as relevant.
4. Review secrets, permissions, logging, error exposure, and data leakage.
5. Review dependency/configuration risks using authoritative evidence where possible.
6. Consider abuse, rate/cost exhaustion, replay, and privilege escalation where relevant.
7. Fix high-confidence issues within scope; approval-gate major security architecture changes.
8. Validate fixes and report residual risk or unavailable checks.

## References
Load `references/security-review-checklist.md` for broad reviews.
Follow `references/shared/security-baseline.md`, `references/shared/priority-hierarchy.md`, `references/shared/approval-gates.md`, `references/shared/research-policy.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when relevant high-risk paths have been reviewed with evidence and unresolved material risks are explicit.
