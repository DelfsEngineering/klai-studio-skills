# Hook patterns

The FileMaker hooks in use, two deprecated hooks still listed, and the proven flows built on them. Every hook a run uses must be backed by this file (Gate B). Don't invent hooks; unknown hook names can pass through, but only the names below are FileMaker hooks.

Naming convention: the `$$BF_*` variable names used here are the standard, canonical names for this convention; keep them as written and do not rename or strip them.

## Hook inventory

11 FileMaker hooks in use: 9 script-gateway hooks and 2 client lifecycle hooks. Two further hooks are deprecated and stay listed as deprecated. Component events, front-end named actions, the connection diagnostic tool, and the internal AI tool are not hooks.

**Script-gateway hooks (9)** all run the single dispatcher script in FileMaker.

| Hook | When it fires | Typical use |
|---|---|---|
| `onFormRequest` | Page load, when enabled on the page. Skipped with query `_onFormRequest=0`; server-rendered page fetches don't set that skip. Auth runs first | Fill `$$BF_Model` for the page; refuse the page (ownership, plan). An error code fails the load |
| `onUtility` | The `runUtilityHook` action | Page actions: save, delete, refresh, branch on `options.type` |
| `onBeforeRegistration` | Before a new user record is created (password signup or new OAuth user). Returning sign-ins and internal creates skip it | Allow or block signup with `model.createUser` |
| `onRegistration` | After the user is created and verification sent | Post-signup logic; failure does not delete the user |
| `onLogin` (server) | After a successful login (standard or OAuth) | App flags, role-based actions, redirect override |
| `onAuthNotifier` | Server auth-mail notifier; trusted server only | Send verification, reset and magic-link mail by `type` |
| `onApiCall` | Any method on `/api*`; trusted server only | External callbacks, data endpoints, entry links |
| Message received | Realtime channel `receive` and `listen` modes; trusted server only | React to a channel message |
| `onSiteMap` | `GET /sitemap.xml` | Add dynamic clean URLs to the sitemap |

**Client lifecycle hooks (2).** Action arrays on the site or page. They call FileMaker only if an action is `runUtilityHook`.

| Hook | When it fires | Typical use |
|---|---|---|
| `onAppLoad` | After the site loads (skipped with `_onAppLoad=0`) | App-wide start-up actions |
| `onFormLoad` | After the page load applies returned actions; also on hydration | Auth actions such as `authVerify` or token login; start-up utility call |

**Deprecated hooks (2).** Still listed. Do not treat them as current hooks for new work.

| Hook | Status | Notes |
|---|---|---|
| `onTabChange` | Deprecated | Wizard tab change, when server validation is on. Agents can build their own custom check instead |
| `onComplete` | Deprecated | `runOnCompleteHook`, after client validation. Finish a wizard; returned actions run, no actions means go to `/` |

## Hook-type selection

One row for each of the 11 FileMaker hooks in use. Cells use only what this skill already documents. A return that is not documented is "Not yet documented".

