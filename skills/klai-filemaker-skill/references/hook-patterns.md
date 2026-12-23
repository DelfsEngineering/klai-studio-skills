# Hook patterns

The 23 observed hook types and the proven flows built on them. Every hook a run uses must be backed by this file (Gate B). Don't invent hooks; unknown hook names can pass through, but only the names below were observed.

Naming convention: the `$$BF_*` variable names used here are the standard, canonical names for this convention; keep them as written and do not rename or strip them.

## Hook inventory

23 hooks: 14 script-gateway hooks, 7 client lifecycle slots, 2 status probes.

**Script-gateway hooks (14)** all run the single dispatcher script in FileMaker.

| Hook | When it fires | Typical use |
|---|---|---|
| `onFormRequest` | Page load, when enabled on the page. Skipped with query `_onFormRequest=0`; server-rendered page fetches don't set that skip. Auth runs first | Fill `$$BF_Model` for the page; refuse the page (ownership, plan). An error code fails the load |
| Field validation | A field with an `fmsHook` validator, debounced 500 ms | Return `validation.error` messages for one field |
| Data fetch | A client data-fetch event on the page | Return `data` for the page |
| `onTabChange` | Wizard tab change, when server validation is on | Allow or block the tab with `allowTabChange` |
| `onUtility` | The `runUtilityHook` action | Page actions: save, delete, refresh, branch on `options.type` |
| `onComplete` | `runOnCompleteHook`, after client validation | Finish a wizard; returned actions run, no actions means go to `/` |
| `onBeforeRegistration` | Before a new user record is created (password signup or new OAuth user). Returning sign-ins and internal creates skip it | Allow or block signup with `model.createUser` |
| `onRegistration` | After the user is created and verification sent | Post-signup logic; failure does not delete the user |
| `onLogin` | After a successful login (standard or OAuth) | App flags, role-based actions, redirect override |
| `onAuthNotifier` | Server auth-mail notifier; trusted server only | Send verification, reset and magic-link mail by `type` |
| `onApiCall` | Any method on `/api*`; trusted server only | External callbacks, data endpoints, entry links |
| Message received | Realtime channel `receive` and `listen` modes; trusted server only | React to a channel message |
| `onSiteMap` | `GET /sitemap.xml` | Add dynamic clean URLs to the sitemap |
| AI assistant tool | Assistant or MCP tool calls; trusted server only. Semantic search doesn't use this hook | Run a named tool; function name is inside the payload |

**Client lifecycle slots (doc count 7; see the note below the table).** Action arrays on the site, page or component. They call FileMaker only if an action is `runUtilityHook`.

| Hook | When it fires | Typical use |
|---|---|---|
| `onAppLoad` | After the site loads (skipped with `_onAppLoad=0`) | App-wide start-up actions |
| `onFormLoad` | After the page load applies returned actions; also on hydration | Auth actions such as `authVerify` or token login; start-up utility call |
| `onLogin` (client slot) | After login success | Browser-side UI or state work; separate from the server `onLogin` |
| `onBeforeMount` | Just before a custom component renders | Prepare the component |
| `onMount` | After the before-mount slot finishes | Start the component |
| `onUpdated` / `onBeforeDestroy` / `onDestroyed` | Component update and removal | Component clean-up |

The doc's lists name 8 slots: `onAppLoad`, `onDeployPost`, `onFormLoad`, `onBeforeMount`, `onMount`, `onUpdated`, `onBeforeDestroy`, `onDestroyed` (the public lifecycle list). The observed table has the client `onLogin` slot in place of `onDeployPost`. The doc's count of 7 doesn't match either of its own lists.

**Status probes (2).** Diagnostics that run the dispatcher through the Data API.

| Hook | When it fires | Typical use |
|---|---|---|
| End-to-end probe | A diagnostics status check; runs only when the gateway is the FileMaker Data API; 15 s default timeout | Pass or fail evidence: HTTP code and script error |
| Helper-to-business connection probe | A status check of helper-to-business connectivity; FileMaker Data API gateway only | Confirm the two files can reach each other |

