# Core concepts

How a request travels from the Klai Studio front end to FileMaker and what comes back. Read this before any build step.

## Hook path: front end to FileMaker

- `runUtilityHook` is a browser-side action, not a FileMaker hook. The browser packages a payload; the server-side `onUtility` script in the page's hook set runs in FileMaker.
- FileMaker can return `model`, `app`, `actions`, and `pages` / `form` updates. Returned actions are inserted back into the active action thread.
- Two meanings of "hook". **Server hooks**: Klai calls your FileMaker script. **Lifecycle hooks** (`onAppLoad`, `onFormLoad`, component hooks): client-side named actions that call FileMaker only if one of their actions is `runUtilityHook`.
- A server hook has 20 seconds before Klai treats it as failed.
- Common hook sets hold app-wide hooks (login, registration, auth notices, API callback). Scoped hook sets hold page hooks (`onUtility`, `onFormRequest`, wizard hooks, field validation).
- The client never calls a per-hook FileMaker script by name. Every hook goes to one dispatcher script; the helper file then routes to the script for that hook and hook set. The server adds the verified user and request context first, so identity comes from the server, not the client payload.
- Page load order: `onFormRequest` (server, only when enabled on the page) runs first; its returned actions are queued before `onFormLoad` (client), which runs just before render.

## runUtilityHook

| Key | Role |
|---|---|
| `action` | Must be `"runUtilityHook"` |
| `options` | Copied into the `hookPackage` FileMaker receives |
| `options.type` | Conventional branch key (any name works) |
| `options.hookSetName` | Optional override of the page's hook set; needed for site-wide named actions. Needs helper file above 0.1.2 |
| `options.model` | Optional custom outgoing model; replaces the page model for this call |
| `options.modelFilterKeys` | Optional list of model keys to keep (Lodash `pick`) |
| `options.query` | Optional query override; default is the current page query |
| `function` | Optional JavaScript run just before the action, often used to set `options.*` |
| `nonBlocking` | If `true`, later steps do not wait for this step. The utility call itself still finishes first |

- Basic call: `{ "action": "runUtilityHook", "options": { "type": "save" } }`.
- Sent by default: the page model plus every `options.*` value. Without "Send full schema in utility hooks", the client trims page and schema structures and keeps a light `form` object with `hookSetName`. Turn full schema on only if the script needs page or schema context.
- `modelFilterKeys: []` is said to send no model data; Not yet documented in the public payload docs, so confirm before relying on it.
- Using `options.model` or `modelFilterKeys` marks the request for merge behaviour on return.
- Named actions live on the page (`$.form.namedActions`) or site-wide (`$.content.namedActions`). Page level is checked first, then site-wide.
- `runOnCompleteHook` runs the completion flow and waits. On wizard pages the server hook is `onComplete`. If `wizardOnComplete_actions` is set, those client actions run instead; call a utility hook yourself for server work.

## Hook set name

- `$.form.hookSetName` (the Scoped Hook Set Name on the page Integration tab) is a string naming the FileMaker script folder that holds `onUtility` and, when enabled, `onFormRequest`. `"none"` means no scoped hooks.
- Use a short name for the page workflow, such as `invoices`. Common hook sets use a short app-oriented name.
- Names must stay in sync. If you rename the set in Klai, rename the FileMaker folder and update any `options.hookSetName` overrides. A mismatch means `runUtilityHook` has nowhere to land.
- "Enable onFormRequest Hook" on the Integration tab turns on the server hook that runs before each page load so FileMaker can fill the model. Turn it on for pages whose data comes from FileMaker.
- `$.form.sendFullSchema` is the full-schema switch. Leave it off by default.
- Exact schema path for the onFormRequest switch: Not yet documented; confirm it before editing.

## Hook and model variables back into FileMaker

| Variable | Direction | Role |
|---|---|---|
| `$$BF_Model` | In and out | Page data model. Read it; write keys back with `JSONSetElement`. Merged into the client model by default |
| `$$BF_App` | Out only | Keys are merged into the app model. The live app model is not readable here |
| `$$BF_State` | In and out | Browser state. Set `state.modelUpdateMode` here |
| `$$BF_Payload` | In | Whole incoming payload including `hookPackage`. Mostly overwritten at the end, so don't rely on edits |
| `$$BF_Actions` | Out | JSON array of browser actions, queued and run in order |
| `$$BF_User` | In | Authenticated user object |
| `$$BF_Query` | In | URL query parameters |
| `$$BF_Cookie` | In | Browser cookies (helper above v1.2) |
| `$$BF_Form` | In | Current page schema; may be missing with reduced payload |

- Read the call type: `JSONGetElement ( $$BF_Payload ; "data.hookPackage.options.type" )`. Other options sit under the same path.
- Prefer changing `$$BF_Model` key by key over replacing it, so client-only keys survive.
- Merge is the default (`Object.assign`). To replace the whole model, set `state.modelUpdateMode` to `"replace"`. To clear a key under merge, return it as `null`, `""` or `[]`; an omitted key stays as it is.
- Sync with app (`modelCaches[].appSync: true`): `model.key` and `app.key` hold one value. Write it to `$$BF_App`. If both are returned, `$$BF_App` wins. Cache it on the app only, never also in page-level storage.
- Queue UI work with `$$BF_Actions`. The helper's `BF_SetAction...` functions each read the current array, append one action and return it; set `$$BF_Actions` to the return value after each call. Never merge with `List()`. Function names vary by helper file (some have a `_G` variant).
- Never put credentials in these variables.
- Not yet documented: whether `$$BF_Hook` is a helper alias for the hook package, and which exit-result shape `onUtility` requires beyond the variables above.
