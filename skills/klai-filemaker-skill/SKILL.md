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

1. **Fetch from main.** At the start of each run, fetch this SKILL.md from `main`. The fetched copy governs the run; record its commit in the run record.
2. **Update check** (at most once a day, skip if `KLAI_NO_UPDATE_CHECK` is set). State lives in `~/.klai-skills/klai-filemaker-skill-update.json` (`lastCheck`, `latestVersion`, `notifiedVersion`, `notifiedAt`). Fetch raw `VERSION` from `main`, compare as dotted semver with the bundled `VERSION`. If remote is newer, give a one-sentence notice only; never auto-update. Write `lastCheck` even when the fetch fails.
3. **Record.** Copy `assets/record-template.md` to `adk-runs/<slug>/RECORD.md` and tick its boxes as the run goes.
4. **Entry.** Ask: "New app or existing FileMaker file?"
   - New app, or an existing file with structure but little or no production data and no critical scripts in use: **Greenfield** with a seed file; its tables are a starting schema to refine.
   - Real production data, active scripts or dependent workflows: **Legacy**.
   - Unsure: ask whether anyone relies on the file today.
5. **Gates.** A = scope and entry mode agreed. B = every hook backed by a loaded pattern file. C = each hook tested on its own.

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
