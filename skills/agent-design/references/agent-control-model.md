# Agent Control Model

Define per workflow:
- Goal
- Allowed tools
- Read/write permissions
- Step budget
- Retry budget
- Time budget
- Token/cost budget
- Approval-required actions
- Stop conditions
- Escalation conditions
- Final validation

Recommended loop:
Observe -> Plan -> Validate plan against constraints -> Act -> Validate result -> Update state -> Stop or continue.
