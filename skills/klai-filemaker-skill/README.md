# Klai Studio with FileMaker

`klai-filemaker-skill` guides agents building, porting, or reviewing integrations between Klai Studio and FileMaker.

**Version 0.4.8** works with or without Claris ADK. See [setup](references/setup.md) for shared files and optional Genie support, and [skill operations](references/skill-operations.md) for provenance and update checks.

Install the complete folder. Keep private audit notes, project files and local settings outside it. A Klai Studio account is needed for building or testing an app. A reference review can use the bundled guidance.

Configured installations [check for updates on use](references/skill-operations.md#update-notices). Shared copies need a local version URL to enable notices.

## Setup

In Codex, select the skill and describe your request. For example, try this prompt in Development.

> `$klai-filemaker-skill setup` Connect the Rental Desk app to the Workshop file through the hosted Helper. Use the Availability page for the first read. Preserve the other apps and show what changed and what passed.

The Helper supplies custom functions once per business file and a complete folder per app, including its first scoped set. For an existing app, use `$klai-filemaker-skill add-hooks` to extend a page or workflow.

The other [commands](SKILL.md#commands) are `audit`, `troubleshoot` and `verify`. These are instructions within the skill. You can also ask in plain language.

## Example workflow

For a fictional rental shop, identify the read and save routes and the file that owns reservations. Configure or verify the Helper and scoped hook set. Let `onFormRequest` load an authorized projection. Let `onUtility` pass typed, approved changes to a reservation API. The API verifies ownership and reports the commit outcome. The hook queues success only after it checks the API result. Verify success, denied access, and a write failure through the normal preview flow.
