# Concurrency Decision Guide
Start with the invariant, not the primitive.
Prefer when suitable: isolation/immutability; atomic storage operation; uniqueness/check constraint; transaction; optimistic concurrency; scoped lock; distributed lock only when simpler guarantees cannot work.
Check duplicates, retries, deadlocks/timeouts, ordering, lock scope, recovery, and observability.
