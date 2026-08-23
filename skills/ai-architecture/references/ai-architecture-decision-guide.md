# AI Architecture Decision Guide

Escalate only when justified:

1. Deterministic logic only
2. Single model call
3. Structured multi-step workflow
4. Tool-using agent
5. Retrieval-augmented workflow
6. Memory-enabled agent
7. Multi-agent or complex orchestration

For each escalation ask:
- What product limitation does this solve?
- Could deterministic code solve it?
- What new failure mode appears?
- What is the cost/latency impact?
- What new permission or data boundary appears?
- How will quality be evaluated?
