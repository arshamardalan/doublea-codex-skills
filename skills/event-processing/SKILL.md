---
name: event-processing
description: Implement reliable webhook and event-driven processing with authenticity checks, idempotency, retry/backoff, duplicate and ordering handling, failure strategy, and minimal necessary infrastructure.
---

# Event Processing
Use this skill for inbound webhooks, event consumers, pub/sub handlers, or event-driven integrations.

## Principles
- Treat external events as untrusted and potentially duplicated, delayed, retried, or out of order.
- Verify authenticity/signatures when supported and relevant.
- Make handlers idempotent where at-least-once delivery or retries are possible.
- Retry only transient failures with bounded backoff.
- Add dead-letter handling only when justified.

## Workflow
1. Verify producer documentation and delivery semantics.
2. Identify authenticity, event identity, ordering, retry, timeout, and acknowledgement behavior.
3. Define idempotency and duplicate handling.
4. Define validation and trust boundaries.
5. Implement bounded processing and failure behavior.
6. Add useful observability without leaking sensitive data.
7. Test valid, invalid-signature, duplicate, retry, malformed, and relevant out-of-order cases.

## References
Load `references/event-reliability.md` for production-sensitive flows.
Follow `references/shared/security-baseline.md`, `references/shared/research-policy.md`, `references/shared/quality-gates.md`, `references/shared/approval-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when authenticity, validation, duplicate/retry semantics, failure behavior, and relevant ordering guarantees are explicit and verified.
