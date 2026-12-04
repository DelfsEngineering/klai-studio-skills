# Data modeling

How to shape FileMaker tables and JSON so hooks can read and write them generically. Greenfield mostly; in Legacy it applies only to the slice being ported.

## Selector table and table occurrences

- Use a selector-type base table instead of Perform Find / Set Field sequences. It has its own table occurrence in the relationship graph, plus one occurrence per target table.
- One global key field per target table (`id<Table>`) lives in the selector table. Each target occurrence is related by `<SelectorTable>::id<Table> = <SelectorPrefix><Table>::id`, with "allow creation" on the target side.
- Effect: an empty key plus a field set creates a record; a set key updates that record. A hook sets selector keys and a universal CRUD script does the rest (see data-access-patterns.md and reference-artifacts.md).
- Benefits: no layout switch for the write, no found-set side effects on the user's context, one tested path for create, read, update and delete.
- Each target table needs a calculated `asJSON` field that the script returns.

## Related JSON list instead of portals

- Don't load a portal to get related rows. Set a selector key, read a prepared related-JSON calculation, put it on `$$BF_Model` (or `$$BF_App`), then queue a named action so a filter can run client-side.
- Pattern (used in `onFormRequest`):

```txt
Go to Layout [ "<SelectorLayout>" ]
Set Field [ <SelectorTable>::<matchKey> ; $keyList ]
Set Variable [ $rows ; <related JSON calc> ]
Set Variable [ $$BF_Model ; JSONSetElement ( $$BF_Model ; "rows" ; $rows ; JSONArray ) ]
Set Variable [ $$BF_Actions ; BF_SetAction_namedAction ( "<filter named action>" ) ]
Go to Layout [ original layout ]
```

## Calculated JSON fields and stored JSON

- Prefer existing `asJSON*` calculated fields and helper functions before hand-building response JSON. Point `GetColumn` family calls at an `asJSON` field to get ready-made JSON.
- When reading existing behaviour, inspect calculated `asJSON*` fields, relationships and stored JSON as well as hook scripts, because behaviour can live outside the visible handlers.
- Design rules for stored JSON (when to store versus calculate): Not yet documented.
