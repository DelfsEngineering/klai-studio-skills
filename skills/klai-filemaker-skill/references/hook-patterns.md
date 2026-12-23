# Hook patterns

Choose a route by its documented caller, exact dispatch name, and installed Helper and base-code support.

## Resolve the handler

Trace the actual receiver in the target business file. Several apps can share that file.

| Receiver behavior | Check before adding a route |
| --- | --- |
| Explicit branches | Follow the first matching condition to its script reference. Check shared handlers, disabled steps and duplicate branches. |
| Dispatcher by name | Resolve the effective hook set, construct the exact dispatcher name using the installed expression, then follow its hook-name branch. |
| Handler by name | Evaluate the installed naming rule with the intended inputs. Confirm whether it calls the handler directly. |

Check the page set, action override and common fallback in execution order. Compare computed names literally, including spaces. For dynamic calls, restrict permitted hook and set combinations on the server. Reject unrecognized targets before dispatch. Verify the handler’s own operation and access checks. A hook set name never proves authorization.

Preserve computed script names and framework globals such as `$$BF_Model`. Apply project naming rules to the reusable API behind the handler. Before renaming a directly referenced script, check for other callers and by-name lookups.

Inspect global setup, cleanup and any receiver commit. An alert or redirect alone does not stop later steps. Ensure a denial stops the operation.

## Server routes

| Route | Input and expected outcome |
| --- | --- |
| `onFormRequest` | Enabled page-load request. Check access and return the authorized model projection and queued actions. Verify whether the target receiver recognizes `data.code` for a failed load. |
| `onUtility` | A scoped `runUtilityHook` action. Route explicit `options.type` values. For writes require a successful call, a valid API result confirming commit and a successful envelope before showing Saved. See [write outcomes](reference-artifacts.md#thin-utility-hook). |
| `onBeforeRegistration` | Prospective registration context for the supported password or new OAuth flow. Return JSON boolean `false` in `model.createUser` to deny eligibility. A missing hook allows signup. A generic API error or non-boolean is insufficient as a veto. Verify missing, failed and malformed eligibility checks on the target gateway before relying on this route for invite-only signup. |
| `onRegistration` | Runs after user creation. Read the newly created user from the route’s `data.user` when supplied. Where supported, returned actions join the signup flow. Treat account creation, app profile and other side effects as separate outcomes. Recover or retry those safely when the account already exists. |
| `onLogin` | Authenticated context after sign-in. Return permitted model changes or a path action where supported. Check login errors and redirect precedence for the deployed flow. Browser `onLogin` is a separate named action. |
| `onAuthNotifier` | Trusted server notification with an event type and identity inputs. Dispatch supported types, handle the delivery result and log the safe outcome. Returned browser actions are ignored. Verify event names and fields before adding a type. |
| `onApiCall` | HTTP request to `/api*` or a supported `.well-known` route. Authenticate and authorize the external caller according to the endpoint, or limit an intentionally public endpoint to public data. Use the [HTTP response contract](reference-artifacts.md#http-callback-response). An unmatched `.well-known` path routed here should yield an empty 404. |
| Realtime receive/listen | Verify the exact FileMaker dispatch name against the installed Helper. In `receive` the server handles the message first and can explicitly publish an approved result. In `listen` browsers can receive the message while FileMaker handles its copy. |
| `onSiteMap` | Public sitemap request. Return only public URLs using the documented `response.urls` shape. Verify fallback behavior and cache on the target gateway. |

For a new OAuth user, names such as `nameFirst` and `nameLast` can be empty. Read them and `email` from the prospective `$$BF_User` when provided. Account creation and the Helper's account enablement setting are separate controls.

[Public common hooks](https://docs.klai.studio/reference/hooksoverview/commonoverview) · [Scoped hooks](https://docs.klai.studio/reference/hooksoverview/hooks) · [Callback reference](https://docs.klai.studio/reference/hooksoverview/callback)

## Browser actions and service routes

- `onAppLoad` and `onFormLoad` are browser lifecycle actions. `onDeployPost` runs in the browser after the deployment notification. Custom component lifecycle events and browser `onLogin` also have client contracts.
- For service requests and connection checks, verify the caller, accepted inputs and response contract independently.

[Browser lifecycle](https://docs.klai.studio/reference/hooksoverview/lifecycle-hooks)

## Handler design

- Keep dispatch scripts focused on routing. Give an unknown `options.type` a deliberate outcome and document each supported branch.
- Use the caller's verified context. Signed-in hooks use `$$BF_User`. Registration, callbacks and public routes use their own contracts. The API verifies request shape, authorization and record ownership for its operation.
- Pass a small, explicit request to a reusable business API. Use approved keys from the page model. Let the API own record context, persistence and cleanup. A simple read can use an authorized prepared projection.
- Capture the FileMaker step outcome and the subscript result immediately after the call. Validate the result against its contract before returning data or success actions. Use the route's supported error field or failure action. An HTTP status, a FileMaker step error, a returned API error and a browser action serve distinct consumers.
- Document the purpose, parameters, return value and behavior changes using the project’s conventions. Check for unresolved script references, missing functions and empty branches.

### Pass cleanup status to the receiver

A `$local` belongs to one script. A `$$global` can persist across requests in the same file and session. Prefer explicit parameters and results. For a fixed handler exit value, use a server-owned response field or same-file flag reset to unsafe before dispatch. Ignore client-supplied flags. Pass an explicit outcome across files or worker sessions. After a write attempt, the receiver must block further commits and layout changes unless this request confirms commit or clean recovery. [Claris variable scope](https://help.claris.com/en/pro-help/content/using-variables.html)

See the [hook and API examples](reference-artifacts.md) and [data access rules](data-access-patterns.md).

## Verify one route at a time

Record the environment, route and expected state. Read back a changed script. A direct ADK run tests that script in the active FileMaker Pro session. It can bypass the gateway, Helper, app identity and browser deadline.

In Development, exercise the normal page action or endpoint through the Helper and receiver. Test authorized success and denial. For writes, include invalid input, an unknown branch where applicable and a failed write. Compare stored state, original error, final response and browser feedback, including model merge and refresh. Mark any untested stage explicitly.
