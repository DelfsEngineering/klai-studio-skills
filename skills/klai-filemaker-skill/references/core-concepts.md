# Core concepts

How a request travels from the Klai Studio front end to FileMaker and what comes back. Read this before any build step.

## Hook path: front end to FileMaker

- `runUtilityHook` is a browser-side action, not a FileMaker hook. The browser packages a payload; the server-side `onUtility` script in the page's hook set runs in FileMaker.
- FileMaker can return `model`, `app`, `actions`, and `pages` / `form` updates. Returned actions are inserted back into the active action thread.
- Two meanings of "hook". **Server hooks**: Klai calls your FileMaker script. **Lifecycle hooks** (`onAppLoad`, `onFormLoad`): client-side named actions that call FileMaker only if one of their actions is `runUtilityHook`. Component lifecycle names (`onBeforeMount`, `onMount`, `onUpdated`, `onBeforeDestroy`, `onDestroyed`) are events, not FileMaker hooks.
- Script, form, user and authentication calls have a 20-second client timeout before Klai treats the hook as failed (user create: 30 s). Since base code v2.1 an HTTP 408 timeout is a warning only.
- Common hook sets hold app-wide hooks (login, registration, auth notices, API callback). Scoped hook sets hold page hooks (`onUtility`, `onFormRequest`). `onTabChange` and `onComplete` are deprecated wizard hooks.
- The client never calls a per-hook FileMaker script by name. Every hook goes to one dispatcher script; the helper file then routes to the script for that hook and hook set. The server adds the verified user and request context first, so identity comes from the server, not the client payload.
- Page load order: `onFormRequest` (server, only when enabled on the page) runs first; its returned actions are queued before `onFormLoad` (client), which runs after the page load applies those result actions.

### Trace a multi-file route

Klai Studio sends the server hook through the FileMaker Data API to the environment's Helper file. The Helper's transmitter can route different apps to receivers in different external FileMaker data sources. The receiver dispatches to the common or scoped hook handler. That handler can use existing FileMaker relationships or script calls to reach the file that owns the business records. The hook result returns to Klai Studio.

1. Confirm the Klai Studio environment and its configured Helper file. Identify the page's scoped hook set, the environment's common hook set, and any applicable `options.hookSetName` override.
2. In the Helper's transmitter, find the branch for the app you are wiring. Follow the `Perform Script` step to its external data source and receiver script. Confirm that the data source resolves to the intended FileMaker file.
3. In the receiver, follow the applicable common or scoped dispatch to the handler. If it reaches another file, identify that file and which file owns the data. Confirm the request values the handler expects and the model or actions it returns.
4. Ask the user for any missing routing details before wiring the page. In Development, verify a read-only hook request through the preview and inspect the Helper's request and response before testing any writes.

For example, a billing page sends `runUtilityHook` with `options.type` set to `load` and uses the `invoices` scoped hook set. The Helper's branch for that app calls the receiver in an external data source named `InvoiceDemo`. The receiver dispatches to `invoices/onUtility`, which loads authorized invoice rows and sets the returned model. These are example names. Confirm the actual route in the target environment.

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
- Per the action-scripts guide, `modelFilterKeys: []` sends no model data.
- Typical calls: save with `modelFilterKeys: ["invoice", "lineItems"]`; load with `"function": "action.options.recordId = model.selectedId"` and `"type": "load"`; custom operations such as `"type": "calculateTotal"`. `function` runs before the action and sees `action`, `model` and `app`.
- `requestHook` in public docs means "don't reuse the cached form-definition shortcut". It is not `onFormRequest`; don't treat them as the same switch.
- Using `options.model` or `modelFilterKeys` marks the request for merge behaviour on return.
- Named actions live on the page (`$.form.namedActions`) or site-wide (`$.content.namedActions`). Page level is checked first, then site-wide.
- `runOnCompleteHook` runs the completion flow and waits. On wizard pages the deprecated server hook is `onComplete`. If `wizardOnComplete_actions` is set, those client actions run instead; call a utility hook yourself for server work.

## Hook set name

