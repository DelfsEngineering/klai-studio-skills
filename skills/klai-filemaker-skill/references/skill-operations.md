# Skill operations

How this skill keeps itself current and records progress, as opposed to what it teaches builders.

## Fetch-from-main rule

- At the start of each run, fetch `SKILL.md` from `main` of the klai-studio-skills repository. The fetched copy governs the run. A local copy, or a file already open, never does.
- Write the commit it came from into the run record before other work. If the commit is not in the record, the run has not started.
- Fetch references on demand only, one at a time. Do not clone the repository.

## Update check design

Notify only. Never auto-update, and never rewrite skill files during a session.

- **Mechanism:** run the bundled `scripts/check-update` program. It reads the installed `VERSION` (`SKILL.md` frontmatter `version` holds the same value), fetches the raw `VERSION` from `main` (https://raw.githubusercontent.com/DelfsEngineering/klai-studio-skills/main/skills/klai-filemaker-skill/VERSION), and compares the two. The program never updates files.
- **Throttle:** at most once a day. State file `~/.klai-skills/klai-filemaker-skill-update.json` with `lastCheck`, `latestVersion`, `notifiedVersion`, `notifiedAt`. Write `lastCheck` even when the fetch fails or times out: use a short timeout, then carry on silently. Optionally mention the same version at most once a week.
- **Compare:** dotted numeric semver, missing parts count as 0. Say something only when the remote version is greater.
- **Notice:** when the program prints `UPDATE_AVAILABLE`, ask once. Mention that a newer version is available, then ask whether to update later. Notice only: do not update in that same turn. Update only later, after the user asks in their own words.
- **Opt-out:** set `KLAI_NO_UPDATE_CHECK`.

## Checkbox progress record

- Copy `assets/record-template.md` to `adk-runs/<slug>/RECORD.md` at the start of the run and tick boxes as work proceeds.
- It holds: the skill commit and date, the entry mode, gates A to C, hooks built, hooks tested.
- Gate A is ticked only when scope and entry mode are written in the record. Gate B needs every hook the run uses to be backed by a loaded pattern file. Gate C needs each hook tested on its own.
- Never put credentials in the record.

## Friction reports

- While using this skill, call the Klai Studio MCP `report_issue` tool whenever you hit friction, confusion, missing documentation or unexpected behaviour.
- Each report says what the friction was and why it mattered (what it blocked or slowed). Keep it generic: no credentials, customer data or private names.
- Reports are a feedback loop for improving the skill, including filling "Not yet documented" gaps.
- A documentation gap is reported the same way: say what is missing and where it was needed. These reports are the record of known gaps used to improve the skill.
