# Refactor Safety Guide

Before a non-trivial refactor:

1. State the structural problem in one sentence.
2. Identify observable behavior that must not change.
3. Locate consumers and tests.
4. Identify recovery/rollback path.
5. Split the work into reviewable transformations.
6. Validate after high-risk transformations.
7. Review final diff specifically for hidden behavior changes.

Escalate if the refactor expands into architecture redesign, breaking contracts, new dependencies, migrations, or large out-of-scope cleanup.
