# Set up a Klai app in FileMaker

Work in Development. Match the app and environment to the hosted Helper, business file and intended page. Trace the existing transmitter target, common set and page settings to establish which app owns each folder. Inspect what exists and start with the first missing piece.

| Scope | Setup |
| --- | --- |
| Business file | Install the required custom functions once. Verify versions before replacing any. |
| App | Generate one complete folder per app, including the common set and first scoped set. Apps sharing a file have separate folders and routes. |
| Page or workflow | Reuse the app’s common set. Add a scoped set only when needed. Check computed names for collisions across the file. |

On a repeat run, leave matching components alone. If the integration is partial, compare it with the correct generator output and preserve app edits. Resolve ambiguous ownership before changing a shared route.

## Install the Helper and dependencies

For a new deployment, download the Helper from Klai Studio Help > Downloads. Set native admin credentials and host the file on FileMaker Server. Match its name in the Klai environment and check server connectivity. Inspect Manage Custom Functions in the business file. Use the Helper’s Integration tab to copy missing functions.

## Connect an app

1. Use the deployed Helper’s **complete integration** generator. Supply the common and first scoped names. Reference archives can differ from what the generator emits. Paste the generated folder into the business file’s Script Workspace or use a verified equivalent transfer. Do not generate the first scope twice.
2. Preserve the generated receiver, dispatch, initialization, common and lifecycle hooks, cleanup and response handling. Keep the template’s enabled and disabled steps, even for a demo. Put custom logic in the intended handler or a business script it calls. Keep default responses unless the task calls for a change.
3. Configure the dedicated integration account in the Helper and protected files. Limit record, layout and script access. Check gateway privileges where needed, such as `fmrest` for Data API or `fmxml` for XML. Enter credentials in FileMaker Pro and Klai’s Credentials tab. Developer access is separate. For app authentication, verify the user layout, account fields and OAuth mapping.
4. Set the app’s common hook set and read it back. Route the app or domain through the Helper transmitter’s standard branch to the generated receiver. Verify the external file reference, receiver target and cross-file access. Common requests may have no page scope. A page or action filter here can block callbacks and lifecycle hooks. Preserve access controls and enforce allowed operations in the app’s designated hooks.

For an automated transfer, take the steps from the matching template, substitute app and scope names, and rebind references in the destination file. Identify the transfer method. If the template cannot be transferred faithfully, give the precise native paste step and mark the scaffold incomplete.

## Add a page or workflow

Check for an existing scope before generating another. For a new scope, use the Helper’s scoped generator with the existing app’s common set. Add only the required handlers to an existing scope. Match the page setting to the [receiver’s route](hook-patterns.md#resolve-the-handler). Confirm whether it needs a branch, a named dispatcher or a named handler. Enable `onFormRequest` only where needed and verify the saved setting.

## Verify two outcomes

- **Scaffold.** Read back folders, functions and script bodies. Compare step order, enabled states, calculations, branches and resolved targets with the generator output after substitutions. Record intentional edits, omissions and anything unverified.
- **Requests.** Run Klai System Diagnostics. Test the scoped page action and a supported common request independently. For a configured [API callback](https://docs.klai.studio/reference/hooksoverview/callback), check the intended method, path, status and body, including bare `/api` when supported. Match each request to its Helper entry, effective names, handler and final response. Verify a fresh authorized read before testing writes.

Keep each result separate. If a route is unavailable, record why it remains untested. Preserve public exposure and response defaults when testing.

## Optional Genie workflow

For teams using Genie, the Klai generator is available in Script Workspace and through supported versions of Genie MCP. Check that Klai integration is enabled. For MCP, bind the current file and session, then validate `klai_hookset` as the only operation in `fm_stage` with `kind: "script_folders"` and `action: "validate"`.

| Install mode | Purpose |
| --- | --- |
| `app_setup` | Generate the app scaffold and add any missing functions. Inspect the proposed changes first. |
| `hookset` | Add a scoped folder to an existing app. |
| `hooks` | Extend a scoped folder. Verify dispatch for each added handler. |

Check Auto apply before using `stage`, which can write immediately. If the function inventory is unavailable or the install stops partway, inspect what exists before retrying. Verify the Helper route, page settings and browser result separately.

## Helper upgrades

Before switching an environment, back up the current Helper and record its routes, functions and integrations. Stage the new copy, plan user import and field mapping with the appropriate auto-enter settings, and verify account and external source links. Test the same Development route through the new Helper before switching. Keep the previous route and state available for rollback. Verify the caller and business result after the switch.

[Klai Helper install](https://docs.klai.studio/getting-started/ide-quick-tour/setup/install-bf-helper-file) · [Claris extended privileges](https://help.claris.com/en/pro-help/content/extended-privileges.html) · [Route tracing](core-concepts.md)
