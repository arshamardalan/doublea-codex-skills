# Backend Checklist
- Identify transport, application, persistence, and external-service boundaries.
- Verify authentication and authorization separately.
- Validate untrusted input at the trusted boundary.
- Define timeout and failure behavior for network calls.
- Check retry safety and idempotency before adding retries.
- Preserve transaction and data-integrity guarantees.
- Keep logs useful without secrets or sensitive payloads.
- Check existing contracts before breaking changes.
- Validate happy path plus meaningful failure paths.
