# Structured Output Contracts

When code consumes model output:
- prefer schema-constrained output;
- validate required fields and types;
- constrain enumerations/ranges where possible;
- reject malformed or unauthorized values;
- distinguish model confidence from permission;
- never execute sensitive actions solely because the model emitted a valid-looking command.
