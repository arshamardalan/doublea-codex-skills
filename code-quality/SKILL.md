---
name: code-quality
description: Improve and review code quality using project conventions, clarity, maintainability, scoped cleanup, evidence-based checks, and proportional standards without over-engineering.
---

# Code Quality

Use this skill when implementing or reviewing code where readability, maintainability, consistency, duplication, complexity, or local design quality materially affect the task.

Do not turn small tasks into repository-wide cleanup efforts.

## Core principles

- Prefer clear code over clever code.
- Prefer project conventions over personal style.
- Keep abstractions proportional to real reuse and complexity.
- Make code self-documenting where practical, while preserving the user's preference for generous comments when they add orientation or explain intent.
- Remove only dead code directly created by or made obsolete through the current task; report broader cleanup separately.
- Treat warnings according to impact, not count.

## Workflow

1. Read relevant project conventions and nearby implementation patterns.
2. Identify quality risks that are in scope for the requested change.
3. Implement the simplest maintainable solution that satisfies the requirement.
4. Review naming, responsibility boundaries, duplication, control flow, error handling, comments, and local complexity.
5. Run available formatting, linting, type checking, and relevant tests.
6. Classify remaining warnings by impact.
7. Report important out-of-scope quality issues without silently expanding scope.

## Maintainability rules

Prefer:

- explicit naming;
- cohesive functions/modules/components;
- predictable control flow;
- small, meaningful interfaces;
- local consistency;
- stable contracts;
- comments that explain intent, constraints, non-obvious decisions, or workflow.

Avoid:

- speculative abstractions;
- duplicated business rules;
- unexplained magic values;
- deeply nested control flow when a clearer structure is available;
- comments that merely restate syntax;
- broad cleanup unrelated to the task;
- disabling checks to make a build appear clean.

## Comment policy

The default for this pack is comment-heavy relative to minimalist codebases, but comments must remain useful.

Use comments for:

- important intent;
- non-obvious logic;
- domain assumptions;
- edge-case handling;
- safety/security constraints;
- why a workaround or unusual implementation exists.

Avoid noisy comments such as `// increment counter` when the code is already obvious.

## Warning triage

Fix warnings that are:

- caused by the current task;
- security or reliability relevant;
- accessibility relevant;
- performance relevant;
- likely to become errors or breakage;
- evidence of a deprecated or unsupported path that affects current work.

Report low-impact unrelated warnings instead of widening scope.

## Dead code

Clean up imports, variables, branches, assets, and helper code made unused by the current task.

Do not perform repository-wide dead-code deletion without approval when it is outside scope or could remove intentionally retained compatibility paths.

## Quality evidence

Do not claim code quality is verified solely because the code looks reasonable.

Use the strongest relevant checks available, such as formatting, linting, type checking, tests, static analysis, or targeted review.

Follow `references/shared/quality-gates.md` and `references/shared/completion-policy.md`.

## Completion

This skill is complete when the changed code is understandable, convention-aligned, proportionally structured, free of task-induced quality regressions, and validated with the relevant available checks.
