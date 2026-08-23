# Quality Gates

Quality checks are context-aware. Run the checks relevant to the task rather than applying every possible audit mechanically.

Potential gates include:

- build;
- lint;
- type checking;
- unit, integration, or end-to-end tests;
- regression validation;
- browser QA;
- responsive QA;
- accessibility;
- security;
- privacy;
- data integrity;
- performance and performance budgets;
- SEO for public search-facing surfaces;
- AI evaluations for meaningful LLM/agent behavior;
- release readiness for production-impacting changes.

## Rules

- Never disable, skip, weaken, or alter a test/check merely to make the pipeline green.
- If a check is genuinely obsolete or incorrect, change it only with evidence and explain why.
- Triage warnings: fix warnings relevant to the task or materially affecting security, reliability, accessibility, performance, or future compatibility; report low-impact out-of-scope warnings.
- Treat browser/runtime verification as distinct from code review or build success.
