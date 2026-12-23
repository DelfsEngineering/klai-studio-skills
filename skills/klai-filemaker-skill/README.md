# Klai Studio with FileMaker

`klai-filemaker-skill` guides agents building, porting, or reviewing integrations between Klai Studio and FileMaker.

**Version 0.4.5** covers current Klai integrations. See [SKILL.md](SKILL.md) for the workflow and [skill operations](references/skill-operations.md) for provenance and update checks.

Install the complete folder. Keep private audit notes, project files and local settings outside it. A Klai Studio account is needed for building or testing an app. A reference review can use the bundled guidance.

Configured installations [check for updates on use](references/skill-operations.md#update-notices). Shared copies need a local version URL to enable notices.

## Example workflow

For a fictional rental shop, identify the read and save routes and the file that owns reservations. Configure or verify the Helper and scoped hook set. Let `onFormRequest` load an authorized projection. Let `onUtility` pass typed, approved changes to a reservation API. The API verifies ownership and reports the commit outcome. The hook queues success only after it checks the API result. Verify success, denied access, and a write failure through the normal preview flow.
