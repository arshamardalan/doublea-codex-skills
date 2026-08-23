# Schema Integrity Checklist

- Identify primary keys and stable identifiers.
- Encode required/unique/check/foreign-key constraints where appropriate.
- Define nullability and defaults deliberately.
- Model cardinality and cascading behavior explicitly.
- Add indexes from observed/expected query patterns, not by reflex.
- Check write amplification and unnecessary indexes.
- Use transactions for multi-step invariants where needed.
- Consider archival/retention and deletion requirements.
- Avoid storing derived data unless benefit outweighs consistency cost.
