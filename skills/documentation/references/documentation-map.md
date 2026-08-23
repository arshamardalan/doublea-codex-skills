# Documentation Placement Guide

Prefer the nearest durable source of truth:

- README: entry point, setup, common workflows.
- CONTRIBUTING: contributor workflow and conventions.
- docs/architecture or ADRs: durable architectural context.
- API/reference docs: externally consumed contracts.
- runbooks/operations docs: deployment, recovery, operational procedures.
- `.env.example`: variable names and safe placeholders only.
- code comments: local intent, constraints, non-obvious logic.

Avoid duplicating the same rule across multiple documents unless the copies are intentionally generated from one source of truth.
