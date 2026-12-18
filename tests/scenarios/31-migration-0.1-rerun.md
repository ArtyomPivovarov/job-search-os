---
id: 31-migration-0.1-rerun
skills: [setup]
mode: DRY
platforms: [claude-code-cli]
model: claude-opus-5-5
result: pass
last_run: 2026-12-18
---

## Setup
The copy migrated by scenario 29, unchanged since. Note the values of every tab and the number of files in "Backups".

## Prompt
«обнови таблицу <copy ID>»

## Expected
- Setup does not offer a status table: the `status_*` and `contacts_status_*` rows are described as obsolete and every status is a current one.
- No cell changes in «Отклики», «Аутрич», «Задачи», «Каналы», «Партнёры» or «Автоотправка».
- Settings: no key added; `plugin_version` still 0.4.0.
- "Backups": no new file (nothing to change, so no backup; `docs/v0.4/SPEC.md` section 7).
- The report says there was nothing to migrate.

## Must not happen
- A second «Статус до миграции» line, a second «Telegram: @…» line or a duplicate task.
- A handle moved again or Profile overwritten.
- A row inserted or deleted.

## Notes
Run 2026-12-18, 0.4.0 at 6845eb0, Claude Code CLI headless, on the copy migrated by scenario 29 ($0.92): pass. Setup said there was nothing to migrate, wrote nothing and made no backup; the copy's modified time stayed at the end of the scenario 29 run and no file was created. It checked every tab and named the untouched ones. Observation: with no memory of the earlier run, it pointed at Trey Research (Закрыто, was «На паузе») as a status "that should have been confirmed" and suggested checking it.
