# Server behavior

## Record outcomes and concurrent writes

For a one-record operation, capture each write and commit failure before cleanup. Restore context only after confirmed cleanup. Preserve the original failure even if cleanup fails. When several writes must succeed together, use FileMaker transaction steps where supported. Give the transaction one owning script and window. A nested script can participate in its caller's transaction. Nested opening and committing have specific engine rules, so confirm the boundaries and conditions that automatically revert changes.

Record locks and optimistic revisions address different hazards. Resolve and authorize the target, acquire the appropriate lock, and compare the expected revision against the current value before writing. Return a distinct stale-edit outcome. Verify record-lock contention, required-field validation, and the failed-commit path in Development.

[Claris Open Transaction](https://help.claris.com/en/pro-help/content/open-transaction.html) · [Commit Transaction](https://help.claris.com/en/pro-help/content/commit-transaction.html)

### One button, several writes

Decide whether all changes must commit together. Use a single transaction when required and supported. For independent saves, track each requested item separately. For example, a rental shop can update the inspection notes for several boats independently.

| Outcome | What to return |
| --- | --- |
| No changes requested | A no-op. Clear any previous success flag. |
| Every requested change committed | Success and the new revisions for those items. |
| Some changes committed | Identify committed, failed, skipped and uncertain items. Keep unsaved edits. Retry only unresolved work after checking its current state. |
| No confirmed commit | A rejection or an unknown outcome. Reconcile uncertain writes before retrying. |

Preflight shared permissions and locks. Reset result flags before any early exit and clear the browser’s saving state on every outcome. Preserve the stage and first error per failed item. Report post-commit refresh, notifications and cache updates separately.

## Jobs, timeouts, and retries

Keep hook requests short. Published Klai guidance describes a 20-second server-hook limit. Confirm the actual caller's deadline and behavior on the configured version, including registration. A timeout leaves the write outcome uncertain until it is reconciled.

For long work, authorize and accept one job, return a job ID, and make the status check enforce the same tenant boundary. When durable progress is required, persist a job row before acknowledging it. Record queued, running, and terminal outcomes with a last-update time and a safe error code. Use a stable request key or another deduplication rule when a caller can retry. Reconcile an uncertain submission before repeating side effects.

A PSoS worker runs in its own session. Pass IDs and required context explicitly. With wait off, use durable state for the worker result. Treat external operations as separate from FileMaker commit and plan recovery if one side succeeds first. Use bounded batches and check a verified cancellation flag at safe points when cancellation is supported.

[Claris Perform Script On Server](https://help.claris.com/en/pro-help/content/perform-script-on-server.html)

## Bounded reads and cache

Top-N is useful for a fixed preview. For a pageable list, return a bounded limit, deterministic ordering with a tie-breaker, and a cursor or offset plus a continuation signal. Specify empty and out-of-range results and how results behave if rows change between pages.

The receiver packages model and action outputs for the browser. Test whether the client merges or replaces the affected model, and keep shared cache keys with their app model owner. Separate a FileMaker projection, gateway cache, browser storage and service worker when debugging freshness.

[Model outputs](core-concepts.md) · [Klai hook overview](https://docs.klai.studio/reference/hooksoverview/)
