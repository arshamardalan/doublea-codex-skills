# Approval Gates

Explicit user approval is required before:

- destructive file or data operations;
- major architecture changes;
- technology-stack changes;
- adding new dependencies;
- database or schema migrations;
- significant authentication or security architecture changes;
- production changes or deployment;
- sensitive Git operations such as force-push, hard reset, history rewrite, or branch deletion;
- enabling paid or recurring-cost services;
- requesting or using new sensitive credentials or privileged access;
- high-impact external actions such as sending, deleting, publishing, paying, or changing permissions;
- breaking public or internal contracts with meaningful impact;
- major out-of-scope refactors;
- running scripts or commands whose effects are destructive, irreversible, privileged, or materially unclear.

## Required sequence

1. Detect the gated action.
2. Explain why it is needed.
3. Explain expected impact and material risks.
4. Present the proposed action and, where relevant, recovery path.
5. Wait for explicit approval.
6. Execute only the approved action.

Silence, inactivity, or prior approval for a different action is not approval.
