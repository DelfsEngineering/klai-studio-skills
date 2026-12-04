# App scenarios

Choosing and running a Greenfield or Legacy build. Entry rule first; don't infer the mode.

## Entry rule: greenfield or legacy

1. Ask: "New app or existing FileMaker file?"
2. New app: Greenfield.
3. Existing file with tables or structure but little or no production data and no critical scripts in use: Greenfield with a seed file. Treat its tables as a starting schema to refine, not a system to map and port.
4. Existing file with real production data, active scripts, or workflows the client depends on: Legacy. Only this case uses the legacy pipeline.
5. Unsure: ask whether anyone relies on the file's data, scripts or workflows today. A yes means Legacy.

| Mode | Data model | Order of work |
|---|---|---|
| Greenfield | Emerges with the UI | UI first, then hook by hook |
| Greenfield with seed file | Seed tables are a starting schema to refine | UI first, then hook by hook |
| Legacy | Existing structure; map it first | Scope a slice, then map, then hook by hook |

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

The research doc does not yet write up a full checklist. The minimum it supports:

- [ ] The helper file is hosted on the server (a person puts it there; storing its name in Klai does not host it).
- [ ] In the primary file, install the helper's custom functions and scaffold scripts from the helper file's Integration tab.
- [ ] A hook-pipeline user exists with Data Entry Only permissions and the XML and Data API extended privileges, with the same credentials in every file Klai touches. A person types credentials into Klai Studio; never write them in the run record, a file or chat.
- [ ] Create a scoped hook set from the helper file's Integration tab, with a short name for the page workflow.
- [ ] The page's `hookSetName` matches that folder; "Enable onFormRequest Hook" is on for pages that load data.
- [ ] Keep the dispatching hooks thin: `onFormRequest` loads the model, `onUtility` branches on `options.type`, and a helper script does the work.
- [ ] To debug, open the helper file's utility layout: incoming data on one side, data sent back on the other. If the record never shows up, the hook never reached the server. Wrong credentials or extended privileges for the pipeline user are the most common cause.
- When an app is created through the Klai MCP, the helper database name is stored on the environment. It is not a login, and it does not host the file. The page may still need the helper file, the hook set, or both.
- Install steps for the helper file: copy its custom functions into the primary file (File > Manage > Custom Functions), then paste its scaffold script folder into the Script Workspace. Both come from the helper file's Integration tab. Optional: add the primary file as an external data source in the helper file and point its transmitter script at the receiver script, so the helper can proxy hooks for local debugging.
- Base tables: the selector table and layout for the universal CRUD (data-modeling.md), an `asJSON` calculation on each target table, and the helper file's Users table and layout (with an `oauthId` field if you use OAuth login). Any further base tables: Not yet documented.
- Updating the helper file later: host the new copy, set up its account, import user records with auto-enter off, repoint external data sources, redo the transmitter and receiver scripts, enter the new credentials in Klai Studio (never in files), and test through the API endpoint.