- `$.form.hookSetName` (the Scoped Hook Set Name on the page Integration tab) is a string naming the FileMaker script folder that holds `onUtility` and, when enabled, `onFormRequest`. `"none"` means no scoped hooks.
- Use a short name for the page workflow, such as `invoices`. Common hook sets use a short app-oriented name.
- Names must stay in sync. If you rename the set in Klai, rename the FileMaker folder and update any `options.hookSetName` overrides. A mismatch means `runUtilityHook` has nowhere to land.
- "Enable onFormRequest Hook" on the Integration tab turns on the server hook that runs before each page load so FileMaker can fill the model. Turn it on for pages whose data comes from FileMaker.
- `$.form.sendFullSchema` is the full-schema switch. Leave it off by default.
- The integration guide maps the onFormRequest switch to `$.form.onRequest.enabled` and tells you to confirm that path with a schema read before editing it.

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
- `$$BF_Hook` is not in the official globals table. Read the hook package from `$$BF_Payload`; the document-handling guide's `$$BF_Hook` (`options.files`) works only where your helper defines that alias.
- Exit result: deliver responses through `$$BF_Model`, `$$BF_App` and `$$BF_Actions`, not the exit result. Examples exit with text (the thin wrapper exits `1`) or JSON (the signing script); for uploads, return the `files` array in both `$$BF_Model` and the exit result.
- Use FileMaker hooks for authoritative server behaviour, not frontend layout structure. After a hook change that affects rendered data, verify through the normal app flow, not only the raw FileMaker output.
- If you cannot see the FileMaker scripts, write a handoff contract (inputs, outputs, errors); don't invent script steps.
- Behaviour can live outside the visible hook handlers: inspect hook scripts, helper scripts, custom functions, `asJSON*` fields, relationships, stored JSON and the helper file.

## Sources and guides

Public docs (docs.klai.studio): [hooks overview](https://docs.klai.studio/reference/hooksoverview/), [common hooks](https://docs.klai.studio/reference/hooksoverview/commonoverview), [scoped hooks](https://docs.klai.studio/reference/hooksoverview/hooks), [lifecycle hooks](https://docs.klai.studio/reference/hooksoverview/lifecycle-hooks), [API callback](https://docs.klai.studio/reference/hooksoverview/callback), [well-known files](https://docs.klai.studio/reference/hooksoverview/well-known), [reducing payload size](https://docs.klai.studio/reference/hooksoverview/env_vars), [runUtilityHook](https://docs.klai.studio/reference/actions-processor/actions_overview/runutilityhook), [runOnCompleteHook](https://docs.klai.studio/reference/actions-processor/actions_overview/runoncompletehook), [install the helper file](https://docs.klai.studio/getting-started/ide-quick-tour/setup/install-bf-helper-file), [update the helper file](https://docs.klai.studio/reference/support-and-maintenance/updating-the-helper-file), [error codes](https://docs.klai.studio/reference/bf-error-codes), [password sign-in](https://docs.klai.studio/reference/authentication/basic-auth), [OAuth](https://docs.klai.studio/reference/authentication/oauth), [app model](https://docs.klai.studio/reference/site-settings/app-model), [page data flow](https://docs.klai.studio/getting-started/ide-quick-tour/first-app/page-data-flow).

Klai Studio MCP guides (fetch with `get_guide` and the exact id). Hook path: `assistantPrompt_GUIEditor_actionScripts_v7` (named actions, runUtilityHook), `assistantPrompt_globalActionScripts_v7` (site-wide named actions), `assistantPrompt_editPage_integration_v7` (hook set name, onFormRequest, full schema), `assistantGuide_Document_handling` (uploads), `guide_mcpData` and `guide_pageSchema_v8` (model and app sync), `assistantGuide_fileMaker` (FileMaker hook contract; the first stop for server work). Also: `assistantGuide_mcp_create_app` (creating an app, helper file, hook set), `guide_dataModelsApp_v8` and `guide_dataModelsPage_v8` (data models), `assistantGuide_realtime_messaging` (channels), `guide_pwaApps` and `assistantGuide_IndexedDB` (offline, local storage), `assistantGuide_CreateData` (sample data), `assistantGuide_appPlanning` (multi-step builds), `guide_javascript_v8` (function strings), `assistantGuide_SITE_SCHEMA_REFERENCE` (site schema).

Home-screen splash images: read `references/pwa-splash-compat.md` after `guide_pwaApps`.