| Hook | When to use it | What triggers it | What it returns |
|---|---|---|---|
| `onFormRequest` | Fill `$$BF_Model` for a page whose data comes from FileMaker; refuse the page for ownership or plan | Page load, when enabled on the page. Skipped with query `_onFormRequest=0`; server-rendered page fetches don't set that skip. Auth runs first | Writes slots on `$$BF_Model`. A `data.code` in the result fails the load. Returned actions queue before `onFormLoad` |
| `onUtility` | Page actions such as save, delete, or refresh; branch on `options.type` | The `runUtilityHook` action | Model merge and queued actions. FileMaker can return `model`, `app`, `actions`, and `pages` / `form` updates |
| `onBeforeRegistration` | Allow or block signup | Before a new user record is created (password signup or new OAuth user). Returning sign-ins and internal creates skip it | `model.createUser`: true allows, false blocks. A missing hook, error, or other value allows signup |
| `onRegistration` | Post-signup logic. Failure does not delete the user | After the user is created and verification sent | Returned actions join the sign-up thread. None means the browser goes to the dashboard. An error leaves the user in place and stops the thread |
| `onLogin` (server) | App flags, role-based actions, or a redirect override. Separate from the client `onLogin` named action | After a successful login (standard or OAuth). Payload is only `{ query }`; identity comes from the session | Flags, role-based actions, or a path action. Redirect order: a returned path action, then the `?redirect` query, then `/` |
| `onAuthNotifier` | Send verification, reset, and magic-link mail by `type` | Server auth-mail notifier; trusted server only | Ignores returned actions and model changes. Return shape: Not yet documented |
| `onApiCall` | External callbacks, data endpoints, or entry links. Authenticate the HTTP caller in the hook | Any method on `/api*`; trusted server only | `$response` body. `$contentType` is `json` (default), `xml`, `text`, or `html`. `$statusCode` and `$headers` are optional. Slow work: return a token or status |
| Message received | React to a channel message | Realtime channel `receive` and `listen` modes; trusted server only | `receive` is awaited but its return value isn't applied; `listen` isn't awaited. Return shape: Not yet documented |
| `onSiteMap` | Add dynamic clean URLs to the sitemap | `GET /sitemap.xml` | `response.urls`, each with `loc` (must start with `/`) and optional `lastmod`. A missing or malformed hook falls back to the static sitemap |
| `onAppLoad` | App-wide start-up actions | After the site loads (skipped with `_onAppLoad=0`) | Client action array. FileMaker is called only if an action is `runUtilityHook` |
| `onFormLoad` | Auth actions such as `authVerify` or token login; start-up utility call | After the page load applies returned actions; also on hydration | Client action array. FileMaker is called only if an action is `runUtilityHook` |

## Component lifecycle events

These are events and reserved named action names for custom components. They are not FileMaker hooks and they are not in the hook count.

| Event | When it fires | Typical use |
|---|---|---|
| `onBeforeMount` | Just before a custom component renders | Prepare the component |
| `onMount` | After the before-mount event finishes | Start the component |
| `onUpdated` | Component update | React to an update |
| `onBeforeDestroy` | Just before a custom component is removed | Prepare clean-up |
| `onDestroyed` | After a custom component is removed | Component clean-up |

## Front-end named actions

These are front-end named actions, not FileMaker hooks.

| Named action | When it fires | Typical use |
|---|---|---|
| `onDeployPost` | After a deploy | Front-end work after deploy; without a handler the client shows a refresh banner |
| `onLogin` (client) | After login success | Browser-side UI or state work |

The server `onLogin` FileMaker hook and the client `onLogin` named action both exist and are separate. Don't assume an order between them. Use the server hook for FileMaker logic and the named action for browser work.

## Connection diagnostic tool

The Helper-to-business connection probe is a status and diagnostic tool for checking connections. It is not a FileMaker hook and it is not in the hook count. It confirms the helper file and the business file can reach each other.

## Internal AI tool

The AI assistant tool is an internal AI tool, not a FileMaker hook, and it is not in the hook count. Assistant or MCP tool calls use it; trusted server only. Semantic search doesn't use this tool. The function name is inside the payload, not the script name. `nonBlocking: true` returns to the model at once. Return shape: Not yet documented.

**Behaviour notes**
- No logout hook. Logout signs out, then the current action continues.
- Registration is two hooks with different policies: only `createUser === false` blocks signup (a missing hook, error or other value allows it); a failed `onRegistration` does not roll back the user.
- `onLogin` redirect order: a returned path action, then the `?redirect` query, then `/`. Only return a path to override.
- The login hook is separate from the client `onLogin` named action; don't assume an order between them.
- No script-call retry after the 20-second limit; user create allows 30 seconds because it also runs registration.
- Gateway classes: anonymous-safe hooks; hooks that need a signed-in user (including login); hooks only the server may call (auth notifier, message received, API callback). The internal AI tool is also trusted-server only and is not a FileMaker hook. Unknown hook names are allowed with a warning, so no list of custom names exists.
- Each hook set is a script folder: scoped sets hold `onUtility` and, when enabled, `onFormRequest`; the helper file resolves the folder from `hookSetName` and the common hook-set name. Script names beyond that: Not yet documented.

## Hook details by type

