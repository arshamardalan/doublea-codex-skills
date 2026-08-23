---
name: performance
description: Measure and improve performance using context-specific budgets and evidence for frontend, backend, database, and AI workloads while avoiding premature optimization and unjustified caching or infrastructure.
---

# Performance
Use this skill for slow applications, latency, throughput, resource use, Core Web Vitals, expensive queries, AI latency/cost, or performance-sensitive design.

## Principles
- Measure before optimizing when measurement is feasible.
- Optimize the bottleneck, not the most visible code.
- Preserve correctness, security, and maintainability.
- Add caching only with a clear invalidation and consistency model.
- Avoid infrastructure changes for speculative scale.

## Workflow
1. Define user/system performance objective and relevant budget.
2. Establish baseline evidence.
3. Identify the dominant bottleneck.
4. Choose the smallest intervention with meaningful expected impact.
5. Measure after the change and compare to baseline.
6. Check regressions in correctness, memory, cost, consistency, and complexity.
7. Escalate infrastructure or architecture changes through approval gates.

## Context metrics
Frontend may use LCP, INP, CLS, bundle/request/image cost.
Backend may use latency percentiles, throughput, CPU/memory, query count/time.
Data may use query plans, indexes, contention, I/O.
AI may use end-to-end latency, tokens, model/tool calls, retry rate, and monetary cost.

## References
Load `references/performance-diagnostics.md` for non-trivial optimization.
Follow `references/shared/engineering-principles.md`, `references/shared/quality-gates.md`, `references/shared/approval-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when improvement is supported by relevant evidence or remaining measurement limitations are stated.
