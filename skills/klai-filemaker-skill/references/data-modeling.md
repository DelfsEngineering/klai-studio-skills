# Data modeling

## Related records

Before writing through a relationship, verify the starting layout and table occurrence, match fields, storage options, related-create setting and target occurrence. Check that the relationship resolves to the intended record. Restore the caller’s context after commit or confirmed cleanup.

An empty match key can create a related record only where the relationship and FileMaker steps support it. Use an explicit create path when that contract is unclear. Treat a missing update target as a separate outcome. Clear transient match values where the surrounding workflow expects it. Be explicit about which script owns the layout, found set and temporary state.

## Store authoritative values and return projections

- Use fields for ownership, join keys, uniqueness, and values that need indexing or constraints.
- Use stored JSON for document-shaped settings or data that moves as a unit. Record who writes it, its schema and revision, and how schema changes are migrated. Scope preferences to the right user, account, organization, or installation.
- Use calculated JSON to return only what a caller needs. List, detail and public projections can have different shapes. Verify which one each caller reads.
- Use a write-conflict revision for saves where concurrent changes matter. Give public cache validators their own contract.
- For related rows, return a bounded, ordered JSON projection with an explicit empty shape. Use top-N for a preview and a paged contract for longer lists.

[Data access](data-access-patterns.md) · [Server behavior](server-behaviour.md)
