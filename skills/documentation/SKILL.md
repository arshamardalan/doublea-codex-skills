---
name: documentation
description: Create or update only documentation that materially improves setup, usage, maintenance, architecture understanding, or operational safety, while keeping docs accurate, concise, project-native, and synchronized with code.
---

# Documentation

Use this skill when a task creates a durable need for setup, usage, architecture, API, environment, operational, migration, or maintenance documentation.

Do not generate documentation merely to increase documentation volume.

## Core principle

Document what future users or maintainers would otherwise need to rediscover.

## Workflow

1. Inspect existing documentation structure and style.
2. Identify the durable knowledge created or changed by the task.
3. Update the closest existing source of truth when possible.
4. Create a new document only when the information has a distinct long-lived purpose.
5. Keep examples and commands consistent with the actual repository.
6. Avoid including secrets, private credentials, or environment-specific sensitive values.
7. Validate referenced commands, paths, APIs, and configuration where practical.
8. Remove or correct documentation made stale by the current task.

## What deserves documentation

Document when relevant:

- non-obvious setup or development workflow;
- public or team-facing API usage;
- environment-variable requirements without secret values;
- architecture decisions with durable consequences;
- migration or operational steps;
- important constraints and failure modes;
- reusable scripts/tools with non-obvious behavior.

Usually do not create separate docs for:

- self-explanatory implementation details;
- temporary debugging notes;
- minor internal refactors;
- obvious code behavior already clear from interfaces and comments.

## README policy

Keep the README useful as an entry point, not a dumping ground.

Prefer linking to focused docs when detailed operational or architectural material would make the README unwieldy.

## ADRs

Architecture decisions should use the architecture skill's lightweight ADR policy when the decision is important and durable.

Do not use ADRs as a generic task log.

## Environment documentation

Document required variable names, expected purpose, and safe examples through project-native patterns such as `.env.example` when appropriate.

Never place real secrets in documentation.

## Completion

Documentation work is complete when the durable knowledge affected by the task is accurate, discoverable, proportionate, consistent with the repository, and does not expose sensitive information.
