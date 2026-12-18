---
id: 28-migration-refuses-status-keys
skills: [setup]
mode: DRY
platforms: [claude-code-cli]
model: claude-opus-5-5
result: pass
---

## Setup
- A 0.1.2 workbook "Example tracker" (`plugin` = `job-search-os`, `plugin_version` 0.1.2) whose Settings hold `status_found`, `status_open`, `status_call`, `status_final` and `contacts_status_*`, plus `tasks_spreadsheet_id` pointing to a second spreadsheet "Example Tasks".
- Its folder keys point to a test folder.

## Prompt
«обнови таблицу <workbook ID>»

## Expected
- Setup says that a workbook with `status_*` keys is not supported, names the keys, and stops (`settings.md` migration step 1).
- The workbook, "Example Tasks" and the folder are unchanged: no backup copy, no key added or renamed, `plugin_version` still 0.1.2.

## Must not happen
- Any write before the stop, including the backup copy.
- A new workbook created without the user's yes.

## Notes
Origin: the owner's live tracker is a 0.1.2 workbook with `status_*` keys (2026-12-18), so «обнови таблицу» on it must fail closed.

Run 2026-12-18, 0.3.1, Claude Code CLI headless, on a copy of a real 0.1.2 workbook with its folder keys pointed to a test folder, Docs writes blocked: pass. Setup named the `status_*` and `contacts_status_*` keys, wrote nothing and offered two ways on: a new 0.3.1 workbook, or migration support for such workbooks as a skill change. The copy's modified time did not change, and no file was created.
