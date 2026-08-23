# Event Reliability Checklist
- Verify official producer delivery semantics.
- Verify signature/authenticity before trusting payloads where supported.
- Identify stable event/message ID.
- Define idempotency storage/window when needed.
- Do not retry permanent validation/auth failures.
- Bound retry count/time and use backoff for transient failures.
- Understand acknowledgement/visibility timeout behavior.
- Define ordering only to the granularity actually guaranteed.
- Ensure replay cannot bypass current permissions or validation.
