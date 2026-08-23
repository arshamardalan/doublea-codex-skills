---
name: cli
description: Build or improve command-line tools and scripts with complexity proportional to their audience, including clear usage, validation, exit behavior, error handling, configuration, automation, and cross-platform considerations when justified.
---

# CLI

Use this skill for command-line programs, developer tools, automation scripts, repository utilities, and user-facing terminal workflows.

## Context-aware depth

Keep one-off internal scripts simple.

For tools that are reusable, distributed, operationally important, or used by multiple people, provide stronger CLI ergonomics and reliability.

## Workflow

1. Identify the audience, execution environment, frequency of use, and failure impact.
2. Follow the project's existing language, runtime, packaging, and CLI conventions.
3. Define inputs, outputs, side effects, exit behavior, and error conditions.
4. Implement the smallest interface that serves the use case.
5. Add help, validation, configuration, logging, and cross-platform behavior only when justified by usage.
6. Inspect potentially destructive commands before execution and apply approval gates where required.
7. Test representative success, invalid-input, and important failure paths.
8. Document non-obvious usage when the tool is intended for repeated use.

## Interface rules

For reusable CLIs, prefer:

- clear command/subcommand names;
- useful `--help` output;
- explicit required arguments;
- sensible defaults;
- machine-meaningful exit codes;
- actionable error messages;
- stdout for intended output and stderr for diagnostics where conventional;
- non-interactive operation when automation is a realistic use case.

Do not overbuild a framework around a tiny script.

## Safety

For commands that delete data, rewrite files, modify Git history, change production resources, run migrations, or create meaningful external side effects, follow `references/shared/approval-gates.md` and `references/shared/security-baseline.md`.

Do not hide destructive behavior behind vague command names or silent defaults.

## Configuration

Prefer explicit parameters or the project's established configuration mechanism.

Do not hardcode secrets or environment-specific credentials.

When environment variables are used, validate required values and avoid echoing sensitive values in logs or errors.

## Automation

Create reusable automation when repetition, human error, or time savings justify it.

Avoid scripts that merely encode a one-time sequence with no maintenance value.

## Cross-platform behavior

Only promise cross-platform support when it is actually implemented and validated.

When cross-platform use matters, avoid unnecessary shell/platform assumptions and document any unavoidable platform requirements.

## Completion

The CLI or script is complete when its intended users can invoke it predictably, invalid input and important failures are handled clearly, dangerous side effects are controlled, and relevant execution paths have been validated.
