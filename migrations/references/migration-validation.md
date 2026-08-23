# Migration Validation

Choose evidence appropriate to the change:

- pre/post row counts;
- invariant queries;
- null/duplicate checks;
- referential-integrity checks;
- checksums or sampled comparisons;
- application read/write smoke tests;
- performance/lock observations;
- compatibility with old/new app versions;
- backup/restore readiness for risky changes.

Do not call a data migration successful solely because the migration command exited zero.
