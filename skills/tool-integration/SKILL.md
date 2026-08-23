---
name: tool-integration
description: Integrate APIs, SDKs, MCP servers, and agent tools using authority, reliability, security boundaries, maintainability, and least-privilege access rather than agentic novelty.
---

# Tool Integration

Use this skill when connecting AI or application logic to APIs, SDKs, MCP servers, browsers, databases, email/calendar systems, or other executable tools.

## Principles

- Choose the integration form from the problem, not the trend.
- Prefer direct API/SDK when it is simpler and adequate.
- Prefer MCP when discovery, reuse across agents/clients, standardized tool exposure, or boundary isolation provides real value.
- Tools require explicit schemas, permissions, failure semantics, and validation.
- Use the most authoritative reliable source appropriate to the task.
- Read-only actions are lower risk; writes and irreversible actions require stronger controls.

## Workflow

1. Identify capability, source authority, consumers, permissions, and side effects.
2. Compare direct API/SDK, MCP, browser automation, or other integration options.
3. Verify official documentation and current capabilities.
4. Define tool schema, input constraints, output contract, errors, timeouts, and retries.
5. Apply least privilege and approval gates for sensitive access/actions.
6. Validate tool results before downstream sensitive logic.
7. Add observability sufficient to diagnose failures without exposing secrets.
8. Test malformed input, permission denial, transient failure, and important side-effect paths.

## Tool selection

Prefer by:
`Authority → Reliability → Freshness → Cost → Latency`

Change the weighting only when the product context requires it.

## References

Load `references/tool-selection.md` for non-trivial integration choices.

Follow `references/shared/research-policy.md`, `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, and `references/shared/completion-policy.md`.

## Completion

Complete when the integration choice is justified, tool contracts are explicit, permissions are least-privilege, and side effects are safely governed.
