# CLI Quality Checklist

Use for reusable or distributed tools.

- Is the command purpose obvious from its name/help?
- Are required inputs validated before side effects?
- Are error messages actionable?
- Are exit codes meaningful?
- Are stdout/stderr used conventionally where relevant?
- Are secrets excluded from logs and command output?
- Are destructive operations explicit and gated?
- Does automation/non-interactive use need support?
- Are platform assumptions documented and tested?
- Are important success and failure paths covered by tests or executable verification?