**Behaviour notes**
- No logout hook. Logout signs out, then the current action continues.
- Registration is two hooks with different policies: only `createUser === false` blocks signup (a missing hook, error or other value allows it); a failed `onRegistration` does not roll back the user.
- `onLogin` redirect order: a returned path action, then the `?redirect` query, then `/`. Only return a path to override.
- The login hook is separate from the client `onLogin` named action; don't assume an order between them.
- No script-call retry after the 20-second limit; user create allows 30 seconds because it also runs registration.
- Gateway classes: anonymous-safe hooks; hooks that need a signed-in user (including login); hooks only the server may call (auth notifier, message received, AI assistant tool, API callback). Unknown hook names are allowed with a warning, so no list of custom names exists.
- Each hook set is a script folder: scoped sets hold `onUtility` and, when enabled, `onFormRequest`; the helper file resolves the folder from `hookSetName` and the common hook-set name. Script names beyond that: Not yet documented.

## Hook details by type

- **`onFormRequest`:** fires after auth and cache hooks when enabled. A `data.code` in the result fails the load. The client won't serve its cached copy when the hook is on. Returned actions queue before `onFormLoad`.
- **`onLogin`:** server hook after authentication, with only `{ query }` in the payload; identity comes from the session. It can load flags, return role-based actions, or override the destination. Failures map to error 10157 (OAuth: 10158). The client `onLogin` named action (`site.content.namedActions.onLogin`) is separate; use the server hook for FileMaker logic and the named action for browser work.
- **`onBeforeRegistration`:** `model.createUser` true allows, false blocks (the sign-up page shows "User not authorized to register"). A missing hook allows signup. For a new OAuth user read `email`, `nameFirst`, `nameLast` from `$$BF_User` (registration input, not yet a signed-in user). It is separate from the helper file's "Auto Enable User Accounts", which only decides whether a new user can sign in.
- **`onRegistration`:** runs in the same sign-up request, so a long script delays the response (the browser allows 30 seconds). Payload: `data.user` (the new record; the helper replaces it with the users table's `asJSON`), `data.model` (sign-up page model without passwords), `data.form`, `data.pages`, `data.query`. Returned actions join the sign-up thread; none means the browser goes to the dashboard. An error leaves the user in place and stops the thread.
- **`onAuthNotifier`:** the verification mail sent at registration also carries `data.model`; later resends, resets and magic links don't.
- **`onApiCall`:** the endpoint is `/api*`; GET, POST, PUT, PATCH and DELETE; text, JSON and XML bodies. Structure a multi-endpoint API as a versioned dispatcher script that parses the endpoint and calls one script per endpoint; each endpoint gathers data and formats the response rather than holding business logic, and logs at its head. Rough capacity: about 20 concurrent calls or 1800 calls a minute, depending on the server. The envelope is in reference-artifacts.md.
- **`onSiteMap`:** return `response.urls`, each with `loc` (must start with `/`) and optional `lastmod`. A missing or malformed hook falls back to the static sitemap; the result is cached for an hour.
- **Field validation:** set `validation.error` to pass messages back; `$validation` holds `value`, `field`, `model` and `error`; `$actions` can inject workflow changes. An error code alerts and returns false.
- **`onComplete`:** wizard pages only. If `wizardOnComplete_actions` is set, those client actions replace the hook.
- **Message received:** `receive` is awaited but its return value isn't applied; `listen` isn't awaited. Authenticated join, leave and send go through helper scripts.
- **AI assistant tool:** the function name is inside the payload, not the script name. `nonBlocking: true` returns to the model at once.
- **`onDeployPost`:** payload carries `source`, `reason`, `deployedAt`, `version`, `note`, `idEnvironment`, `idApp`. Without a handler the client shows a refresh banner.

## Canonical hook template

Use this shape for every hook type in the inventory above. Fill each part from that type's inventory row and its details. These are typical patterns, not mandates. Keep the `$$BF_*` names as written.

### Trigger

- Confirm which of the 23 types is firing, and that this run is supposed to handle it.
- **Script-gateway hooks:** Klai calls the single dispatcher. The helper routes to the script for that hook and hook set. The client never calls a per-hook FileMaker script by name. Common sets hold app-wide hooks; scoped sets hold page hooks. Honour documented skip switches and enable flags for that type (`_onFormRequest=0`, "Enable onFormRequest Hook", and the same idea for any other type that documents a skip or enable).
- **Client lifecycle slots:** the trigger is the named-action array on the site, page or component. FileMaker runs only if one of those actions is `runUtilityHook`. `runUtilityHook` is a browser-side action, not a FileMaker hook. The server-side script that then runs is `onUtility` in the page's hook set, unless `options.hookSetName` overrides it.
- **Status probes:** diagnostics run the dispatcher through the Data API. They prove the path. Do not hang business work on a probe.
- Page load order stays as documented: server `onFormRequest` (when enabled) runs first; its returned actions queue before client `onFormLoad`.

### Guard clauses

Stop before the work when a required check fails. Use the guard loop in data-access-patterns.md: queue the UI message on `$$BF_Actions` when that hook type returns actions, then exit.

- Confirm the gateway class for this type: anonymous-safe, signed-in user required, or server-only. Do not treat a server-only hook as a browser call.
- When the type needs a user, read identity from `$$BF_User`. The server attaches the verified user. Do not take identity from the client payload, the page model, or a query value the browser can edit.
- Require the inputs this type needs (record id, field value, `options.type`, endpoint, and so on). A missing required input is a failed guard, not a guess.
- Before reading or writing a business record, apply the ownership checks in data-access-patterns.md. A page-load check does not cover a later write.
- Keep the script inside the documented timeout for that call (20 seconds for most hooks; 30 seconds for user create). There is no retry after the limit.
- If you cannot see the FileMaker scripts, write the handoff contract (inputs, outputs, errors). Do not invent script steps.

### Utility hook call

- **Lifecycle slot that needs FileMaker:** queue `runUtilityHook` with the `options` the server hook expects. Put browser-only work in the action array and leave FileMaker out of it. Site-wide named actions that must land on a scoped set pass `options.hookSetName`.
- **Script-gateway hook:** keep the handler thin. Read the payload, then `Perform Script` the utility that does the work. `onFormRequest` loads the model. `onUtility` reads `options.type` from `$$BF_Payload` (`data.hookPackage.options.type`) and hands off. Other gateway types hand off the same way after their guards.
- Pass only the model keys the utility needs (`modelFilterKeys` on the browser call). Leave full schema off unless the script needs page or schema context.
- The utility does the read, write, or domain check. The hook does not become a second copy of that work. CRUD, when used, is called from the utility (see the hook-to-utility-to-CRUD flow below).

### Response

Return only what this hook type documents. The client applies that result.

- **Script-gateway hooks:** deliver data and UI through `$$BF_Model`, `$$BF_App` and `$$BF_Actions`, not through the exit result, except where a type documents otherwise (uploads return `files` on the model and in the exit result; the API callback uses its own envelope). Prefer changing `$$BF_Model` key by key so client-only keys survive. Merge is the default.
- Queue UI work with the helper `BF_SetAction...` functions. The script result is not the UI channel.
- **Lifecycle slots:** the action array is the response. If a `runUtilityHook` ran, returned model, app and actions join that same thread. `nonBlocking` lets later actions continue; the utility call itself still finishes first.
- **Status probes:** return pass or fail evidence only.
- Match the type's documented return: for example `validation.error`, `allowTabChange`, `model.createUser`, `response.urls`, or no returned actions on `onComplete` meaning go to `/`. After a change that affects rendered data, verify through the normal app flow, not only the raw FileMaker output.

```txt
on hook:
  confirm the trigger (type, hook set, enable or skip)
  guard: gateway class, verified user when required, required inputs, ownership
  if this is a lifecycle slot and FileMaker is needed:
    queue runUtilityHook with the options the server hook expects
  if this is a script-gateway hook:
    Perform Script [ "<utility script>" ]
  write the documented response for this type
  Exit Script
```

## Hook-to-utility-to-CRUD flow

These are typical patterns, not mandates.

- A hook such as `onFormRequest` or `onLogin` is the entry point. It hands off to a utility script instead of doing the work.
- **Refresh:** type `refresh` calls the `onFormRequest` logic. The page shows its existing data at once while the hook re-runs in the background.
- **Save:** type `save` jumps to a utility script in a helper script folder. It validates ownership and access (not JSON schema), then calls the universal CRUD to update only the right fields.
- The universal CRUD is optional but fast and tidy (see data-access-patterns.md).
- End to end: a button runs `runUtilityHook` with `type: "save"` and the `modelFilterKeys` it needs. Klai attaches the verified user and sends it to the dispatcher, which routes to `onUtility` in the page's hook set. `onUtility` reads the type, branches, and jumps to the utility script. The utility script validates ownership and access, then calls `<CRUD script>` with `table` and `object` to update only the appropriate fields. The client applies whatever the hook returns: model merge and queued actions.

```txt
on hook:
  if type is "refresh": show existing data now; re-run the onFormRequest logic
  if type is "save":
    jump to <utility script> in <helper folder>
    validate ownership and access
    call <CRUD script> to update only the right fields
```

## Tab-change gate

- `onTabChange` sets `allowTabChange` on `$$BF_State`. False keeps the user on the current tab.
- If client-side validation fails, the server hook does not run.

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
