# Expand–Migrate–Contract

Use when production compatibility or data safety makes a single-step migration risky.

1. Expand: add backward-compatible schema/capability.
2. Migrate: backfill/copy/switch data gradually.
3. Validate: verify completeness, correctness, and active consumers.
4. Contract: remove old paths only after evidence and approval.

Useful for column replacement, relation reshaping, key changes, provider moves, or online migrations.
