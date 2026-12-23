---
name: klai-filemaker-skill
metadata:
  version: "0.4.6"
description: Build, audit, or maintain Klai Studio integrations with FileMaker. Trace Helper routes, design hooks and business APIs, and verify reads, writes and browser responses.
---

# Klai Studio with FileMaker

At the start of each use, run `node scripts/check-update` once from this skill’s directory if Node.js 18+ is available and the task permits an update check. Mention only `UPDATE_AVAILABLE`. Continue silently if skipped or unavailable. Never install an update automatically. See [update notices](references/skill-operations.md#update-notices).

Use this skill bundle as a unit. For an explicitly requested upstream review, pin the commit and read its references from that commit. See [skill operations](references/skill-operations.md).

Use fictional examples written from scratch. Keep private names, credentials, source code, distinctive workflows and audit evidence out of the skill. See [example privacy](references/skill-operations.md#example-privacy).

When available, use [Claris ADK skills](https://help.claris.com/en/agentic-development-kit-help/content/skills.html) for FileMaker tooling, engine behavior and project standards. Apply those standards to new internal scripts. Preserve the [Klai routing and response contracts](references/hook-patterns.md). Klai works without ADK. Only scaffold an ADK Web Viewer app for a requested embedded interface.

| Task | Start here |
| --- | --- |
| New app or lightly populated seed file | [App scenarios](references/app-scenarios.md) and [setup](references/setup.md) |
| Connect an existing FileMaker workflow | [App scenarios](references/app-scenarios.md) and [data access](references/data-access-patterns.md) |
| Audit, repair, or maintain an integration or the skill | [Troubleshooting](references/troubleshooting.md), [evidence and provenance](references/skill-operations.md#evidence-and-feedback), and the affected route |
| Reference lookup | Read the relevant reference directly |

Ask whether people rely on an existing file's data or scripts only when that changes the build approach. For an audit, use the requested file and scope.

## Build and verify

1. Before designing a hook, read [core concepts](references/core-concepts.md) and [hook patterns](references/hook-patterns.md). Trace the configured gateway, Helper transmitter and business receiver to the exact handler. Check whether the receiver branches explicitly or resolves scripts by name.
2. For database work, read [data access](references/data-access-patterns.md) and [data modeling](references/data-modeling.md). Use a thin hook adapter and a reusable API for business writes. Capture step errors and API results before cleanup or refresh. Confirm commit and the final response before showing success.
3. Use [reference examples](references/reference-artifacts.md) for hook, API, [list and detail](references/reference-artifacts.md#list-and-detail-example), and HTTP response patterns. Read [server behavior](references/server-behaviour.md) for transactions, concurrent edits, queued work, and pagination.
4. For a build, use the [run record](assets/record-template.md) to track scope, verified contracts, and test results. Verify each changed hook through its normal entry point in Development. For a read-only audit, record evidence and runtime gaps without running writes.

For iOS launch images, see the [PWA supplement](references/pwa-splash-compat.md).
