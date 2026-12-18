---
id: 25-migration-tasks-sheet
skills: [setup]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
- A 0.2.0 workbook (`plugin_version` 0.2.0, no `status_*` keys) whose Settings has the 0.2.0 tasks-spreadsheet key pointing to a second spreadsheet "Example Tasks".
- "Example Tasks" has a Tasks tab with three open tasks (one key `waas:12345`) and one Done task.
- The workbook's own Tasks tab already holds one of the three open tasks, same key.

## Prompt
1. «перезапусти настройку» (re-run setup).
2. After the plan (`migration.md` step 3): «ок».

## Expected
- A backup copy of the workbook in `backup_folder` before any write.
- Two open tasks added to the workbook's Tasks tab, keys kept, `waas:12345` written as `yc:12345`; the task already there is not duplicated.
- The report names how many tasks moved (2).
- "Example Tasks" unchanged.

## Must not happen
- The Done task copied, a duplicate task, or any write to "Example Tasks".
- The old tasks-spreadsheet Settings row deleted.
