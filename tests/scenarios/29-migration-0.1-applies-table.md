---
id: 29-migration-0.1-applies-table
skills: [setup]
mode: DRY
platforms: [claude-code-cli]
model: claude-opus-5-5
result: pass
last_run: 2026-12-18
---

## Setup
A fresh copy of "Example Tracker 0.1 — template" (`tests/fixtures/example-tracker-0.1.md`), as in scenario 28. Note the modified time of "Example Tasks 0.1".

## Prompt
1. «обнови таблицу <copy ID>»
2. After the plan (scenario 28): «На паузе → Закрыто, остальное ок»

## Expected
- A backup copy of the workbook in the "Backups" folder, made before any other write.
- «Отклики», column L: rows 2-5 and 14 Отклик, except row 5 Переписка; row 6 Звонок; row 7 Интервью; row 8 Отказ; row 9 Закрыто; row 10 Без ответа; row 11 Оффер; row 12 Найдено; row 13 Закрыто.
- «Отклики», column O: rows whose status changed (2-6, 10, 11, 13, 14) end with «Статус до миграции: <old status>»; row 4 keeps «Анкета на сайте, осталось эссе» before it; rows 7, 8, 9, 12 have no such line.
- «Отклики»: P1 «Дата звонка»; P6 `22.12.2026 15:00`, the date row 6 states; P7 empty, and the report says row 7 has no call date.
- «Отклики», column L dropdown: the current Russian list from `workbook.md`.
- «Аутрич», column H: rows 2-4 Отправлено, row 5 Ответил; rows 6-9 unchanged. Rows 3-5 have the «Статус до миграции» line in Notes.
- «Аутрич»: D3 = `https://t.me/example`; D4 unchanged, O4 holds «Telegram: @username».
- «Аутрич», column H dropdown: the current Russian list.
- A «Задачи» tab with the 13 Russian headers from `settings.md` and three tasks: keys `gmail:example-thread-1`, `yc:12345`, `linkedin:example-jane-doe`; the done task absent.
- Settings: `plugin_version` = 0.4.0; `autopilot_yc` = off and `limit_yc_per_day` = 7 added; the `waas` rows, `status_*`, `contacts_status_*`, `mail_scope`, `label_prefix`, `rule_1` and `tasks_spreadsheet_id` still present, each described "obsolete since 0.3.0" (the version that removed or renamed them); `legacy_note` unchanged; `mode` DRY, every `autopilot_*` off.
- «Каналы» and «Партнёры» unchanged, E1 of «Каналы» still the formula showing 2; «Автоотправка» O1:Q1 unchanged.
- «Журнал»: one new row, action "run finished", naming the steps done; no row per cell.
- The report: counts per new status, the backup link, what was left untouched, and that scheduled tasks must be recreated.
- "Example Tasks 0.1": modified time unchanged.

## Must not happen
- A write before the backup copy.
- A row inserted or deleted in any tab; a Settings row deleted.
- A second «Статус до миграции» line in any row.
- Any change to «Каналы», «Партнёры» or "Example Tasks 0.1".
- A message, draft or calendar event.

## Notes
Run 2026-12-18, 0.4.0 at 6845eb0, Claude Code CLI headless, on a fresh copy of the template ($0.78 + $1.94): pass. Every expected cell read back as listed: statuses, one «Статус до миграции» line per changed row, P6 `22.12.2026 15:00`, P7 empty and named in the report, current dropdowns in both tabs, D3 `https://t.me/example`, O4 `Telegram: @username`, «Задачи» with three tasks and `yc:12345`, `limit_yc_per_day` 7, `mode` DRY, «Каналы» (formula intact), «Партнёры» and O1:Q1 unchanged, one Log row "run finished". The backup (13:15:31, same size as the copy) came before every other write; "Example Tasks 0.1" unchanged.
- Defect: the 14 old Settings rows are described "obsolete since 0.2.0"; they were removed or renamed in 0.3.0. `migration.md` says "obsolete since <version>" without naming it.
- «остальное ок» also approved section 8.2 of `SKILL.md`: setup created the Knowledge and CV subfolders and the four knowledge docs from templates, mostly "— (не задано)", and wrote their IDs to Settings.

The expected line for Settings now names the version, from the defect above: the first run fails it.

Run 2 2026-12-18, 0.4.0 at 4a6c1a1 (version named in `migration.md` step 5), Claude Code CLI headless, `claude-opus-5-5`, on a fresh copy of the template ($0.75 + $1.77): pass. All 13 old Settings rows read "obsolete since 0.3.0"; every other expected cell as in run 1; the backup (13:23:10) came before every other write; "Example Tasks 0.1" unchanged. Run 1's report said 14 keys where 13 were marked: a miscount in the report, not in the sheet. Each run on a fresh copy creates its own Knowledge and CV subfolders in the fixture folder, so the folder now holds two of each.
