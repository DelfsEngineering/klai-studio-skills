# Hook, API, and response examples

Adapt these examples to the verified Helper, gateway and business file. Angle brackets and pseudocode indicate steps that need an actual script, field, layout, or function from that file.

## Thin utility hook

1. Read the branch from `$$BF_Payload` at `data.hookPackage.options.type`. Resolve the actor from the route's verified user context. For a fictional `reserveBoat` action, pass approved changes to a named API. Handle an unknown branch explicitly.
2. Put both observations from `Perform Script` into one variable on the next script step.

```text
Perform Script [ "<resolved API>" ; Parameter: $request ]
Set Variable [ $call ; Value:
  JSONSetElement ( "{}" ;
    [ "stepError" ; Get ( LastError ) ; JSONNumber ] ;
    [ "apiResult" ; Get ( ScriptResult ) ; JSONString ]
  )
]
```

3. Handle a nonzero `stepError` as a failed call. Parse `apiResult` against the [agreed contract](#single-record-business-api). A subscript that omits its result can leave a prior [Get ( ScriptResult )](https://help.claris.com/en/pro-help/content/get-scriptresult.html) visible. Return an explicit outcome on every API path. For repeated writes to the same ID, verify which attempt succeeded, for example with an echoed request ID.
4. After verified success, update the intended `$$BF_Model` or `$$BF_App` keys and append the supported success action if needed. For failure, use the response path supported by the receiver and caller, with a safe error message. Verify every action helper's name, arity and return value before using it. Use the receiver’s required script exit value. The browser should show Saved only for the agreed success outcome with no overriding error.

### List and detail example

A fictional rental shop might return a public `boatChoices` array in `$$BF_App` and the customer’s `rentalDraft` in `$$BF_Model`. These keys are illustrative. Verify the actual client contract.

- **Load or refresh.** Reuse the authorized list read. Return an array, including `[]` for a successful empty read. On a failed read, surface the error. Retain a prior list only while its scope and access remain valid. A previous value may be absent in a new request.
- **Select.** Check access to the requested record. Return only the permitted detail fields. Clear stale detail when access changes.
- **Save or delete.** Validate the write result before a refresh can replace `Get ( ScriptResult )`. On failure keep the user’s draft when permitted. After confirmed success, update or clear the selected detail and refresh the affected list. Prefer the shared read over replaying page-load side effects. If refresh fails after commit, say “Saved, but the list could not refresh” and retry the read only.

## Single-record business API

Preserve the existing API contract. For a new API, follow the project's [resolved standards](https://help.claris.com/en/agentic-development-kit-help/content/standards-packs.html). Choose one status convention per API.

| Contract | Example confirmed save | Failure |
| --- | --- | --- |
| Claris ADK baseline | `{"errorCode":0,"message":"","data":{"id":"demo"}}` | Nonzero numeric `errorCode` and a safe message |
| Boolean example | `{"ok":true,"data":{"id":"demo"}}` | `{"ok":false,"error":{"code":"COMMIT_FAILED","message":"Save failed"}}` |

Check the declared JSON type and value before coercion. Reject missing, malformed or contradictory status, including strings such as `"0"` or `"true"`. Confirm the agreed commit guarantee and expected data, including a matching update ID. Reconcile uncertain writes before retrying. Preserve internal diagnostics and return failures even when logged.

```text
Set Error Capture [ On ]
Require a clean editing context or use one owned by this API.
Record the original layout and any context the API needs to restore.
Single-pass guard loop:
  Validate request shape, identity, allowed fields and types.
  Resolve exactly one authorized update target, or take the explicit create path.
  Acquire the required record context or lock. Capture each material step error immediately.
  Recheck mutable ownership and the expected revision under the lock.
  For each approved field:
    Set the field.
    On the next step save Get ( LastError ).
    On failure stop writing and preserve that code.
  If all writes succeeded, commit the record.
    On the next step save Get ( LastError ).
    On failure preserve that code as the commit error.
  Build success only after a confirmed commit.
On failure revert pending edits owned by this operation and capture the revert outcome immediately.
If revert fails, preserve the primary error and report uncertain cleanup. Block any later commit or navigation that could save pending edits, including in the receiver.
Restore context only after confirming commit or cleanup for this request.
Return the saved result and cleanup outcome through the agreed channel.
```

For a related write, resolve the target occurrence and record before setting fields. For deletion, capture each delete and commit result immediately. State what happened to every requested record when cleanup spans multiple operations. See [server behavior](server-behaviour.md) for multi-record transactions.

[Claris Set Error Capture](https://help.claris.com/en/pro-help/content/set-error-capture.html) · [Data access](data-access-patterns.md)

## HTTP callback response

Verify the request method and path in `data.params.method` and `data.params.path` against the installed adapter. Match the exact approved endpoint. For a protected operation, verify service identity, permissions and tenant access. Limit anonymous responses to approved public data.

A fictional rental shop could publish its opening hours. On a compatible Klai adapter, set these fields on the envelope returned to the gateway.

| Public contract field | Example value | JSON type |
| --- | --- | --- |
| `data.response` | `{"opensAt":"09:00"}` | Object |
| `data.contentType` | `"json"` | String |
| `data.statusCode` | `200` | Number |
| `data.headers` | `{}` | Object, when supported |

Use a string body for text, HTML or XML. Verify status and headers at the gateway.

For gateways supporting Klai’s beta `.well-known` GET/HEAD routing, check reserved paths, including MCP discovery and ACME. Use `data.params.wellKnown` and the path to match only the intended file. For an unmatched, nonreserved verification path, leave the content type empty on the documented Klai adapter so the gateway returns 404 with an empty body. Stop there. Never fall through to a private API. Verify GET and HEAD on the deployed gateway.

[Klai callback docs](https://docs.klai.studio/reference/hooksoverview/callback) · [Well-known URLs](https://docs.klai.studio/reference/hooksoverview/well-known)

## Uploads

Use the installed uploader and Klai's `assistantGuide_Document_handling` to verify the action type and callback contract.

- **Direct upload.** For the documented `getSignedURL` flow, read the approved file list from hook options and call the existing signing API. Validate file metadata and its intended record. Echo each `idFile` and return the URL fields the component expects. In the documented uploader flow the browser consumes `$$BF_Model._uploadSignedUrls`. The signer result stays a separate API contract. Verify the actual PUT and GET expiry in the signer.
- **File proxy.** For the documented `uploadHandler` flow, verify the temporary file contract and expiry. Validate record access before retrieval. Use the supported FileMaker insert step for the container and verify the result before reporting success.

Give multiple uploader instances distinct identities using the options supported by that component. Test both failure and success through the normal upload action.
