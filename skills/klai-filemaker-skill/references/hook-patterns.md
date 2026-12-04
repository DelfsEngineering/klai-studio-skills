# Hook patterns

The 23 observed hook types and the proven flows built on them. Every hook a run uses must be backed by this file (Gate B). Don't invent hooks; unknown hook names can pass through, but only the names below were observed.

Naming convention: the `$$BF_*` variable names used here are the standard, canonical names for this convention; keep them as written and do not rename or strip them.

## Hook inventory

23 hooks: 14 script-gateway hooks, 7 client lifecycle slots, 2 status probes.

**Script-gateway hooks (14)** all run the single dispatcher script in FileMaker.

| Hook | When it fires | Typical use |
|---|---|---|
| `onFormRequest` | Page load, when enabled on the page. Skipped with query `_onFormRequest=0`. Auth runs first | Fill `$$BF_Model` for the page; refuse the page (ownership, plan). An error code fails the load |
| Field validation | A field with an `fmsHook` validator, debounced 500 ms | Return `validation.error` messages for one field |
| Data fetch | A client data-fetch event on the page | Return `data` for the page |
| `onTabChange` | Wizard tab change, when server validation is on | Allow or block the tab with `allowTabChange` |
| `onUtility` | The `runUtilityHook` action | Page actions: save, delete, refresh, branch on `options.type` |
| `onComplete` | `runOnCompleteHook`, after client validation | Finish a wizard; returned actions run, no actions means go to `/` |
| `onBeforeRegistration` | Before a new user record is created (password signup or new OAuth user) | Allow or block signup with `model.createUser` |
| `onRegistration` | After the user is created and verification sent | Post-signup logic; failure does not delete the user |
| `onLogin` | After a successful login (standard or OAuth) | App flags, role-based actions, redirect override |
| `onAuthNotifier` | Server auth-mail notifier; trusted server only | Send verification, reset and magic-link mail by `type` |
| `onApiCall` | Any method on `/api*`; trusted server only | External callbacks, data endpoints, entry links |
| Message received | Realtime channel `receive` and `listen` modes; trusted server only | React to a channel message |
| `onSiteMap` | `GET /sitemap.xml` | Add dynamic clean URLs to the sitemap |
| AI assistant tool | Assistant or MCP tool calls; trusted server only | Run a named tool; function name is inside the payload |

**Client lifecycle slots (7).** Action arrays on the site, page or component. They call FileMaker only if an action is `runUtilityHook`.

| Hook | When it fires | Typical use |
|---|---|---|
| `onAppLoad` | After the site loads (skipped with `_onAppLoad=0`) | App-wide start-up actions |
| `onFormLoad` | After the page load applies returned actions; also on hydration | Auth actions such as `authVerify` or token login; start-up utility call |
| `onLogin` (client slot) | After login success | Browser-side UI or state work; separate from the server `onLogin` |
| `onBeforeMount` | Just before a custom component renders | Prepare the component |
| `onMount` | After the before-mount slot finishes | Start the component |
| `onUpdated` / `onBeforeDestroy` / `onDestroyed` | Component update and removal | Component clean-up |

The research counts seven slots but groups the last three in one row. Which exact seven: Not yet documented. Public docs also list `onDeployPost` (after a completed deployment) as an app-wide lifecycle hook.

**Status probes (2).** Diagnostics that run the dispatcher through the Data API.

| Hook | When it fires | Typical use |
|---|---|---|
| End-to-end probe | A diagnostics status check | Pass or fail evidence: HTTP code and script error |
| Helper-to-business connection probe | A status check of helper-to-business connectivity | Confirm the two files can reach each other |

**Behaviour notes**
- No logout hook. Logout signs out, then the current action continues.
- Registration is two hooks with different policies: only `createUser === false` blocks signup (a missing hook, error or other value allows it); a failed `onRegistration` does not roll back the user.
- `onLogin` redirect order: a returned path action, then the `?redirect` query, then `/`. Only return a path to override.
- The login hook is separate from the client `onLogin` named action; don't assume an order between them.
- No script-call retry after the 20-second limit; user create allows 30 seconds because it also runs registration.
- Not yet documented: FileMaker script names inside each hook-set folder, and custom hook names deployed in a given environment.

## Hook-to-utility-to-CRUD flow

- A hook such as `onFormRequest` or `onLogin` is the entry point. It hands off to a utility script instead of doing the work.
- **Refresh:** type `refresh` calls the `onFormRequest` logic. The page shows its existing data at once while the hook re-runs in the background.
- **Save:** type `save` jumps to a utility script in a helper script folder. It validates ownership and access (not JSON schema), then calls the universal CRUD to update only the right fields.
- The universal CRUD is optional but fast and tidy (see data-access-patterns.md).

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
