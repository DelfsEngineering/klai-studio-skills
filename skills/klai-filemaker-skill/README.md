# ADK to Klai

**Skill:** `klai-filemaker-skill`

Guides agents building native Klai Studio pages for browser-only prototypes, new FileMaker integrations, and existing FileMaker solutions.

**Status:** Draft (v0.3.8)

**Entry point:** [SKILL.md](SKILL.md)

**Account needed:** you need a Klai Studio client account. Sign up for free at [www.klai.studio](https://www.klai.studio).

## Install

Point your agent's skills directory at this repository's `skills/` folder, or copy the `klai-filemaker-skill` folder into it. Or load it on demand: fetch https://raw.githubusercontent.com/DelfsEngineering/klai-studio-skills/main/skills/klai-filemaker-skill/SKILL.md, then fetch only the files under https://raw.githubusercontent.com/DelfsEngineering/klai-studio-skills/main/skills/klai-filemaker-skill/ that it points to. Don't clone the repository.

## Worked example: a greenfield walkthrough

An invoices page for a lightly populated FileMaker file.

1. Start with the existing seed file. The skill fetches `SKILL.md` from main and checks for updates.
2. Choose Greenfield. The lightly populated file provides a starting schema to refine.
3. Copy `assets/record-template.md` to `adk-runs/invoices/RECORD.md`. Record the skill commit, the date and the entry mode.
4. Gate A: write the scope (one invoices page) in the record and tick it.
5. Read `references/core-concepts.md` (the must-read), then `data-modeling.md`.
6. Design the invoices page in Klai first. Set up the selector table, the related table occurrences and an `asJSON` field for invoices.
7. Run the setup sequence in `references/setup.md`: helper file hosted, scripts installed, pipeline user, scoped hook set `invoices`. Set the page's hook set name to match and enable `onFormRequest`.
8. First hook, `onFormRequest`: read the invoice with `GetColumn` on its `asJSON` field and write it to `$$BF_Model`. Tick it under "hooks built" once `hook-patterns.md` and `data-access-patterns.md` are loaded (Gate B).
9. Test it alone: check the helper file's utility layout for the incoming and outgoing data, then load the page and see the invoice.
10. Second hook, `onUtility` with `options.type` set to `save`: check ownership, then call the universal CRUD to write only the changed fields. Test it alone, with a guard loop showing errors as alerts.
11. Tick "hooks tested" and Gate C in the record.
12. Repeat the hook-by-hook cycle for the next screen, or stop here.
