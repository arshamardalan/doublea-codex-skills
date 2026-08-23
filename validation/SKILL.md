---
name: validation
description: Design boundary-aware validation so client feedback is fast while trusted server, API, database, and tool boundaries independently enforce correctness and security.
---

# Validation
Use this skill when forms, APIs, file ingestion, configuration, database writes, or tool/model outputs materially affect correctness or security.

## Core rule
Client validation improves UX; it never replaces validation at the trusted boundary that accepts or acts on data.

## Workflow
1. Identify data origin, destination, trust level, and side effects.
2. Define canonical schema, constraints, normalization, and allowed coercions.
3. Place fast UX validation near the user when useful.
4. Revalidate at the trusted boundary before persistence or sensitive action.
5. Reject or safely normalize malformed, unexpected, oversized, or unauthorized data.
6. Return actionable errors without leaking sensitive internals.
7. Test valid, invalid, boundary, missing, malformed, and adversarial cases relevant to risk.

## Model/tool outputs
Treat LLM and external-tool outputs as untrusted input. Prefer structured schemas and validate before application logic or side effects.

## References
Load `references/trust-boundaries.md` when validation crosses systems.
Follow `references/shared/security-baseline.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when every relevant trusted boundary independently enforces required correctness and safety constraints.
