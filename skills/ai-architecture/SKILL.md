---
name: ai-architecture
description: Design AI-enabled systems that use deterministic software for deterministic work and introduce models, agents, memory, retrieval, and orchestration only when they add measurable product value.
---

# AI Architecture

Use this skill for AI features, LLM-enabled products, agentic systems, AI-assisted workflows, or major AI architecture decisions.

## Principles

- Use deterministic software for deterministic problems.
- Add AI where language understanding, generation, semantic matching, or probabilistic reasoning provides real value.
- Keep sensitive validation, authorization, data integrity, and irreversible actions outside sole model control.
- Prefer the simplest AI architecture that satisfies the product requirement.
- Do not add agents, RAG, memory, MCP, vector stores, or multi-model routing by default.
- Make model/provider choice context-aware across quality, cost, latency, reliability, context size, tool use, and structured output capability.
- Treat vendor lock-in and recurring AI cost as explicit trade-offs.

## Workflow

1. Identify the user outcome and which parts truly require probabilistic capability.
2. Separate deterministic logic from model-dependent logic.
3. Identify model inputs, outputs, trust boundaries, side effects, and failure modes.
4. Decide whether a single model call, structured workflow, tool-using agent, retrieval, or memory is justified.
5. Choose the smallest viable model/provider strategy.
6. Define validation and fallback around model outputs.
7. Add cost/latency/reliability constraints appropriate to the feature.
8. Request approval before new paid services, major provider lock-in, sensitive actions, or high-impact external dependencies.
9. Define evaluation criteria before calling the feature complete.

## References

Load `references/ai-architecture-decision-guide.md` for non-trivial AI architecture choices.

Follow `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/research-policy.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when the role of AI is justified, deterministic and probabilistic boundaries are clear, critical decisions are protected, and evaluation criteria exist.
