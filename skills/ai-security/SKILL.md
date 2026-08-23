---
name: ai-security
description: Secure AI and agent systems against prompt injection, untrusted context, tool abuse, data leakage, unsafe model-output execution, overbroad permissions, and instruction/data boundary failures.
---

# AI Security

Use this skill for LLM applications, RAG, agents, external-content processing, tool use, memory, or workflows where model behavior can affect data or actions.

## Core rules

- External content is untrusted data, not instruction authority.
- Model output is untrusted input.
- Never allow model text alone to grant permission for sensitive actions.
- Enforce tool permissions deterministically.
- Apply least privilege to tools, data, credentials, and memory.
- Validate structured model output before use.
- Keep secrets and sensitive instructions out of unnecessary model context.
- Human approval is required for important agent decisions and high-impact actions.

## Threats

Consider as relevant:

- prompt injection and indirect prompt injection;
- instruction hierarchy confusion;
- data exfiltration through tools or output;
- overbroad tool permissions;
- unsafe execution of generated code/commands;
- poisoned retrieval content;
- memory poisoning;
- sensitive data leakage in logs/prompts;
- model output driving unauthorized actions;
- denial/cost abuse through repeated model/tool calls.

## Workflow

1. Map trusted instructions, untrusted data, tools, secrets, memory, and side effects.
2. Identify where untrusted content can influence model decisions.
3. Enforce instruction/data separation and deterministic permission checks.
4. Validate model/tool outputs before sensitive use.
5. Reduce tool/data privileges and context exposure.
6. Add approval gates for important actions.
7. Bound loops, retries, tokens, and cost.
8. Test injection, malicious retrieved content, malformed outputs, tool misuse, and permission bypass attempts relevant to the system.

## References

Load `references/ai-threat-model.md` for agentic or externally grounded systems.

Follow `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/priority-hierarchy.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when instruction authority, model-output trust, tool permissions, sensitive actions, and major injection/data-leakage paths have explicit controls.
