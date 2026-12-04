# Reference artifacts

Generic templates and signatures to adapt. They are reference implementations, not required dependencies. `<Placeholders>` stand for your own names.

## Generic CRUD script template

One script creates or updates a record in any table from JSON. Setup: a `<SelectorTable>` with one global key field `id<Table>` per target table, and a `<SelectorLayout>` where each target has a table occurrence `<SelectorPrefix><Table>` related by `id<Table> = id`, with "allow creation" on the target side. An empty id creates; a set id updates. Parameter: `{ "table": "<Table>", "object": { "id": "<optional>", "<field>": "<value>" } }`.

```txt
Set Error Capture [ On ]
Set Variable [ $table ; JSONGetElement ( Get ( ScriptParameter ) ; "table" ) ]
Set Variable [ $object ; JSONGetElement ( Get ( ScriptParameter ) ; "object" ) ]
Set Variable [ $asJSONField ; "<SelectorPrefix>" & $table & "::asJSON" ]
Loop   # single pass, for error trapping
  If [ not <IsValidJSON> ( $object ) ]  $error = <ErrorObject> ( -301 ; "Invalid JSON object" ) ; Exit Loop If [ 1 ]
  If [ $object = "{}" ]                 $error = <ErrorObject> ( -302 ; "Empty object, nothing to write" ) ; Exit Loop If [ 1 ]
  If [ IsEmpty ( $table ) ]             $error = <ErrorObject> ( -303 ; "No table specified" ) ; Exit Loop If [ 1 ]
  If [ table name not found ]           $error = <ErrorObject> ( -304 ; "Table does not exist" ) ; Exit Loop If [ 1 ]
  If [ selector layout not found ]      $error = <ErrorObject> ( -305 ; "Selector layout missing" ) ; Exit Loop If [ 1 ]
  If [ selector occurrence not found ]  $error = <ErrorObject> ( -306 ; "Selector not related to target table" ) ; Exit Loop If [ 1 ]
  Go to Layout [ "<SelectorLayout>" ]
  If [ Get ( TotalRecordCount ) = 0 ]  New Record/Request  End If
  Set Field By Name [ "<SelectorTable>::id" & $table ; JSONGetElement ( $object ; "id" ) ]
  Set Variable [ $object ; JSONDeleteElement ( $object ; "id" ) ]
  Loop over JSONListKeys ( $object ; "" ):   # write only the fields present
    Set Field By Name [ "<SelectorPrefix>" & $table & "::" & $key ; JSONGetElement ( $object ; $key ) ]
  Commit Records/Requests
  If [ Get ( LastError ) ≠ 0 ]
    Revert Record/Request
    $error = <ErrorObject> ( -999 ; "Unable to commit " & $table & " record. Error: " & Get ( LastError ) ) ; Exit Loop If [ 1 ]
  End If
  Set Variable [ $result ; GetField ( $asJSONField ) ]
  Exit Loop If [ 1 ]
End Loop
Go to Layout [ original layout ]
Exit Script [ If ( not IsEmpty ( $error ) ; $error ; $result ) ]
```

Returns the saved record's `asJSON`, or an error object (-301 to -306 setup or input, -999 commit failure). `<IsValidJSON>` and `<ErrorObject>` stand for JSON-validation and error-object custom functions you already have. Per-table `asJSON` overrides can go in a `Case()`. A separate delete script usually sits beside it.

Call from a utility script:

```txt
Perform Script [ "<CRUD script>" ; Parameter: JSONSetElement ( "" ;
  [ "table" ; "<Table>" ; JSONString ] ;
  [ "object" ; JSONGetElement ( $$BF_Model ; "<modelKey>" ) ; JSONObject ] ) ]
Set Variable [ $saved ; Get ( ScriptResult ) ]
```

## Custom function signatures

```txt
GetColumn ( columnField ; whereField ; whereValue )
  // value(s) of columnField where whereField = whereValue
  Let ( [ sql = List ( "SELECT ''|| " & <GetFieldName> ( columnField ) ;
                       "FROM " & <GetTableName> ( whereField ) ;
                       "WHERE " & <GetFieldName> ( whereField ) & "=?" ) ] ;
    ExecuteSQL ( sql ; "" ; "" ; whereValue ) )

GetColumnAsArray ( columnField ; whereField ; whereValue )
  // same query; rows comma-joined and wrapped in [ ] to form a JSON array
  "[" & ExecuteSQL ( sql ; "" ; "," ; whereValue ) & "]"

GetColumnAsArray2Fields ( columnField ; whereField ; whereValue ; whereField2 ; whereValue2 )
  // same, with "AND <whereField2>=?" and both values bound
```

