---
name: klai-filemaker-skill
metadata:
  version: "0.4.8"
description: Set up a Klai Studio app in FileMaker, add hooks, audit or troubleshoot Helper routing, and verify browser and API results. Use for new and existing integrations, including apps sharing a business file.
---

# Klai Studio with FileMaker

At the start of each use, run `node scripts/check-update` once from this skill’s directory if Node.js 18+ is available and the task permits an update check. Mention only `UPDATE_AVAILABLE`. Continue silently if skipped or unavailable. Never install an update automatically. See [update notices](references/skill-operations.md#update-notices).

Use this skill bundle as a unit. For an explicitly requested upstream review, pin the commit and read its references from that commit. See [skill operations](references/skill-operations.md).

Use fictional examples written from scratch. Keep private names, credentials, source code, distinctive workflows and audit evidence out of the skill. See [example privacy](references/skill-operations.md#example-privacy).

When available, use [Claris ADK skills](https://help.claris.com/en/agentic-development-kit-help/content/skills.html) for FileMaker tooling, engine behavior and project standards. Apply those standards to new internal scripts. Preserve the [Klai routing and response contracts](references/hook-patterns.md). Klai works without ADK. Only scaffold an ADK Web Viewer app for a requested embedded interface.

## Commands

Use the named workflow when requested, for example `$klai-filemaker-skill setup`. Infer the same workflow from ordinary language. Honor the requested scope, including plan-only requests.

| Command | Workflow |
| --- | --- |
| `setup` | Connect an app to FileMaker. Start with [Setup](#setup) and finish with verification. |
| `add-hooks` | Extend an existing app. Check the [page or workflow](references/setup.md#add-a-page-or-workflow) and [resolve the handler](references/hook-patterns.md#resolve-the-handler). Reuse its common set. |
| `audit` | Review the requested integration or skill read-only. Report prioritized findings, [evidence and gaps](references/skill-operations.md#evidence-and-feedback), and proposed fixes. |
| `troubleshoot` | [Trace a failure](references/troubleshooting.md) to the first failing step. If a repair is requested, verify the original caller after the change. |
| `verify` | Check [scaffold and requests](references/setup.md#verify-two-outcomes) separately. Report pass, fail or untested for each. Keep configuration unchanged. |

For a reference question, read the relevant guide directly.

## Setup

Identify the Development app, Helper, business file and first page. Follow [setup by file, app and page](references/setup.md), including [optional Genie support](references/setup.md#optional-genie-workflow) when requested. Use [app scenarios](references/app-scenarios.md) to distinguish a new file from an existing workflow.

For the app’s first connection, use the deployed Helper’s complete scaffold even when the file serves other apps. Never write a substitute receiver for a demo. Check the installed scripts against the generator and test both a scoped action and a supported common request.

## Build and verify

1. Before designing a hook, read [core concepts](references/core-concepts.md) and [hook patterns](references/hook-patterns.md). Trace the configured gateway, Helper transmitter and business receiver to the exact handler. Check whether the receiver branches explicitly or resolves scripts by name.
2. For database work, read [data access](references/data-access-patterns.md) and [data modeling](references/data-modeling.md). Use a thin hook adapter and a reusable API for business writes. Capture step errors and API results before cleanup or refresh. Confirm commit and the final response before showing success.
3. Use [reference examples](references/reference-artifacts.md) for hook, API, [list and detail](references/reference-artifacts.md#list-and-detail-example), and HTTP response patterns. Read [server behavior](references/server-behaviour.md) for transactions, concurrent edits, queued work, and pagination.
4. For a build, use the [run record](assets/record-template.md) to track scope, verified contracts, and test results. Verify each changed hook through its normal entry point in Development. For a read-only audit, record evidence and runtime gaps without running writes.

For iOS launch images, see the [PWA supplement](references/pwa-splash-compat.md).
