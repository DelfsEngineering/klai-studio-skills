# App scenarios

| Mode | Scope and order |
| --- | --- |
| Greenfield | Shape one UI workflow, then add its data model and hooks as needed. Follow [setup](setup.md) before the first FileMaker request. |
| Greenfield with a seed file | Reuse the seed tables and adapt them to the screen. Verify the existing relationships and scripts the new workflow will use. |
| Existing workflow | Scope one workflow and map its tables, roles, script callers, writes, and existing test paths before changing anything. Preserve the contracts other callers still use. |
| Audit or maintenance | Start from the requested file, route, or skill version. Trace actual dispatch and data ownership. Record confirmed behavior, version-dependent behavior, and runtime evidence still needed. |

If the build mode is unclear, ask whether people depend on the existing file's data, scripts, or workflows. Repeat the hook-by-hook design and verification cycle for each scoped workflow.
