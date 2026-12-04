# Setup

Connect a FileMaker solution to a Klai Studio environment, in the order the getting-started lessons use. Do this before building the first hook.

## Preparation

1. **Get the helper file.** Download it from Klai Studio (Help > Downloads), open it with the default admin account, and change that account's password before hosting.
2. **Host and check it.** Upload it to your FileMaker Server (File > Sharing > Upload to Host), then run Test Connection in Klai Studio's servers tab. You should see the hosted files. An "Insufficient privileges" warning is safe to ignore when the server hides files you have no login for.
3. **Install the integration.** Paste the helper's custom functions into the business file (there is no Paste button; use Cmd/Ctrl-V), then add the generated integration folder to the business file. Both come from the helper file's Integration tab.

## Password

4. **Create the Klai user in the helper file.** In File > Manage > Security, create the Klai user with a new secure password, the Data Entry Only privilege set, and the XML and Data API extended privileges.
5. **Create the same user in the business file.** Same name, same password, same permissions. Every file Klai touches needs the same credentials.
6. **Enter the credentials in Klai Studio.** Edit the environment and enter the helper file name, plus that username and password. A person types credentials; never put them in files, the run record or chat.

## After

7. **Set the common hook set.** Set the Common hookSet name under environment > settings > general, matching the common hook set you created.
8. **Configure the transmitter.** Set your URLs in the helper's Transmitter script (`Hooks - Developer - Transmitter- CONFIGURE HERE`).
9. **Test.** Open `/api` on your preview domain. A successful response confirms the integration.

## Page wiring

- Create a scoped hook set from the helper file's Integration tab, with a short name for the page workflow.
- The page's `hookSetName` matches that folder; "Enable onFormRequest Hook" is on for pages that load data.
- Keep the dispatching hooks thin: `onFormRequest` loads the model, `onUtility` branches on `options.type`, and a helper script does the work.
- Base tables: the selector table and layout for the universal CRUD (data-modeling.md), an `asJSON` calculation on each target table, and the helper file's Users table and layout (with an `oauthId` field if you use OAuth login). Any further base tables: Not yet documented.

## Notes

- When an app is created through the Klai MCP, the helper database name is stored on the environment. It is not a login, and it does not host the file. The page may still need the helper file, the hook set, or both.
- Optional local debugging: add the business file as an external data source in the helper file and point its transmitter script at the receiver script, so the helper can proxy hooks.
- To debug a hook, open the helper file's utility layout: incoming data on one side, data sent back on the other. If the record never shows up, the hook never reached the server. Wrong credentials or extended privileges for the Klai user are the most common cause.
- Updating the helper file later: host the new copy, set up its account, import user records with auto-enter off, repoint external data sources, redo the transmitter and receiver scripts, enter the new credentials in Klai Studio (never in files), and test through `/api`.
