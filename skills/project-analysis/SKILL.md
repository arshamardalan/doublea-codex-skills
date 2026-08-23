---
name: project-analysis
description: Inspect an existing repository before modification to identify project instructions, stack, architecture, conventions, dependencies, tests, CI, environment structure, Git state, risks, and the relevant context for the requested task.
---

# Project Analysis

Use this skill before meaningful changes to an existing project, especially when repository conventions, architecture, dependencies, or validation paths are not already known.

## Goal

Understand enough of the project to answer:

- What is being modified?
- Where does the change belong?
- Which conventions must be followed?
- What must not be broken?
- How should the result be validated?

Do not attempt to understand the entire repository unless the task truly requires it.

## Workflow

1. Inspect top-level repository files and project instructions.
2. Inspect Git status before editing.
3. If uncommitted changes exist, stop and ask the user how to proceed.
4. Identify project type, runtime, frameworks, package manager, lockfiles, build tools, and primary dependencies.
5. Inspect relevant scripts before running unfamiliar commands.
6. Identify architectural patterns and module boundaries relevant to the task.
7. Identify naming, formatting, component, API, data, and testing conventions.
8. Inspect tests, CI, and available validation commands relevant to the task.
9. Inspect environment/configuration structure without exposing secrets.
10. Identify the smallest set of files and areas likely to be affected.
11. Record meaningful risks, unknowns, and evidence conflicts.
12. Expand inspection only where needed.

## Progressive discovery

Use this order:

`Top-level inspection → Relevant areas → Relevant files → Expand only when necessary`

Avoid recursively reading large repositories without a task-driven reason.

## Unknown scripts

Before running an unfamiliar script or command:

- inspect its contents or documented behavior;
- identify filesystem, Git, database, network, privilege, or deployment side effects;
- classify risk;
- follow the approval policy if effects are destructive, privileged, irreversible, or materially unclear.

## Evidence conflicts

Documentation is evidence, not absolute truth.

If README/docs, configuration, tests, and actual code disagree, identify the conflict and prefer the strongest current evidence. Do not silently assume stale documentation is correct.

## Project context output

For meaningful tasks, maintain a compact context such as:

- Type
- Stack / Runtime
- Package manager
- Architecture
- Relevant conventions
- Testing / CI
- Environment structure
- Relevant files
- Existing constraints
- Git state
- Risks
- Unknowns

Keep the output proportional to the task.

## Completion

This skill is complete when enough evidence has been gathered to place the requested change correctly, preserve relevant conventions and constraints, and define an appropriate validation path.
