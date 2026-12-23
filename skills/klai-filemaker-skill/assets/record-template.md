# Klai and FileMaker run record

Copy this template outside the skill. Use roles, aliases and synthetic test inputs.

- Scope and entry mode
- Skill version and source commit, when applicable
- Klai environment and base-code version
- Gateway type, Helper version and file alias
- Test environment and fixture

| Caller and effective hook set | Receiver → handler → API | Verified role and input types | Commit, response and refresh | Test evidence |
| --- | --- | --- | --- | --- |
| | | | | |

- [ ] Scope and entry mode confirmed
- [ ] Routes, request and response contracts, and dependencies verified
- [ ] Each changed route tested through its normal entry point in Development when authorized
- [ ] For writes, verified record state, original error, final envelope and browser behavior, including failed refresh after commit

Record unknowns and a test case label. Keep secrets, personal data, raw payloads and real identifiers out of the record.
