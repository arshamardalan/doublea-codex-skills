---
name: api-development
description: Design and implement clear, secure, evolvable APIs with explicit contracts, boundary validation, compatibility awareness, appropriate error semantics, and risk-based abuse protection.
---

# API Development
Use this skill for HTTP/RPC APIs, service contracts, endpoints, schemas, or meaningful API evolution.

## Principles
- Prefer simple explicit contracts over speculative infrastructure.
- Validate untrusted input at the trusted server boundary.
- Keep authentication, authorization, validation, and business rules distinct.
- Use consistent error semantics without exposing sensitive internals.
- Design for evolution; add formal versioning only when consumers or breaking changes justify it.
- Preserve compatibility where practical.
- Apply rate limits, quotas, or throttling according to exposure, cost, sensitivity, and abuse risk.

## Workflow
1. Inspect API conventions, consumers, schemas, auth, errors, tests, and docs.
2. Define request, response, error, permission, and compatibility contracts.
3. Identify trust boundaries and abuse/cost risks.
4. Choose the simplest clear API shape.
5. Implement boundary validation and authorization before sensitive effects.
6. Preserve compatibility or present migration/versioning impact before a breaking change.
7. Update contract documentation/tests where used.
8. Validate happy, malformed, unauthorized/forbidden, failure, and compatibility paths.

## References
Load `references/api-contract-checklist.md` for non-trivial APIs.
Follow `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/research-policy.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when the contract is clear, permission-safe, compatibility-aware, and appropriately verified.
