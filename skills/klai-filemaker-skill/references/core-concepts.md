# Core concepts

## Trace the request

A Klai server hook goes through the environment's configured gateway to the Helper. The Helper transmitter can send it to a receiver in an external FileMaker data source. The business receiver initializes request globals, routes the hook and serializes its outputs. The handler can call an API in the file that owns the records. Data API is one transport. Check whether the environment uses Data API, XML, or a different configured gateway.

1. Record the environment, gateway, Helper file and version, page hook set and common hook set. Check any `options.hookSetName` override.
2. Follow the transmitter’s actual script call and external source to the receiver. Check which common or scoped route wins, the exact wire hook name and any global before or after scripts. Use the [routing checks](hook-patterns.md#resolve-the-handler) to identify the target.
3. Follow the handler's named API calls to the file that owns the records. Read the code that builds the result and the caller that consumes it. Include custom functions, relationships, calculated JSON and stored JSON where they affect that contract.
4. Verify a known read through the normal Development preview when testing is in scope. Inspect the request and response with sensitive values redacted.

See the [public hook overview](https://docs.klai.studio/reference/hooksoverview/) and [setup](setup.md).

## Browser actions and server hooks

`runUtilityHook` is a browser action. It calls the scoped `onUtility` server handler. A rental page might send `{ "action": "runUtilityHook", "options": { "type": "reserveBoat" } }`.

| Setting | Use |
| --- | --- |
| `options.type` | The branch key defined by the handler. Read `data.hookPackage.options.type` in `$$BF_Payload`. Verify any shortcut against the receiver’s initialization. |
| `options.hookSetName` | Override the page hook set when supported by the Helper. Verify site-wide actions route to the intended set. |
| `options.model` or `options.modelFilterKeys` | Send a substitute model or selected keys. The current action guide documents an empty filter as sending no model data. Minimize payloads and verify merge behavior for the active runtime. |
| `options.query` | Override the outgoing query when needed. The default is the current page query. |
| `function` | Prepare the action in JavaScript before it runs. |
| `nonBlocking` | Lets later actions proceed while the request finishes. Its response and failure still need an explicit handling policy. |

Page `$.form.hookSetName` selects the scoped route. A folder name helps navigate the scripts. The configured dispatch establishes what runs. Confirm the integration toggle path with a page schema read before editing it. The current integration guide shows `$.form.onRequest.enabled` for `onFormRequest`. Keep `$.form.sendFullSchema` off unless the handler needs the schema. A public `requestHook` cache option has a separate purpose.

When enabled, `onFormRequest` can return model updates and actions before `onFormLoad` runs. Browser actions such as `onAppLoad`, `onFormLoad` and `onDeployPost` call FileMaker only when they explicitly use a server action. Named actions can live on the page or the app. Verify the lookup behavior when both define the same name.

[Utility action](https://docs.klai.studio/reference/actions-processor/actions_overview/runutilityhook) · [Lifecycle hooks](https://docs.klai.studio/reference/hooksoverview/lifecycle-hooks)

## Request and response globals

| Global | Role |
| --- | --- |
| `$$BF_User` | Trace the receiver assignment to the gateway’s verified identity. Signup can supply a prospective user. Fail a protected operation if the actor cannot be resolved. |
| `$$BF_Model` | Page model, often merged on return. Write only intended keys, and verify what the client replaces or clears. |
| `$$BF_App` | Outbound app model. For `appSync` keys, update and cache the app value. The app value wins if both are returned. |
| `$$BF_State` | Request and response state. Set `state.modelUpdateMode` to `replace` when a supported caller needs a full replacement. |
| `$$BF_Actions` | Outbound JSON action array. Use the Helper's installed builders with verified signatures and assign each returned array. |
| `$$BF_Payload` | Framework envelope. Read inputs from it and write only output paths the receiver and caller explicitly support. |
| `$$BF_Query`, `$$BF_Form`, `$$BF_Pages` | Request context. Verify which values are initialized and returned. Reduced payloads can omit schema. |

Trace every returned key from request initialization through the last writer. A receiver can overlay `data.model` from `$$BF_Model` after the handler edits the payload directly. Use the source that survives serialization. Initialize per-request outputs, especially action arrays and success flags, so a previous request cannot supply the result. A wrapper can `Exit Script [ 1 ]` with an error in the returned envelope. See [hook patterns](hook-patterns.md) and [reference examples](reference-artifacts.md).

## First-party references

Use the Klai MCP `get_guide` where available. For FileMaker contracts start with `assistantGuide_fileMaker`. Use `assistantPrompt_editPage_integration_v7` for integration settings and `assistantPrompt_GUIEditor_actionScripts_v7` for actions. Use `assistantPrompt_globalActionScripts_v7`, `guide_pageSchema_v8`, and `guide_mcpData` for app actions and model behavior.

For feature-specific work load `assistantGuide_Document_handling`, `assistantGuide_realtime_messaging`, `guide_pwaApps`, or `assistantGuide_IndexedDB` as needed. For app creation use `assistantGuide_mcp_create_app`. For schema and JavaScript use `assistantGuide_SITE_SCHEMA_REFERENCE` and `guide_javascript_v8`.

[Common hooks](https://docs.klai.studio/reference/hooksoverview/commonoverview) · [Scoped hooks](https://docs.klai.studio/reference/hooksoverview/hooks) · [App model](https://docs.klai.studio/reference/site-settings/app-model)
