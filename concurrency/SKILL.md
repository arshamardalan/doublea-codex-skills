---
name: concurrency
description: Review and implement concurrent workflows with explicit idempotency, race-condition analysis, transaction or locking strategy, duplicate handling, and ordering guarantees only where needed.
---

# Concurrency
Use this skill for parallel requests, workers, queues, shared mutable state, scheduled jobs, webhook consumers, or race-prone invariants.

## Principles
- Define the invariant before choosing a concurrency primitive.
- Prefer atomic storage operations, constraints, transactions, and idempotent designs where appropriate.
- Assume retries and duplicate delivery can occur in distributed workflows.
- Do not assume ordering guarantees without evidence.

## Workflow
1. Identify shared resources, actors, and required invariants.
2. Map read/write interleavings.
3. Determine duplicate, retry, ordering, and partial-failure behavior.
4. Choose the smallest mechanism that protects the invariant.
5. Define timeout/deadlock/retry behavior when relevant.
6. Add tests that expose the race or verify the invariant.
7. Validate under realistic concurrency where tooling permits.

## References
Load `references/concurrency-decision-guide.md` for non-trivial coordination.
Follow `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when relevant invariants remain correct under plausible concurrent execution.
