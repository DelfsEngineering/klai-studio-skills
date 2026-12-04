---
name: klai-filemaker-skill
version: 0.1.0
description: >-
  Guides Claris ADK / FileMaker developers building a Klai Studio app, either
  new or from an existing FileMaker file. Use when someone wants to turn
  FileMaker work into a Klai Studio app.
---
# ADK to Klai

Thin router. Load reference files only when the table below says so.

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

## Gates

A = scope and entry mode agreed. B = every hook backed by a loaded pattern file. C = each hook tested on its own.

## References (read on demand only)

| Reference | Read when |
|---|---|
| references/core-concepts.md | First run, or explaining how hooks reach FileMaker |
| references/data-modeling.md | Designing tables, selectors or JSON fields |
| references/hook-patterns.md | Planning or building any hook (Gate B) |
| references/data-access-patterns.md | Reading or writing data, privileges, guards |
| references/app-scenarios.md | Choosing Greenfield or Legacy, scoping the slice |
| references/reference-artifacts.md | Need a template, signature or example |
| references/server-behaviour.md | Request context, queues, cache, long jobs |
| references/skill-operations.md | Fetch-from-main, update check, run record |

## TODO (not ready yet)

- Reference files are stubs; fill them with content from the companion guide.
- A menu to show when the skill is started with no argument.
- A must-read reference before any build step.
- A fuller cover page with install steps and one worked example.
