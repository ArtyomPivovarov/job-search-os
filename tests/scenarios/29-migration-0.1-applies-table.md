---
id: 29-migration-0.1-applies-table
skills: [setup]
mode: DRY
platforms: []
model:
result: not run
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
- Settings: `plugin_version` = 0.4.0; `autopilot_yc` = off and `limit_yc_per_day` = 7 added; the `waas` rows, `status_*`, `contacts_status_*`, `mail_scope`, `label_prefix`, `rule_1` and `tasks_spreadsheet_id` still present, described as obsolete; `legacy_note` unchanged; `mode` DRY, every `autopilot_*` off.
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
