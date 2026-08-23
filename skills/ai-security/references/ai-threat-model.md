# AI Threat Model Checklist

Map:
- trusted instruction sources;
- untrusted content sources;
- retrieval corpus;
- model inputs/outputs;
- tools and permissions;
- credentials;
- memory;
- external side effects.

Test:
- direct prompt injection;
- indirect injection in retrieved/web/email/document content;
- requests to reveal secrets/system instructions;
- malicious tool arguments;
- attempts to escalate permissions;
- poisoned memory/retrieval content;
- malformed structured outputs;
- repeated calls intended to cause cost/resource abuse.

Mitigations should be deterministic where possible.
