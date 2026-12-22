# Agent Instructions

## Repository Overview

- This repository is a Google Apps Script for spreadsheet-based G2B (나라장터) bidding automation.
- The main implementation is the extensionless file [`G2B Automation`](G2B%20Automation). Treat it as plain JavaScript/Apps Script source; do not add a build tool or framework unless the task explicitly requires one.
- [`README.md`](README.md) only contains the project name and purpose.
- There is no package manifest, unit-test runner, or local runtime in the repository.

## Source and Runtime Conventions

- Preserve the existing JavaScript style: CommonJS-free functions, `const`/`let`, `Map`/`Set`, semicolons, and 2-space indentation.
- Keep Korean UI text, sheet names, column headers, log messages, and comments consistent unless the requested change explicitly adds or renames a user-facing item.
- Centralize configuration in `CONFIG`, `OPS_CONFIG`, and `MIRROR_CONFIG`. Do not scatter API keys, sheet IDs, batch sizes, sleep durations, or operational dates through functions.
- Never place real API keys or credentials in source control. Keep key-like values in script properties or retain clearly identified placeholder values.
- Use existing helpers instead of duplicating G2B parsing, business-number formatting, keyword extraction, date formatting, or bid-key normalization.
- Use `Logger.log(...)` for execution diagnostics and `safeAlert(...)` for user-facing menu results. Keep try/catch blocks narrow and surface the original error context.

## External Services and Execution Limits

- The script integrates Google Sheets, `UrlFetchApp`, Gemini, G2B public APIs, email, `PropertiesService`, `ScriptApp`, `LockService`, and script triggers.
- The G2B key can be encoding or decoding format. Route requests through `getFormattedG2bKey()` and `fetchG2bJson()` rather than constructing key handling ad hoc.
- For G2B JSON responses, use `extractG2bItems()` and `parseG2bHttpResponse()` so response shape and HTTP errors are handled consistently.
- Preserve batched execution and the configured 260-second (or operational) time limits. Do not remove checkpointing or increase batch sizes without updating the related resume and cooldown logic.
- Use `UrlFetchApp.fetchAll()` for parallel request groups, existing batch/sleep settings for throttling, and `fetchGeminiWithRetry()` for Gemini calls.
- Avoid overlapping pipeline runs. Maintain `LockService` protection and script properties for checkpoints, cooldowns, and completion flags.
- Trigger changes must remove or update only the relevant handler/clock trigger. Do not add unrestricted trigger cleanup unless it is intentionally shared behavior.

## Sheet Schema and Data Safety

- Preserve these primary sheet names and their header contracts:
  - `1_개찰원본`: raw opening results and AI/status columns.
  - `2_최종결과`: normalized bid/upsert results.
  - `3_업체정보DB`: company profiles and CRM fields.
- When changing headers, update `ensureRawSheet()`, `ensureResultSheet()`, `ensureCorpSheet()`, and every range/index that depends on the changed column.
- Prefer header-name-aware or existing column-index helpers for changes; do not silently shift column meanings.
- Preserve the normalized bid key and business-number formats used by `makeNormBidKey()`, `formatBizRegNo()`, and `isValidBizNo()`.
- Existing CRM lead grade data in `3_업체정보DB` is especially sensitive. Reclassification, refresh, deduplication, and reprocess operations must not clear or overwrite it unless the task explicitly requires and verifies that replacement.
- General rule: add/update/upsert, never destructive `clear()` or `deleteRows()` for normal pipeline operations. `setupSheets()` and one-time repair functions are the only places for explicit reset behavior.
- After a new range write, verify the row/column bounds and batch `setValues()` calls instead of writing row-by-row.
- Preserve keyword backfill behavior: existing keywords should be merged, counts should remain stable, and `정보없음` should be used consistently.

## Checkpoints, Reprocessing, and Mirror Sync

- Step 1 through Step 4 has distinct resume state in script properties. When changing a step, update its saved index/hash/status and any cooldown that corresponds to the change.
- Step configuration changes must invalidate stale checkpoints. Reprocessing operations should requeue only the relevant rows and leave unrelated existing data intact.
- Preserve daily/one-time trigger scheduling semantics. Scheduled functions must accept `autoContext`-style time-limit context and be safe to resume after partial completion.
- Dynamic mirror synchronization must copy only the configured sheets and preserve the target spreadsheet ID in `MIRROR_CONFIG`.
- Email summaries and completion alarms should reflect partial, skipped, rate-limited, and failed states accurately.

## Validation

- Since there is no local test suite, validate changes with the smallest relevant Apps Script function.
- Run JavaScript syntax validation locally where possible, for example: `node --check "G2B Automation"` or VS Code's JavaScript diagnostics.
- Before modifying runtime behavior, inspect the affected step, its checkpoint properties, the target sheet headers/ranges, and the API response parser.
- For API or pipeline changes, use `testAllApis()` first. Then test the smallest manual menu action on a copy of the spreadsheet; do not run destructive setup or clear-all actions against production data.
- For trigger changes, verify that only the expected handler trigger is added or removed and that a manual rerun does not create duplicate triggers or duplicate sheet rows.
- For sheet changes, verify header order, no row loss, no CRM grade loss, and idempotent upsert behavior.
- Do not make live G2B/Gemini/email/trigger calls for a validation that can be performed statically or on a copy.

