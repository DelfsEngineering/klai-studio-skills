---
name: klai-filemaker-skill
description: Build a Klai Studio app as a browser-only prototype, with a new FileMaker integration, or from an existing FileMaker solution. Covers native Klai pages, shared browser state, and FileMaker hooks when the app needs them.
metadata:
  version: "0.3.8"
---
# Build a Klai Studio app
## No argument? Show this menu

Use the menu when the request leaves the goal open.

1. **Browser-only prototype** with sample data and interactions. Read `references/app-scenarios.md`.
2. **Greenfield with FileMaker** for a new or lightly populated file. Read `references/app-scenarios.md`, then follow the integration references before adding the first hook.
3. **Legacy port** for a FileMaker file with live data, scripts, or dependent workflows. Read `references/app-scenarios.md` and the references for the selected slice.
4. **Reference lookup.** Use the table below.

## Choose the mode from the brief
- For a browser-only app or an explicit no-backend demo, use the browser-only workflow. Start with the selected Klai template, native pages, and fictional data.
- For a new FileMaker integration or a lightly populated file, use greenfield. Treat any seed tables as a starting schema.
- For a FileMaker file that people rely on, use the legacy workflow. If the data source or usage is unclear, ask whether there is an existing FileMaker file and who relies on it before wiring anything.
- The user needs a [Klai Studio account](https://www.klai.studio) to create or edit a Studio app.

## Report friction
While using this skill you MUST call the Klai Studio MCP `report_issue` tool whenever you hit friction, confusion, missing documentation or unexpected behaviour. Say what the friction was and why it mattered; this feedback loop improves the skill.
## At the start of a run
- **Fetch from main.** Fetch this SKILL.md from `main`; the fetched copy governs the run. Record its commit.
- **Update check,** once a day, notice only (details in `references/skill-operations.md`): state `~/.klai-skills/klai-filemaker-skill-update.json`; skip if `KLAI_NO_UPDATE_CHECK` is set.
- **FileMaker work.** Copy `assets/record-template.md` to `adk-runs/<slug>/RECORD.md`; tick boxes as you go.
## Before building
Read `references/app-scenarios.md` and map distinct top-level workflows to native Klai pages and routes before starting the first screen. Use the same page plan for a browser-only demo and for an app that will gain FileMaker hooks later.

For FileMaker work, read `references/core-concepts.md` before designing tables, fields, or hooks. Use its routing checklist to trace the Helper, receiver, and handler before wiring a page. Follow `references/setup.md` before the initial integration or a new hook set. Surface any gaps marked “Not yet documented.”
## FileMaker gates
A = scope and entry mode agreed. B = every hook backed by a loaded pattern file, core-concepts loaded. C = each hook tested on its own.
## References (read on demand only)
| Reference | Read when |
|---|---|
| references/core-concepts.md | **MUST READ before building** (Gate B); how hooks reach FileMaker; sources |
| references/setup.md | Configuring the Helper and business file accounts, installing the integration, or generating an additional hook set |
| references/data-modeling.md | Designing tables, selectors or JSON fields |
| references/hook-patterns.md | Planning or building any hook (Gate B); all 23 hook types |
| references/data-access-patterns.md | Reading or writing data, privileges, guards |
| references/app-scenarios.md | Choosing a build mode, planning pages and routes, or persisting browser-only demo state |
| references/reference-artifacts.md | Need a template, signature or example |
| references/server-behaviour.md | Request context, queues, cache, long jobs |
| references/skill-operations.md | Fetch-from-main, update check, run record, friction reports |
