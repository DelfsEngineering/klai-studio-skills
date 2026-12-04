---
name: klai-filemaker-skill
version: 0.2.0
description: >-
  Guides Claris ADK / FileMaker developers building a Klai Studio app, either
  new or from an existing FileMaker file. Use when someone wants to turn
  FileMaker work into a Klai Studio app.
---
# ADK to Klai

Thin router. Load reference files only when the table below says so.

## No argument? Show this menu

If the skill starts without a task, show these options and wait for a pick. Don't start work before the user chooses.

1. **Greenfield setup** (new app, or a lightly populated file). Loads `app-scenarios`, `core-concepts`, `data-modeling`, `hook-patterns`.
2. **Legacy port** (existing file with live data or scripts). Loads `app-scenarios`, `core-concepts`, `data-access-patterns`, `data-modeling` (the slice only), `hook-patterns`.
3. **Reference lookup.** The user picks a topic from the table below; load only that file.

## Start here: ask first

Ask: "New app or existing FileMaker file?" Then apply this rule:

1. **Greenfield with a seed file:** a new app, or an existing file that is lightly populated (structure but little or no production data, no critical scripts in use). Its tables are a starting schema to refine.
2. **Legacy pipeline:** real production data, active scripts or dependent workflows.
3. **Unsure:** ask whether anyone relies on the file today.
4. Don't infer the mode. Record the answer in the run record.

## Every run

The first two run silently before or alongside the first question.

- **Fetch from main.** Fetch this SKILL.md from `main`. The fetched copy governs the run; record its commit in the run record.
- **Update check** (at most once a day; skip if `KLAI_NO_UPDATE_CHECK` is set). State lives in `~/.klai-skills/klai-filemaker-skill-update.json` (`lastCheck`, `latestVersion`, `notifiedVersion`, `notifiedAt`). Fetch raw `VERSION` from `main` and compare as dotted semver with the bundled `VERSION`. If remote is newer, give a one-sentence notice only; never auto-update. Write `lastCheck` even when the fetch fails.
- **Record.** Copy `assets/record-template.md` to `adk-runs/<slug>/RECORD.md` and tick its boxes as the run goes.

## Must read before building

Before any build step (a table, a field or a hook script), read `references/core-concepts.md`. It is the model of how hooks reach FileMaker. Gate B cannot pass until it is loaded. Where a reference says "Not yet documented", say so; don't guess.

## Gates

A = scope and entry mode agreed. B = every hook backed by a loaded pattern file, with core-concepts loaded. C = each hook tested on its own.

## References (read on demand only)

| Reference | Read when |
|---|---|
| references/core-concepts.md | **MUST READ before building** (Gate B). Also when explaining how hooks reach FileMaker |
| references/data-modeling.md | Designing tables, selectors or JSON fields |
| references/hook-patterns.md | Planning or building any hook (Gate B) |
| references/data-access-patterns.md | Reading or writing data, privileges, guards |
| references/app-scenarios.md | Choosing Greenfield or Legacy, scoping the slice, setup checklist |
| references/reference-artifacts.md | Need a template, signature or example |
| references/server-behaviour.md | Request context, queues, cache, long jobs |
| references/skill-operations.md | Fetch-from-main, update check, run record |

## Still open

- Some reference sections say "Not yet documented"; fill them as the source guide grows.
- A full Greenfield base-table checklist.
