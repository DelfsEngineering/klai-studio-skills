# App scenarios

## Build modes

| Mode | Data source | Order of work |
|---|---|---|
| Browser-only prototype | Fictional records in the Klai app model | Plan native routes, build the screens, and verify shared browser state |
| Greenfield with FileMaker | A new or lightly populated file | Plan native routes, build the first working screen, then add hooks as needed |
| Legacy | A file with live records, active scripts, or dependent workflows | Scope a workflow, map the current data and behavior, then add the pages and hooks |

Use the mode specified by the brief. A request for a test app can still include a FileMaker integration. If the data source or current usage is unclear, ask before wiring it.

## Plan native Klai pages and routes

1. Map each distinct top-level workflow to a named Klai page and route before editing the template. For a shop portal, Orders can be the home page, with separate Design, Fulfillment, and Reports pages. Keep short steps, filters, tabs, and dialogs inside their workflow page.
2. Use the template’s default route, layouts, and navigation as a starting point. Create or adapt a page record for each planned route. Map each slug to its page ID in `content.layouts` and expose the workflows through `content.navigation` or the template’s navigation slot. Reuse shared slots and components for the shell.
3. Build the first route as a working Development preview, then continue through the page map. Keep the UI in the page’s schema fields or scoped HTML with Vue bindings. Put the workflow’s behaviors in named actions and use `onFormLoad` for page initialization. Reserve a bundled embed for a bounded widget or a single self-contained experience, such as a game or visualization.
4. Verify each route through the app’s navigation and a direct URL, then reload the direct URL. Confirm that every workflow has its own editable page in Studio and that shared values appear correctly across pages.

Read the Klai MCP guides `assistantGuide_mcp_create_app`, `guide_pageSchema_v8`, and `assistantGuide_SITE_SCHEMA_REFERENCE` before saving the plan. Use `guide_dataModelsApp_v8` and `guide_dataModelsPage_v8` when wiring data.

## Browser-only prototype

- Store shared demo records under a dedicated key in the site `app` model. Keep transient filters, selection, and unsaved form inputs in each page’s `model`.
- Seed the shared collection only if it has no saved value. Treat an empty collection as valid demo state. Update the shared value through named actions.
- Add the shared key to `content.appCaching` for browser persistence. If a page binds the same key through `modelCaches[].appSync`, let the app own its cache so there is one persisted copy.
- Verify a change on one route appears on another, persists on reload when configured, and starts with fictional data in a fresh browser. Run the demo using Klai’s browser actions and confirm that navigation and data changes work without FileMaker credentials or hooks.

## Greenfield with seed file

- Let the user ideate in Klai and get a good-looking UI built first.
- Then flesh it out hook by hook. The data model and UI emerge together; add a hook when a screen needs it.
- With a seed file, keep its tables as the starting schema and refine them as screens demand. Don't port it as if it were a live system.
- Test each hook on its own before adding the next (Gate C).

## Legacy: scope the slice

- Decide what the user wants to surface and which data that needs. That is the only data to pay attention to.
- Example: a full system runs a business, but the user only wants an invoice portal. Invoices and payments are the slice; ignore the rest.
- A small slice keeps the hook surface small enough that every hook stays testable on its own.
- Map the existing FileMaker structure first, then decide what stays and what gets re-homed.
- Lean on the ownership and privilege checks (data-access-patterns.md).

## Greenfield setup checklist

The full setup sequence (helper file, credentials, hook sets, test) is in setup.md. Follow it in order before the first hook.
