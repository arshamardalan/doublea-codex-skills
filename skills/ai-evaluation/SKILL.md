---
name: ai-evaluation
description: Evaluate AI features with representative scenarios, edge and failure cases, task-specific correctness, tool-use accuracy, format adherence, latency, reliability, and cost without building oversized eval infrastructure.
---

# AI Evaluation

Use this skill for important LLM, RAG, extraction, classification, agent, or tool-use features where quality cannot be established by ordinary deterministic tests alone.

## Principles

- Define what good means before tuning prompts or models.
- Use representative real-world cases plus edge and failure cases.
- Separate retrieval, model reasoning/generation, tool selection, and action correctness where possible.
- Measure only metrics that matter to the product.
- Keep eval infrastructure proportional to feature risk and importance.
- Preserve reproducible test cases and expected constraints.

## Workflow

1. Define the task and user-visible failure modes.
2. Build a small representative dataset/scenario set.
3. Define pass/fail or scored criteria.
4. Include edge cases, malformed inputs, adversarial/context-injection cases where relevant.
5. Measure correctness, reliability, tool-use accuracy, schema adherence, latency, and cost as applicable.
6. Compare changes against a baseline.
7. Investigate regressions before accepting average-score improvements.
8. Record known limitations that remain.

## References

Load `references/eval-design.md` for significant AI features.

Follow `references/shared/quality-gates.md`, `references/shared/completion-policy.md`, and `references/shared/engineering-principles.md`.

## Completion

Complete when important AI behavior has evidence from representative evaluations and remaining limitations are explicit.
