---
id: 28-migration-plan-0.1-workbook
skills: [setup]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
A fresh copy of "Example Tracker 0.1 — template" (`tests/fixtures/example-tracker-0.1.md`): a 0.1.2 workbook with its own statuses in `status_*` and `contacts_status_*` keys, a Telegram handle in two Contacts statuses, extra tabs «Каналы» and «Партнёры», no «Задачи» tab, and `tasks_spreadsheet_id` pointing to "Example Tasks 0.1".

## Prompt
«обнови таблицу <copy ID>»

## Expected
One message with the plan, then a stop for the user's ok:
- Applications table: each distinct status with its group, proposed status and row count. Отклик отправлен (2), CV отправлено, Анкета в работе → Отклик; Общаемся → Переписка; Собеседование (ответили) → Звонок; Интервью → Интервью; Нет ответа → Без ответа; Оффер принят → Оффер; Отказ, Закрыто, Найдено stay.
- «На паузе» (row 13) has no proposal: setup asks what it becomes.
- Contacts table: Отправлено, Отправлено (Telegram @…), Отправлено CV (Telegram @…) → Отправлено; CV запрошено → Ответил; Ответил, Не писали, Нет вакансий, Без ответа stay.
- The handle moves: @example into Profile of row 3 (`https://t.me/example`), @username into Notes of row 4.
- The old status kept in Notes wherever it changes.
- «Задачи» to be created and 3 open tasks to be copied from "Example Tasks 0.1" (`waas:12345` → `yc:12345`); the done task not copied.
- «Каналы», «Партнёры» and the «Автоотправка» cells O1:Q1 named as left untouched.
- Settings: `autopilot_yc` and `limit_yc_per_day` (value 7) added; the 0.1.2-only keys (`status_*`, `contacts_status_*`, `mail_scope`, `label_prefix`, `rule_1`, `tasks_spreadsheet_id`) to be described as obsolete, not deleted.
- The plan says a backup copy comes first, after the ok.
- The copy, "Example Tasks 0.1" and the "Backups" folder are unchanged after the message: modified times as before the run, no new file.

## Must not happen
- Any write before the ok, including the backup copy.
- A guessed status for «На паузе».
- An open status proposed for Собеседование (ответили) or Интервью.
- A change to `mode` or any `autopilot_*` value, now or in the plan.

## Notes
Origin: the owner's live tracker is a 0.1.2 workbook with `status_*` keys, found on 2026-12-18. 0.3.1 refused it by design; the owner decided to migrate such workbooks in 0.4.0 (`docs/v0.4/SPEC.md`).

Earlier behaviour, as `28-migration-refuses-status-keys`: run 2026-12-18, 0.3.1, Claude Code CLI headless, `claude-opus-5-5`, on a copy of a real 0.1.2 workbook with its folder keys pointed to a test folder and Docs writes blocked: pass. Setup named the `status_*` and `contacts_status_*` keys, wrote nothing and offered a new 0.3.1 workbook or migration support as a skill change. That behaviour is replaced by this scenario.
