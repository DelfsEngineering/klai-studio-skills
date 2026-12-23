# Setup

Use a Development environment for the first connection and verification.

1. Get the Helper from Klai Studio Help > Downloads. Set the native admin credentials appropriately before hosting. Upload the Helper to FileMaker Server and confirm the intended file through Klai Studio's server connection and diagnostics.
2. In the Helper's Integration tab, copy the supplied custom functions and generate the integration script folder. Paste them into the receiving business file in FileMaker Pro. Verify the expected functions, receiver, and dispatchers by exact name. For an existing installation, inspect duplicates and dependencies before replacing anything.
3. Configure the dedicated integration account in the Helper and each participating protected file as required by the native cross-file route. Grant only needed record, layout, and script access. For files called by the configured gateway, verify the required extended privilege, such as `fmrest` for Data API or `fmxml` for XML. Keep the developer design-access account separate. Enter pipeline credentials directly in FileMaker Pro and the Klai environment Credentials tab.
4. Set the common hook set in the environment. Inspect the Helper transmitter's external file reference and exact receiver target. Trace the configured transport, account permissions and subsequent cross-file calls. Resolve script names from the installed Helper.
5. Add or update the scoped hook set for the page. Match the page integration setting to the [receiver’s route](hook-patterns.md#resolve-the-handler). Check whether the receiver needs a branch, a named dispatcher or just the named handler. Enable `onFormRequest` only for pages that need it and verify the setting in the page schema.
6. Run Klai System Diagnostics. A successful probe confirms only the route it exercises. In the normal preview, verify an authorized read through the intended page, hook set and business handler before testing writes. Check privileges on the exact target if a probe fails.

The Helper database name stored by the app identifies a file. Hosting and account setup are separate. For app authentication, confirm the Helper's user layout, account fields and any OAuth mapping against the configured auth flow.

## Helper upgrades

Before switching an environment, back up the current Helper and record its routes, functions and integrations. Stage the new copy, plan user import and field mapping with the appropriate auto-enter settings, and verify account and external source links. Test the same Development route through the new Helper before switching. Keep the previous route and state available for rollback. Verify the caller and business result after the switch.

[Klai Helper install](https://docs.klai.studio/getting-started/ide-quick-tour/setup/install-bf-helper-file) · [Claris extended privileges](https://help.claris.com/en/pro-help/content/extended-privileges.html) · [Route tracing](core-concepts.md)
