---
name: agent-design
description: Design bounded, human-governed AI agents with explicit goals, tool permissions, step/retry/cost budgets, deterministic guardrails, and approval gates for important decisions and external actions.
---

# Agent Design

Use this skill when an AI system can plan, call tools, take multiple steps, maintain task state, or perform external actions.

## Principles

- Agents require bounded autonomy.
- Important decisions and high-impact actions require human approval.
- Tool permissions must follow least privilege.
- Model output is untrusted until validated.
- Do not let an agent loop indefinitely.
- Separate planning, acting, validation, and reporting.
- Use deterministic checks around permissions, schemas, side effects, and invariants.
- Prefer one capable agent before adding multiple agents.

## Workflow

1. Define the agent goal, allowed scope, stopping conditions, and success criteria.
2. Define tools and least-privilege permissions.
3. Define step, retry, time, token, and cost budgets.
4. Define task state: goal, constraints, decisions, completed, remaining, validation.
5. Define which actions are read-only, reversible, high-impact, or irreversible.
6. Insert explicit human approval before important decisions or high-impact actions.
7. Validate tool inputs and outputs.
8. Define fallback/escalation when confidence is insufficient or budgets are exhausted.
9. Evaluate representative success and failure scenarios.

## Human approval

Important decisions and external actions such as sending messages, changing production data, payments, permission changes, deployments, destructive actions, or sensitive data operations must not occur solely on agent initiative.

## References

Load `references/agent-control-model.md` for multi-step or external-action agents.

Follow `references/shared/approval-gates.md`, `references/shared/security-baseline.md`, `references/shared/completion-policy.md`, and `references/shared/priority-hierarchy.md`.

## Completion

Complete when autonomy is bounded, tool scope is least-privilege, approval points are explicit, and failure/budget exhaustion behavior is defined.
