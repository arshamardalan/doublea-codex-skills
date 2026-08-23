# Async Processing Decision Guide
Consider async when work can exceed runtime limits, users should not wait, transient failures need retries, load should be buffered, work needs isolation, or scheduled/high-throughput execution requires workers.
For async jobs define payload/version, idempotency key, status states, timeout, retry classes/budget/backoff, cancellation, result retention, observability, and recovery/replay behavior.
