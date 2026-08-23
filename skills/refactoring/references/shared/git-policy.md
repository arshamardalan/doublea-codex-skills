# Git Policy

- Inspect Git status before meaningful edits.
- If uncommitted changes exist before starting, stop and ask the user how to proceed.
- Preserve user changes unless explicitly instructed otherwise.
- Understand the repository's branch strategy before creating branches.
- Use context-aware branching: large changes may deserve a separate branch; small tasks may remain on the current branch.
- Review diffs before considering work complete.
- Commit when appropriate using short, clear, descriptive messages.
- Keep commits logically scoped; avoid mixing unrelated changes when practical.

## Approval required

Do not perform force-push, hard reset, history rewrite, branch deletion, or similarly destructive/sensitive Git operations without explicit approval.