- **`onFormRequest`:** fires after auth and cache hooks when enabled. A `data.code` in the result fails the load. The client won't serve its cached copy when the hook is on. Returned actions queue before `onFormLoad`.
- **`onLogin` (server):** FileMaker hook after authentication, with only `{ query }` in the payload; identity comes from the session. It can load flags, return role-based actions, or override the destination. Failures map to error 10157 (OAuth: 10158). The client `onLogin` named action (`site.content.namedActions.onLogin`) also exists and is separate; use the server hook for FileMaker logic and the named action for browser work.
- **`onBeforeRegistration`:** `model.createUser` true allows, false blocks (the sign-up page shows "User not authorized to register"). A missing hook allows signup. For a new OAuth user read `email`, `nameFirst`, `nameLast` from `$$BF_User` (registration input, not yet a signed-in user). It is separate from the helper file's "Auto Enable User Accounts", which only decides whether a new user can sign in.
- **`onRegistration`:** runs in the same sign-up request, so a long script delays the response (the browser allows 30 seconds). Payload: `data.user` (the new record; the helper replaces it with the users table's `asJSON`), `data.model` (sign-up page model without passwords), `data.form`, `data.pages`, `data.query`. Returned actions join the sign-up thread; none means the browser goes to the dashboard. An error leaves the user in place and stops the thread.
- **`onAuthNotifier`:** the verification mail sent at registration also carries `data.model`; later resends, resets and magic links don't.
- **`onApiCall`:** the endpoint is `/api*`; GET, POST, PUT, PATCH and DELETE; text, JSON and XML bodies. Structure a multi-endpoint API as a versioned dispatcher script that parses the endpoint and calls one script per endpoint; each endpoint gathers data and formats the response rather than holding business logic, and logs at its head. Rough capacity: about 20 concurrent calls or 1800 calls a minute, depending on the server. The envelope is in reference-artifacts.md.
- **`onSiteMap`:** return `response.urls`, each with `loc` (must start with `/`) and optional `lastmod`. A missing or malformed hook falls back to the static sitemap; the result is cached for an hour.
- **`onTabChange` (deprecated):** wizard pages only. Agents can build their own custom check instead. If client-side validation fails, this deprecated hook does not run.
- **`onComplete` (deprecated):** wizard pages only. If `wizardOnComplete_actions` is set, those client actions replace the hook.
- **Message received:** `receive` is awaited but its return value isn't applied; `listen` isn't awaited. Authenticated join, leave and send go through helper scripts.
- **`onDeployPost`:** front-end named action, not a FileMaker hook. Payload carries `source`, `reason`, `deployedAt`, `version`, `note`, `idEnvironment`, `idApp`. Without a handler the client shows a refresh banner.

## Canonical hook template

Use this shape for every hook type in the inventory above. Fill each part from that type's inventory row and its details. These are typical patterns, not mandates. Keep the `$$BF_*` names as written.

### Doc block

Start the hook with a short doc block that states the hook's purpose: which inventory type it is, when it fires, and what it is for. Keep the purpose generic. Do not put credentials, customer names, or private names in the doc block.

### Prove ownership from `$$BF_User`

- `$$BF_User` is the verified user the server attaches before the hook runs. That global is the source of truth for identity.
- Never take identity, owner, or organisation from browser input: not from the page model, not from `$$BF_Query`, and not from values the client put in the payload.
- Resolve the caller from `$$BF_User`, then prove the caller may see or change the record. Ownership techniques are in data-access-patterns.md.
- If this hook type can run with no signed-in user, do not return owned records.

### Business rules

- Apply the rules this hook type needs after ownership is proved: required inputs, privilege or plan, and the type's own allow or refuse rule.
- Exit through the single-loop error trapping already documented in data-access-patterns.md (the guard loop). A failed check queues the UI message on `$$BF_Actions` when that type returns actions, then exits the loop.
- Check subscript results the same way. The script result is not the UI channel.

### Retrieve data

- When the hook returns record data, read it from an `asJSON` calculation (or a related `asJSON` field). Prefer that prepared JSON over hand-building the response.
- Return only the fields the front end needs for this hook. Do not send unused columns or another owner's rows.
- Put the result on `$$BF_Model` or `$$BF_App` as that hook type documents, key by key when the model is merged.

```txt
# <hook type>: <purpose>
Set Variable [ $caller ; <owner for $$BF_User> ]
Loop
  If [ IsEmpty ( $caller ) or <caller does not own the record> ]
    Set Variable [ $$BF_Actions ; BF_SetAction_showModal ( "error" ; "You do not own this record" ) ]
    Exit Loop If [ 1 ]
  End If
  If [ <business rule failed> ]
    Set Variable [ $$BF_Actions ; BF_SetAction_showModal ( "error" ; "<reason>" ) ]
    Exit Loop If [ 1 ]
  End If
  Set Variable [ $row ; <Table>::asJSON ]
  Set Variable [ $$BF_Model ; JSONSetElement ( $$BF_Model ; "<modelKey>" ; <only the fields the front end needs> ; JSONObject ) ]
  Exit Loop If [ 1 ]
End Loop
```

## Hook work and `runUtilityHook` routing

These are typical patterns, not mandates. Align each hook with the four-part canonical template: doc block, prove ownership from `$$BF_User`, business rules with the single-loop guard, retrieve data via `asJSON`.

- `runUtilityHook` is a browser-side action, not a FileMaker hook. A button can run it with `type: "save"` and the `modelFilterKeys` it needs. Klai attaches the verified user and sends the call to the dispatcher, which routes to `onUtility` in the page's hook set.
- `onUtility` reads `options.type` from `$$BF_Payload` (`data.hookPackage.options.type`) and applies that hook's own work in the four-part shape. The client applies whatever the hook returns: model merge and queued actions.
- **Refresh:** type `refresh` re-runs the `onFormRequest` logic. The page shows its existing data at once while that logic re-runs in the background.
- **Save:** type `save` proves ownership from `$$BF_User` and applies the business rules in the guard loop, then writes only the right fields. The universal CRUD is optional but fast and tidy (see data-access-patterns.md). It takes `table` and `object` and updates only the fields present.
- Retrieve returned record data from an `asJSON` calculation (or a related `asJSON` field), and put it on `$$BF_Model` or `$$BF_App`.

```txt
onUtility:
  read options.type from $$BF_Payload
  prove ownership from $$BF_User
  apply business rules in the single-loop guard
  if type is "refresh": show existing data now; re-run the onFormRequest logic
  if type is "save": update only the right fields; retrieve via asJSON
```

## onUtility branching

`onUtility` branches on `options.type`. Read the type from `$$BF_Payload` at `data.hookPackage.options.type`. `options.type` is a conventional branch key; any name works. These rules use only what this skill already documents.

| `options.type` | What the skill documents |
|---|---|
| `save` | Check ownership, then write only the changed fields. The universal CRUD takes `table` and the model slot as `object`, and writes only the fields present. A failed check queues an alert or modal on `$$BF_Actions` |
| `delete` | Repeat the ownership check on delete. A similar script to the universal CRUD handles delete. Exact delete steps beyond that: Not yet documented |
| `refresh` | Re-run the `onFormRequest` logic. The page shows its existing data at once while that logic re-runs in the background |
| `load` | A documented call uses `"type": "load"`. The handler loads authorized rows and sets the returned model |
| Other types | Custom operations such as `calculateTotal` are documented as other `options.type` values. Upload calls use `getSignedURL` or `uploadHandler`. Branch details for a type this skill does not describe: Not yet documented |

Apply the four-part canonical template on each branch: doc block, prove ownership from `$$BF_User`, business rules with the single-loop guard, retrieve data via `asJSON`. The client applies the model merge and queued actions the hook returns.

## Failure responses

One row for each of the 11 FileMaker hooks in use. Only documented failure behaviour is filled. Where the skill does not document how a failure is reported, the cell says "Not yet documented".

| Hook | How a failure is reported |
|---|---|
| `onFormRequest` | An error code fails the load. A `data.code` in the result fails the load. An ownership or plan refuse can queue a modal on `$$BF_Actions` |
| `onUtility` | A failed check queues a modal or alert on `$$BF_Actions`. The script result is not the UI channel. Other user-facing failure text: Not yet documented |
| `onBeforeRegistration` | `model.createUser` false blocks signup; the sign-up page shows "User not authorized to register". A missing hook, error, or other value allows signup |
| `onRegistration` | An error leaves the user in place and stops the thread. Failure does not delete the user |
| `onLogin` (server) | Failures map to error 10157. OAuth login failures map to 10158 |
| `onAuthNotifier` | Not yet documented. Returned actions and model changes are ignored |
| `onApiCall` | For a `.well-known` path the hook does not serve, leave `$contentType` empty so Klai returns 404. Other failure reporting: Not yet documented |
| Message received | Not yet documented. `receive` is awaited but its return value isn't applied; `listen` isn't awaited |
| `onSiteMap` | A missing or malformed hook falls back to the static sitemap |
| `onAppLoad` | Not yet documented |
| `onFormLoad` | Not yet documented |

Server hooks have 20 seconds before Klai treats them as failed. User create allows 30 seconds because it also runs registration. There is no retry after that limit. Since base code v2.1 an HTTP 408 timeout is a warning only.

## Modify an existing hook

- Read the current hook script back before changing it, and read it back again after the edit.
- Read which other scripts and fields call the hook or depend on its result.
- Keep the four-part canonical template: doc block, prove ownership from `$$BF_User`, business rules with the single-loop guard, retrieve data via `asJSON`.
- Keep the `$$BF_*` names as written. Do not take identity from the page model, `$$BF_Query`, or the client payload.
- Where this skill says "Not yet documented", say so and do not guess.
- After a change that affects rendered data, verify through the normal app flow, not only the raw FileMaker output.

## Test a hook on its own (Gate C)

- Test each hook on its own before adding the next. Gate C needs each hook tested on its own.
- In Development, verify a read-only hook request through the preview and inspect the Helper's request and response before testing any writes.
- Open the helper file's utility layout: incoming data on one side, data sent back on the other. If the record never shows up, the hook never reached the server.
- For `onFormRequest`, load the page and confirm the model data appears.
- For `onUtility`, run that one `options.type` alone and confirm the guard loop shows errors as alerts.
- Tick "hooks tested" and Gate C in the run record only after that hook has been tested on its own.

## Tab-change gate

- `onTabChange` is deprecated. Agents can build their own custom check instead.
- `onTabChange` sets `allowTabChange` on `$$BF_State`. False keeps the user on the current tab.
- If client-side validation fails, the deprecated hook does not run.

```txt
Set Variable [ $$BF_State ; JSONSetElement ( $$BF_State ; "allowTabChange" ; True ; JSONBoolean ) ]
Exit Script
```

## Post-login redirect

- `onLogin` runs with `$$BF_User` already set. Queue a path action only when you mean to override the normal destination.

```txt
Set Variable [ $$BF_Actions ; BF_SetAction_Path ( "/home" ) ]
Exit Script
```

## Auth notifier by type

- `onAuthNotifier` switches on `type` (`resendVerifySignup`, `verifySignup`, `sendResetPwd`, `sendMagicLogin`, `resetPwd`, `passwordChange`, `identityChange`). It receives `user` plus `state.host` and `state.subdomain` to build links.
- It ignores returned actions and model changes. Handle `sendMagicLogin` when upgrading an older notifier.

```txt
Set Variable [ $type ; JSONGetElement ( $$BF_Payload ; "data.type" ) ]
If [ $type = "sendResetPwd" ]
  Set Variable [ $merge ; JSONSetElement ( "" ; "link" ; $resetUrl ; JSONString ) ]
End If
Perform Script [ "<notification script>" ; Parameter: JSONSetElement ( "" ;
  [ "to" ; $email ; JSONString ] ; [ "type" ; $type ; JSONString ] ; [ "merge" ; $merge ; JSONObject ] ) ]
```

## Observed but not common

- A start marker (script name and "Start") appended to a log at the top of most hooks; the hook does nothing else with it.
- A hook occasionally writes fields on a layout and commits directly instead of going through the selector CRUD. Rare.
- Not observed: transactions, Freeze Window, offset pagination, cookie handling in hook scripts.
