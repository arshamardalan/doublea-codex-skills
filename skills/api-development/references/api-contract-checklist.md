# API Contract Checklist
- Define operation semantics, request fields, limits, defaults, response shape, and errors.
- Make authentication and authorization explicit.
- Validate untrusted input server-side.
- Avoid exposing sensitive internals.
- Consider existing consumers and compatibility.
- Define idempotency where duplicate submission matters.
- Consider abuse protection for public, expensive, or sensitive operations.
- Add versioning only with evidence.
- Cover meaningful contract/integration behavior with tests.
