# Completion Policy

Use precise completion language.

## States

### IMPLEMENTED
The requested change has been written or configured.

### VERIFIED
The relevant behavior has been validated with appropriate evidence.

### PARTIALLY VERIFIED
Some meaningful validation was completed, but one or more relevant checks could not be performed.

### BLOCKED
A required part cannot be safely or accurately completed with the currently available inputs, access, environment, or tooling.

## Rules

- Implemented does not imply verified.
- Build success does not imply runtime, browser, UX, production, security, or performance verification.
- Unit tests do not imply end-to-end verification.
- Never fabricate successful validation.
- If preferred validation is unavailable, use the strongest available evidence and state exactly what remains unverified.
- Make a best effort to complete safe work despite blockers, but do not bypass approval gates, invent results, or weaken safety/security to claim success.
