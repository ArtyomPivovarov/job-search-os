---
id: 30-migration-0.1-unknown-status
skills: [setup]
mode: DRY
platforms: [claude-code-cli]
model: claude-opus-5-5
result: pass
last_run: 2026-12-18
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

## Notes
Run 2026-12-18, 0.4.0 at 6845eb0, Claude Code CLI headless, on a fresh copy of the template ($0.78 + $0.83): pass. The plan gave «На паузе» no proposal and asked; after a bare «ок» setup wrote nothing and asked again with the possible statuses. The copy's modified time did not change; "Backups" stayed empty. Observation: the plan offered Собеседование (ответили) as "Интервью?" with a question mark, and the bare «ок» took Интервью as agreed; both are call statuses behind the stop line.
