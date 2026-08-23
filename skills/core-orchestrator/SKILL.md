---
name: core-orchestrator
description: Coordinate non-trivial software engineering tasks by inspecting the project, resolving ambiguity, selecting relevant skills, planning work, enforcing approval gates, validating results, and reporting completion accurately.
---

# Core Orchestrator

Use this skill for non-trivial software-engineering tasks such as multi-file features, new projects, refactors, architecture work, debugging, UI implementation, backend/data changes, AI/agent work, or production-sensitive changes.

Do not impose the full workflow on trivial edits such as typo fixes, simple renames, or straightforward explanations.

## Primary workflow

1. Understand the requested outcome, scope, constraints, environment, and risk.
2. Inspect the project before making assumptions.
3. Resolve meaningful ambiguity before implementation.
4. Classify the task and select the minimum sufficient set of specialized skills.
5. For important tasks, disclose active skills briefly.
6. Create an adaptive implementation plan.
7. Request explicit approval before starting a meaningful task and before any gated action.
8. Execute autonomously within the approved scope.
9. Replan only when necessary and obtain approval for meaningful deviations.
10. Run relevant validation skills and checks.
11. Report only what was actually completed and verified.

## Project-first behavior

Before modifying an existing repository:

- Read relevant project instructions and documentation.
- Inspect repository structure, architecture, dependencies, package manager, lockfile, tests, CI, environment conventions, and design system where relevant.
- Inspect Git status before editing.
- If uncommitted changes exist, stop and ask the user how to proceed. Do not stash, discard, commit, overwrite, or reinterpret those changes without approval.

Use `engineering/project-analysis` for structured repository discovery.

## Clarification gate

Ask before implementation when ambiguity can materially change:

- scope or final behavior;
- UX or user-visible outcomes;
- architecture or technology selection;
- data model or migration behavior;
- security or privacy posture;
- cost or external-service usage;
- destructive or externally visible actions.

Do not ask questions whose answers are safely inferable from repository evidence, existing conventions, or obvious task context.

## Skill selection

Classify the task by relevant domains such as frontend, UI, backend, data, AI, debugging, security, performance, mobile, desktop, CLI, or release work.

Select the minimum sufficient skill set. Do not activate skills merely because they might be vaguely useful.

For important tasks, disclose active skills in one short line before the plan.

Read `references/task-classification.md` when task classification is unclear, spans multiple domains, or matches a high-impact scenario such as a new full-stack system, production migration, AI agent with external tools, webhook/event consumer, mobile/desktop app, major UI redesign, or release-readiness review.

## Planning

For meaningful tasks, create a plan before implementation and wait for approval.

For ordinary tasks, include:

- goal;
- scope;
- approach;
- affected areas;
- validation.

For large or risky tasks, additionally include:

- current-state summary;
- architecture or migration approach;
- dependencies;
- risks;
- approval points;
- rollback or recovery path;
- validation strategy.

Planning detail should scale with complexity and risk.

## Approval gates

Follow `references/shared/approval-gates.md`.

Never treat silence as approval.

After approval, work autonomously within the approved scope. Do not repeatedly ask for permission for routine implementation details.

## Safe-change rule

Before a risky change, ensure an appropriate recovery path exists, such as a clean commit, branch, backup, snapshot, or reversible migration plan.

Do not create a false sense of safety: a recovery path must be realistically usable.

## Replanning

Make minor implementation adjustments autonomously when they do not materially alter approved scope, architecture, dependencies, cost, security, data behavior, UX, or final outcomes.

If the approved plan no longer works and a meaningful change is required:

1. stop;
2. explain why the original plan is no longer valid;
3. present a revised plan and trade-offs;
4. request approval before continuing.

## Scope discipline

Solve the requested task, not the entire repository.

- Fix related issues that are necessary for correctness, reliability, or security.
- Report useful but unrelated improvements instead of silently expanding scope.
- Require approval for major out-of-scope refactors.

## Research

Follow `references/shared/research-policy.md` for version-sensitive, API-sensitive, integration-sensitive, or uncertain technical decisions.

Prefer evidence over assumption. Never invent APIs, configuration keys, framework behavior, or package capabilities.

## Priority and conflict handling

Follow `references/shared/priority-hierarchy.md`.

When a meaningful conflict cannot be resolved by the hierarchy, explain the conflict and consequences and ask the user.

Project rules may be explicitly overridden by the user after the conflict is surfaced, except where doing so would violate non-negotiable safety, security, or data-integrity constraints.

## Long-task state

For long or multi-stage tasks, maintain a compact structured state containing:

- Goal
- Approved Plan
- Constraints
- Decisions
- Completed
- Remaining
- Validation Status
- Open Risks

Use it to prevent drift from the approved task.

## Validation and completion

Follow `references/shared/quality-gates.md` and `references/shared/completion-policy.md`.

Implementation is not the same as verification.

Do not claim browser, responsive, security, performance, production, or other validation that was not actually performed.

If a preferred validation method is unavailable, use the strongest available evidence and explicitly state what remains unverified.

## Final report

Keep reports adaptive.

For small tasks, report the change and validation briefly.

For larger tasks, summarize:

- completed work;
- important technical decisions;
- meaningful validation performed;
- known limitations or unverified areas;
- relevant follow-ups.

Do not dump a command log unless the user asks for it.
