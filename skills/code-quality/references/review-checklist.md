# Code Review Checklist

Use when a deeper local quality review is justified.

- Does each changed unit have a clear responsibility?
- Are names precise and consistent with the project?
- Is control flow understandable without excessive mental state?
- Is duplicated logic actually the same rule and worth consolidating?
- Are errors handled intentionally rather than swallowed?
- Are comments useful and current?
- Did the task create dead code or stale imports?
- Did any check get weakened, skipped, or disabled?
- Are public contracts and compatibility preserved?
- Is any abstraction more complex than the problem it solves?
