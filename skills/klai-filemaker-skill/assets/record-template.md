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
- [ ] For a new app, compare the installed folder with the complete template. Record missing scripts, functions and unresolved references separately from the browser test.
- [ ] Routes, request and response contracts, and dependencies verified
- [ ] Compare the saved common and scoped names with each actual request. Test a page action and a supported common route separately.
- [ ] Script readback and any direct run recorded separately from the Development page or endpoint test
- [ ] Authorized and denied requests verified through the intended Helper and receiver when in scope
- [ ] For writes, verified record state, original error, final envelope and browser behavior, including failed refresh after commit

Record unknowns and a test case label. Keep secrets, personal data, raw payloads and real identifiers out of the record.
