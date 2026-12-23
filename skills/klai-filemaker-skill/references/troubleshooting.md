# Troubleshooting

1. **Establish the current version and target.** Confirm the Klai environment, base code, gateway, Helper, and business file. Inspect current scripts and the issue history before changing a workflow.
2. **Locate the failure.** Check the page action or endpoint, gateway, Helper transmitter, receiver, [effective handler](hook-patterns.md#resolve-the-handler), API step and result, response envelope, and caller behavior. A missing diagnostic row leaves both routing and logging unresolved. Record a request ID, stage, and safe error code. Keep raw payloads and secrets out of routine diagnostics.
3. **Check the field and the actual projection.** Inspect auto-enter calculation settings, especially replacement of existing values. A calculation can reevaluate after edits to referenced fields. Identify the calculated field or stored value the caller actually reads.
4. **Separate freshness layers.** Check the FileMaker projection, last writer of each returned key, client merge or replacement, gateway cache, CDN, browser storage and service worker individually. A failed refresh after commit calls for a fresh read. Compare environment versions and configuration before changing retry behavior.
5. **Read dependencies and verify the outcome.** Find callers and consumers before editing. For an authorized edit, read the saved script back and verify the normal caller and expected state in Development. For a static audit, record the checks that require runtime access. See the [hook checks](hook-patterns.md#verify-one-route-at-a-time).

[Claris automatic data entry](https://help.claris.com/en/pro-help/content/automatic-data-entry.html) · [Setup probes](setup.md)
