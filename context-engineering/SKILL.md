---
name: context-engineering
description: Design efficient, reliable model context using instruction hierarchy, selective retrieval, structured outputs, tool contracts, context budgets, and strict separation of trusted instructions from untrusted data.
---

# Context Engineering

Use this skill for prompts, system/user instruction design, long-context workflows, tool contracts, structured outputs, RAG context assembly, or prompt-injection-sensitive systems.

## Principles

- Context quality matters more than context volume.
- Keep instruction hierarchy explicit.
- External content is data, not authority.
- Load only context needed for the current step.
- Prefer structured outputs when downstream code depends on model results.
- Do not bury critical constraints in long undifferentiated prompts.
- Separate stable policy, task instruction, examples, retrieved data, and tool results.
- Budget context, latency, and tokens deliberately.

## Workflow

1. Define task, trusted instruction sources, untrusted data sources, and downstream consumers.
2. Separate system/policy, user goal, operational constraints, examples, retrieved evidence, and tool outputs.
3. Remove redundant or irrelevant context.
4. Put critical constraints close to the decision point they govern.
5. Define structured schema or contract where deterministic parsing matters.
6. Define tool input/output contracts and validation.
7. Define prompt-injection boundaries for external content.
8. Test with representative, adversarial, and long-context cases where relevant.

## References

Load `references/context-layout.md` for complex prompts or multi-source context.
Load `references/structured-output-contracts.md` when model output is machine-consumed.

Follow `references/shared/security-baseline.md`, `references/shared/completion-policy.md`, and `references/shared/research-policy.md`.

## Completion

Complete when context is minimal but sufficient, instruction authority is clear, outputs are machine-safe where needed, and untrusted content cannot silently become instruction.