`<GetFieldName>` and `<GetTableName>` return a field's quoted field name and table name from a field reference.

Helper action builders (names vary by helper file): `BF_SetAction ( action ; optionsJSON )`, `BF_SetAction_Function ( js )`, `BF_SetAction_Path ( path )`, `BF_SetAction_showAlert ( title ; type ; text ; options )`. Each appends one action to `$$BF_Actions` and returns the array.

## Document upload example

A thin hook script reads the options, hands off to an existing reusable script, writes the result on `$$BF_Model`, and exits. There are two upload backends, chosen by the upload component's file-proxy option: **S3 direct** (FileMaker returns presigned URLs, stores metadata only) and the **Klai file proxy** (client uploads to temporary storage that expires in 24 hours, then FileMaker pulls the file into a container).

S3 direct. The component calls `runUtilityHook` with `type: "getSignedURL"` and a `files` array, batching files with a short debounce (120 ms). Each file entry has `idFile`, `extension`, `name`, `type`, `size`, `meta`. FileMaker must echo `idFile` and return:

```json
{ "files": [ { "idFile": "<echoed>", "url": "<PUT presigned URL>", "downloadUrl": "<GET presigned URL>",
               "meta": { "idDocument": "<document id>" } } ] }
```

```txt
# hook script (S3 direct)
Set Variable [ $files ; JSONGetElement ( $$BF_Hook ; "options.files" ) ]
Perform Script [ "<URL signing script>" ; Parameter: JSONSetElement ( "" ; ["files"; $files; JSONArray] ; ["path"; <bucket path>; JSONString] ) ]
Set Variable [ $files ; JSONGetElement ( Get ( ScriptResult ) ; "files" ) ]
Set Variable [ $$BF_Model ; JSONSetElement ( $$BF_Model ; "_uploadSignedUrls" ; $files ; JSONArray ) ]
Exit Script [ Text Result: 1 ]
```

- Return the `files` array both on `$$BF_Model._uploadSignedUrls` and in the signing script's result. A FileMaker result of `{ "error": {} }` is not a failure to the front end; only a non-empty `error` object is.
- Proxy path: `runUtilityHook` (`uploadHandler`) sends `{ files: [ { url, fileName, uuid } ] }`; create the record, then Insert from URL into the container within 24 hours. Check extended privileges and network access for the container.
- The source guide writes Insert from URL inside a Set Field calculation, which is not how that step is normally used; it is probably a standalone Insert from URL step into the container field (confirm in your FileMaker version).
- Expiry: the guide's script signs PUT URLs for 900 seconds (15 minutes) and GET URLs for 86400 seconds (24 hours); one line in the same guide says PUT is 30 minutes. Pick one and document it.
- Each uploader instance needs a unique name.

## API callback response envelope

```txt
Set Variable [ $method ; JSONGetElement ( $$BF_Payload ; "data.params.method" ) ]
Set Variable [ $response ; JSONSetElement ( "" ; "ok" ; True ; JSONBoolean ) ]
Set Variable [ $contentType ; "json" ]
Set Variable [ $statusCode ; 200 ]
```

- `$response` is the body. `$contentType` is `json` (default), `xml`, `text` or `html`. For JSON make `$response` a JSON object; for other types set the exact string.
- `$statusCode` and `$headers` (a JSON object) are optional and need the callback script changed to pass `data.statusCode` and `data.headers` through.
- Methods: GET, POST, PUT, PATCH, DELETE. Inbound data includes headers, query, body and `params.method`.
- Site-root `.well-known` GET/HEAD requests (beta) reach the same hook with `params.wellKnown` true and `params.path`. Return 200 only for a file you serve, with the exact file text and `$contentType` `text`. For any other path leave `$contentType` empty so Klai returns 404.
- The calling server may time out on slow work: queue it and return a token or status.
