# Server behaviour

What the server provides around each hook call, and how to use it. These are typical patterns, not mandates.

## Request context globals

- Request globals are read-only at hook time; the host fills them before the script runs: `$$BF_Query`, `$$BF_User`, `$$BF_Payload`.
- The server attaches host, domain, subdomain, params and the verified user (secrets stripped). Identity comes from the verified user, not the client payload.
- For utility calls the call type is in the payload; fall back to `$$BF_Hook` if it is empty.

```txt
Set Variable [ $id ; JSONGetElement ( $$BF_Query ; "id" ) ]
Set Variable [ $who ; JSONGetElement ( $$BF_User ; "id" ) ]
Set Variable [ $type ; JSONGetElement ( $$BF_Payload ; "data.hookPackage.options.type" ) ]
If [ IsEmpty ( $type ) ]  Set Variable [ $type ; JSONGetElement ( $$BF_Hook ; "options.type" ) ]  End If
```

## Client action queue

- UI instructions go into `$$BF_Actions` as a JSON array. The script result is not the UI channel.
- Usual hooks: `onUtility`, `onFormRequest`, `onLogin`, `onRegistration`. The same hook may also write `$$BF_Model` or `$$BF_App`; those are data, not actions.
- The client runs returned actions in order on the same action thread. `runUtilityHook` waits for the hook, then runs what came back. `nonBlocking` lets later actions continue, but the utility call still completes.

```txt
Set Variable [ $$BF_Actions ; BF_SetAction_showAlert ( "Saved" ; "info" ; "Record saved" ) ]
Set Variable [ $$BF_Actions ; BF_SetAction_Path ( "/home" ) ]
Exit Script
```

## Shared page model

- `onFormRequest` builds the page by writing slots on `$$BF_Model`. Later hooks, especially `onUtility`, read those slots back. Merge and replace rules are in core-concepts.md.

```txt
# onFormRequest
Set Variable [ $$BF_Model ; JSONSetElement ( $$BF_Model ; "detail" ; $row ; JSONObject ) ]
# a later onUtility on the same page
Set Variable [ $id ; JSONGetElement ( $$BF_Model ; "detail.id" ) ]
```

## App-scoped cache

- Write lists the session reuses onto `$$BF_App`, separate from the page model. `$$BF_App` is outbound only; the live app model is not read back into it.
- A synced key (`appSync`) belongs on the app; if returned in both, the app value wins.

```txt
Set Variable [ $$BF_App ; JSONSetElement ( $$BF_App ; "recent" ; $rows ; JSONArray ) ]
# the client session reuses app.recent on later pages
```

## Top-N trim

- A lightweight alternative to pagination: sort the found set, omit everything after N, and send the summary. Offset pagination was not observed.

```txt
Go to Layout [ "<ListLayout>" ]
Sort Records [ by <modified field> ; descending ]
If [ Get ( FoundCount ) > $n ]
  Go to Record/Request/Page [ $n + 1 ]
  Omit Multiple Records [ Get ( FoundCount ) - $n ]
End If
Set Variable [ $$BF_App ; JSONSetElement ( $$BF_App ; "recent" ; <summary JSON> ; JSONArray ) ]
```

## Long work on the server

- Limits: server hooks have 20 seconds before Klai treats them as failed; user create has 30 because it also runs registration. The browser allows 30 seconds for a whole sign-up request. There is no retry after a timeout. FileMaker error 1629 maps to Timeout; HTTP 408 only labels the client error page, and since base code v2.1 a 408 is a warning only. The client waits for the socket to be online before any hook call. Keep script run time short under traffic.
- Keep short work in the hook. Send only slow work to the server: `Perform Script on Server` with Wait off, plus a short interrupt check inside long loops.
- For API callbacks, queue the work and return a token or status instead of making the caller wait.

```txt
Loop
  Perform Script [ "<loop interrupt>" ]
  Exit Loop If [ $index ≥ $count ]
  Perform Script on Server [ "<long job>" ; Parameter: $id ; Wait: Off ]
  Set Variable [ $index ; $index + 1 ]
End Loop
```

- Slow API work: queue a workflow and return only what can be prepared quickly, such as a token or processing status. For slow utility hooks on the client side, `nonBlocking` lets other actions run meanwhile.
- Login hook failures surface as error 10157 (OAuth login: 10158), usually a FileMaker-side issue.
- What users see on failure: deprecated tab change shows an error toast; deprecated on-complete shows a toast; an HTTP 408 changes the error page text. Timeout-specific UX for the hooks in use: Not yet documented.
- Not yet documented: timeout-specific UX per hook. Transactions, Freeze Window, offset pagination and cookie handling in hook scripts were not observed.
