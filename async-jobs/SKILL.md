---
name: async-jobs
description: Choose and implement synchronous versus background job execution based on latency, reliability, retries, UX, scale, and operational cost without introducing queues or workers unnecessarily.
---

# Async Jobs
Use this skill when work may need a background job, queue, worker, scheduler, long-running process, or deferred execution.

## Decision rule
Keep work synchronous when it is fast, reliable within request limits, and simpler. Move it asynchronous only when execution time, retries, UX, isolation, throughput, or reliability provides concrete benefit.

## Workflow
1. Estimate execution time, failures, runtime limits, user expectations, and scale.
2. Determine whether synchronous execution is sufficient.
3. If async is justified, define payload, identity, status lifecycle, retries, timeout, cancellation, idempotency, and result/error reporting.
4. Reuse existing queue/worker infrastructure when sound.
5. Request approval before new infrastructure, service, dependency, or recurring cost.
6. Make retries bounded and side-effect safe.
7. Add progress/status only when product needs it.
8. Test enqueue, execution, retry, duplicate, timeout/failure, and recovery paths relevant to risk.

## References
Load `references/async-decision-guide.md` for non-trivial decisions.
Follow `references/shared/approval-gates.md`, `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when sync/async placement is justified and job lifecycle/failure semantics are explicit.
