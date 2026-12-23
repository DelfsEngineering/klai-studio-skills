# Data access patterns

## Authorize each operation

1. Validate request shape and identifiers before a lookup. Resolve the signed-in actor from the server-provided user and the project's existing access helpers. Use the verified caller for service routes.
2. Require a resolved actor, a resolved target for updates and deletes, and the expected tenant or ownership match. Check required membership, privilege, and environment locks. Resolve ownership from stored records. Stamp it from the authorized context on create.
3. Scope child lookups and lists by parent and tenant where applicable. Verify related writes independently. Return only permitted rows and fields.
4. Map each mutation to approved writable fields, JSON types, and field-specific rules. Omitted keys preserve values. Define explicit null and empty values per field. Treat ownership and primary keys as separately controlled.

## Read prepared projections

Verify the signatures and result types of installed lookup functions. Use field references and bound SQL values where supported. Reuse an authorized JSON projection when its fields and types match the caller’s contract.

For a single record, distinguish no match, one match, unexpected duplicates, and a query failure. For arrays, return a typed empty array when absence is expected. Check for SQL errors and validate JSON types before returning a projection. Concatenating SQL rows into JSON requires each row to be serialized for that JSON position.

## Write through a bounded API

For a general record writer, restrict the destination and writable fields inside the authorized API. Verify its input and result. Confirm the layout, relationship context and expected record before setting fields.

Capture `Get ( LastError )` immediately after important FileMaker steps, including each field write and commit. Save the first meaningful failure before calling revert, logging, or restoring context. Revert pending changes owned by the operation on failure. Return a typed outcome every time, including a failure during delete. Specify whether a previously deleted target is a safe success for a repeated request, and report any partial cleanup.

[Examples](reference-artifacts.md) · [Relationships and JSON modeling](data-modeling.md) · [Transaction and retry scope](server-behaviour.md) · [Claris Set Error Capture](https://help.claris.com/en/pro-help/content/set-error-capture.html)
