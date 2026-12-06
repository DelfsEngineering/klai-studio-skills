# Setup

Connect a FileMaker solution to a Klai Studio environment, in the order the getting-started lessons use. Do this before building the first hook.

## Preparation

1. **Get the helper file.** Download it from Klai Studio (Help > Downloads), open it with the default admin account, and change that account's password before hosting.
2. **Host and check it.** Upload it to your FileMaker Server (File > Sharing > Upload to Host), then run Test Connection in Klai Studio's servers tab. You should see the hosted files. An "Insufficient privileges" warning is safe to ignore when the server hides files you have no login for.
3. **Install the integration in the business file that receives Klai hooks.** Open the hosted Helper in FileMaker Pro and go to its **Integration** tab.
   - Under **Step 1**, use the Helper's copy button to put the custom functions on the clipboard. In the business file, open **File > Manage > Custom Functions** and paste with **Cmd+V** on macOS or **Ctrl+V** on Windows. Copy the set supplied by the Helper, including the action-building functions used by the generated scripts.
   - Under **Step 2**, follow the Helper's prompts to generate the complete integration scaffold. This copies a script folder to the clipboard. Open **Script Workspace** in the business file and paste the entire generated folder, preserving its hierarchy. Verify that the functions are present and that the generated receiver and dispatch scripts are in the folder.
   - Use FileMaker Pro for these clipboard steps. An agent with FileMaker Pro UI access can perform them there. Otherwise, ask the operator to do the copy and paste, then use Claris ADK to inspect the installed custom functions and scripts.

## Configuration

4. **Confirm the Helper's integration account.** In File > Manage > Security, identify and reuse the account the Helper already uses. An older Helper may use `BetterForms`. For a new Helper, the developer can create a dedicated account such as `Klai Studio` and use that same name throughout the setup.
5. **Configure the matching account in the business file.** In File > Manage > Security, have the developer create or verify an account with the same name and password as the Helper's FileMaker-native integration account. Assign a privilege set that grants only the record, layout, and script access needed in that file. Use the extended privilege for the configured gateway where required, `fmrest` for Data API or `fmxml` for XML. Claris ADK can prepare and verify the file's privilege set.
6. **Save the Helper login in Klai Studio.** After creating the Development app, open the environment's Credentials tab and enter the Helper file name and its integration login. The developer enters credentials directly in FileMaker Pro and Klai Studio. Keep passwords out of scripts, the run record, and chat.

## After

7. **Set the common hook set.** Set the Common hookSet name under environment > settings > general, matching the common hook set you created.
8. **Configure the transmitter.** Set your URLs in the helper's Transmitter script (`Hooks - Developer - Transmitter- CONFIGURE HERE`).
9. **Test.** Run Klai Studio System Diagnostics for the Development environment. Then make a read-only request from the preview through the Helper and verify that the expected data comes from the intended business file.

## Page wiring

- For each additional page workflow that needs its own hooks, generate a scoped hook set in the Helper's **Integration** tab. Paste the generated scripts and folder into the BetterForms hook area inside the existing integration folder in the receiving business file. Use a short name for the workflow.
- The page's `hookSetName` matches that folder; "Enable onFormRequest Hook" is on for pages that load data.
- Keep the dispatching hooks thin: `onFormRequest` loads the model, `onUtility` branches on `options.type`, and a helper script does the work.
- Base tables: the selector table and layout for the universal CRUD (data-modeling.md), an `asJSON` calculation on each target table, and the helper file's Users table and layout (with an `oauthId` field if you use OAuth login). Any further base tables: Not yet documented.

## Notes

- When an app is created through the Klai MCP, the helper database name is stored on the environment. It is not a login, and it does not host the file. The page may still need the helper file, the hook set, or both.
- Optional local debugging: add the business file as an external data source in the helper file and point its transmitter script at the receiver script, so the helper can proxy hooks.
- To debug a hook, open the helper file's utility layout: incoming data on one side, data sent back on the other. If the record never shows up, the hook never reached the server. Wrong credentials or extended privileges for the Klai user are the most common cause.
- Updating the helper file later: host the new copy, set up its account, import user records with auto-enter off, repoint external data sources, redo the transmitter and receiver scripts, enter the new credentials in Klai Studio (never in files), and test through `/api`.
