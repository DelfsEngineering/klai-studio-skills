# Skill operations

## Version and provenance

Use the complete installed bundle for normal work. If asked to review or adopt upstream, resolve the chosen branch to a commit and use files from that commit. Record the installed version and the commit used for upstream work. When the upstream source is unavailable, the installed bundle can support local work with its provenance recorded.

## Example privacy

Use a private project to identify a general lesson. Demonstrate it with an unrelated fictional task, fresh names and invented data. Preserve documented public Klai and FileMaker interfaces. Omit private identifiers, script names, custom functions, schema, internal URLs, operational details and distinctive sequences of steps. Never include API keys, tokens, passwords or signed URLs, even in comments or tests. Renaming copied code is insufficient.

Before sharing, inspect all files, metadata, links and examples for source-specific content and secrets. Distribute only the reviewed bundle. Keep completed records, diagnostics, local configuration and source comparisons in the private project.

## Update notices

The agent runs `node scripts/check-update` from the skill directory on use. The checker reads the public version file at most once every 24 hours when it can save its state. Repeat notices for the same release are limited to once every seven days. There is no background schedule. The checker never installs files.

- Configure the public HTTPS version-file URL outside the skill in `KLAI_UPDATE_VERSION_URL` or `~/.klai-skills/klai-filemaker-skill-version-url`. The environment variable takes precedence. Use a plain URL without credentials, query parameters or fragments.
- A missing URL or a nonempty `KLAI_NO_UPDATE_CHECK` disables checks. Node.js 18 or newer is required only for notices.
- Only `UPDATE_AVAILABLE` warrants a notice. `UPDATE_CURRENT` means the installed version equals or exceeds the published version. A skipped or failed check leaves the local skill usable.
- The check sends a GET for the version file. The installed version stays local. The checker stores timestamps and version numbers in `~/.klai-skills/klai-filemaker-skill-update.json`.

## Evidence and feedback

For builds and ports, copy the [run record](../assets/record-template.md) into the private project before filling it in. For audits, record the exact source and live evidence separately from runtime cases still to verify. Include unresolved guide gaps in the task deliverable. When the user requests an external issue report, describe the affected guide and the missing decision or evidence without account details or payloads.
