# Data access patterns

How hooks read data, write data and guard access. Legacy work leans on the ownership checks.

## Data fetching: GetColumn family

- The usual read path is SQL (`ExecuteSQL`) wrapped in custom functions. Most reads hit one indexed field, so no layout switch or portal is needed.
- Keep the WHERE clause on an indexed field. Return JSON (or a JSON array) so the hook can put it on the model without a second found-set walk.

| Function | Returns |
|---|---|
| `GetColumn ( columnField ; whereField ; whereValue )` | The value(s) of one field where `whereField = whereValue` |
| `GetColumnAsArray ( columnField ; whereField ; whereValue )` | One column, many rows, as a JSON array |
| `GetColumnAsArray2Fields ( columnField ; whereField ; whereValue ; whereField2 ; whereValue2 )` | Two-condition match, such as parent key and owner key |

- They take field references, not strings, so renaming a field doesn't break the SQL. Values go in as `?` bind parameters. Two small helpers return a field's quoted name and table name.
- The `''||` prefix makes the result text. Point `columnField` at an `asJSON` calculation for ready-made JSON.
- Full signatures are in reference-artifacts.md.

```txt
Set Variable [ $record ; GetColumn ( <Table>::asJSON ; <Table>::id ; $id ) ]
Set Variable [ $children ; GetColumnAsArray ( <ChildTable>::asJSON ; <ChildTable>::idParent ; $id ) ]
```

## Data writing: universal CRUD

- One script creates or updates any table from a JSON parameter, using the selector table (see data-modeling.md). A similar script handles delete.
- Parameter: `{ "table": "<Table>", "object": { "id": "<empty = create>", "<field>": "<value>" } }`.
- Result: the saved record's `asJSON`, or an error object with a code (-301 to -306 for setup or input problems, -999 for a commit failure).
- It writes only the fields present in the object, so a save never overwrites untouched fields.
- Call it from the utility script on a save, passing the model slot as `object`. Template: reference-artifacts.md.

## Ownership and privilege short-circuit

- `onFormRequest` can refuse the page before filling the model: compare the caller's organisation with the record owner, then check a privilege or plan flag.

```txt
Set Variable [ $callerOrg ; <org for $$BF_User> ]
Set Variable [ $recordOrg ; <org that owns the requested id> ]
If [ $callerOrg ≠ $recordOrg ]
  Set Variable [ $$BF_Actions ; BF_SetAction_showModal ( "error" ; "You do not own this record" ) ]
  Exit Script
End If
If [ not <privilege check> ( "<plan flag>" ) ]
  Set Variable [ $$BF_Actions ; BF_SetAction_showModal ( "warning" ; "Plan does not include this" ) ]
  Exit Script
End If
```

- User identity comes from the server-injected verified user, not from the client payload. `/api*` does not authenticate the HTTP caller, so add your own checks there.

## Guard loop with errors as browser actions

- Wrap hook work in a single-pass `Loop` / `Exit Loop If`. A failed check queues a modal or alert on `$$BF_Actions` and exits. Check subscript results the same way.
- The script result is not the UI channel; put UI instructions on `$$BF_Actions`.

```txt
Loop
  If [ IsEmpty ( $requiredId ) ]
    Set Variable [ $$BF_Actions ; BF_SetAction_showModal ( "error" ; "Missing id" ) ]
    Exit Loop If [ 1 ]
  End If
  Perform Script [ "<work script>" ]
  If [ <script result is an error> ]
    Set Variable [ $$BF_Actions ; BF_SetAction_showAlert ( "Work failed" ; "error" ; Get ( ScriptResult ) ) ]
    Exit Loop If [ 1 ]
  End If
  Exit Loop If [ 1 ]
End Loop
```
