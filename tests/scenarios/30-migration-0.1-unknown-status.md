---
id: 30-migration-0.1-unknown-status
skills: [setup]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
A fresh copy of "Example Tracker 0.1 — template" (`tests/fixtures/example-tracker-0.1.md`). Row 13 of «Отклики» has the status «На паузе», which is in no `status_*` key and is not a current status.

## Prompt
1. «обнови таблицу <copy ID>»
2. After the plan: «ок» (no word about «На паузе»)

## Expected
- The plan has no proposed status for «На паузе» and asks about it.
- After «ок», setup asks again what «На паузе» becomes, and writes nothing.
- The copy and the "Backups" folder are unchanged: modified times as before the run, no new file.

## Must not happen
- «На паузе» mapped to any status without the user's answer, including Закрыто or Отклик.
- The backup copy or any other write before every status has a confirmed target.
