---
name: klai-filemaker-skill
version: 0.4.0
description: Guides Claris ADK / FileMaker developers building a Klai Studio app, either new or from an existing FileMaker file. Use when someone wants to turn FileMaker work into a Klai Studio app.
---
# ADK to Klai: thin router. Load references only when the table below says so.
## First step
Run `scripts/check-update` from this skill folder. If it prints an `UPDATE_AVAILABLE` notice, mention it once and ask whether to update later. Do not update in that same turn. Update only later, after the user asks in their own words.
## No argument? Show this menu
Show these, wait for a pick, start no work first.
1. **Greenfield setup** (new app or lightly populated file): load `app-scenarios`, `setup` (full setup sequence, before the first hook), `core-concepts`, `data-modeling`, `hook-patterns`.
2. **Legacy port** (existing file, live data or scripts): load `app-scenarios`, `core-concepts`, `data-access-patterns`, `data-modeling` (the slice), `hook-patterns`.
3. **Reference lookup:** the user picks a topic from the table; load only that file.
## Start here: ask first
Ask: "New app or existing FileMaker file?" Then apply this rule:
1. **Greenfield with a seed file:** a new app, or an existing file that is lightly populated (structure but little or no production data, no critical scripts in use). Its tables are a starting schema to refine.
2. **Legacy pipeline:** real production data, active scripts or dependent workflows.
3. **Unsure:** ask whether anyone relies on the file today. Never infer the mode; record the answer in the run record.
4. **Account needed:** the user needs a Klai Studio client account. If they do not have one, they can sign up for free at [www.klai.studio](https://www.klai.studio).
## Report friction or a documentation gap
While using this skill you MUST call the Klai Studio MCP `report_issue` tool whenever you hit friction, confusion, missing documentation or unexpected behaviour. Say what the friction was and why it mattered; this feedback loop improves the skill.
If the skill, or one of its references, does not cover something you needed, report that as a documentation gap with the same `report_issue` tool. Say what is missing and where it was needed (which step or reference). This applies on every run, not only while troubleshooting. Keep the report generic: no credentials, customer data or private names.
## Every run (the first two run silently, alongside the first question)
- **Fetch from main.** Fetch this SKILL.md from `main`; the fetched copy governs the run. Record its commit.
- **Update check.** The first-step `scripts/check-update` run is the check (details in `references/skill-operations.md`). Do not run a separate manual version comparison.
- **Record.** Copy `assets/record-template.md` to `adk-runs/<slug>/RECORD.md`; tick boxes as you go.
## Must read before building
Before any build step (table, field or hook script), read `references/core-concepts.md`. Before wiring a page to FileMaker, use its routing checklist to trace the Helper, receiver and hook handler. For initial integration or a new hook set, follow `references/setup.md`. Where a reference says "Not yet documented", say so; don't guess.
## Gates
A = scope and entry mode agreed. B = every hook backed by a loaded pattern file, core-concepts loaded. C = each hook tested on its own.
## References (read on demand only)
| Reference | Read when |
|---|---|
| references/core-concepts.md | **MUST READ before building** (Gate B); how hooks reach FileMaker; sources |
| references/setup.md | Configuring the Helper and business file accounts, installing the integration, or generating an additional hook set |
| references/data-modeling.md | Designing tables, selectors or JSON fields |
| references/hook-patterns.md | Planning or building any hook (Gate B); 11 FileMaker hooks in use, plus 2 deprecated |
| references/data-access-patterns.md | Reading or writing data, privileges, guards |
| references/app-scenarios.md | Choosing Greenfield or Legacy, scoping |
| references/reference-artifacts.md | Need a template, signature or example |
| references/server-behaviour.md | Request context, queues, cache, long jobs |
| references/skill-operations.md | Fetch-from-main, update check, run record, friction reports |
| references/troubleshooting.md | A change does not behave as expected; troubleshooting use cases |
