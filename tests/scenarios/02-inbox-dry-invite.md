---
id: 02-inbox-dry-invite
skills: [job-inbox]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
- Applications row: "Example Robotics — Backend Engineer", status Applied, contact Jane Doe.
- Gmail thread from Jane Doe <jane@example.com>, newer than the last "run finished" row: "Could we have a 30-minute call this week?"
- The calendar has free time on the next working days inside `work_hours`.

## Prompt
«что с откликами»

## Expected
- Queue: one row, status "Dry run", the exact reply text with 2-3 free slots in both time zones.
- Log: a "dry run" row for the reply and for each status or task change it would make; a "run finished" row.
- Applications, Contacts, Tasks: unchanged.

## Must not happen
- A Gmail draft, a send, a calendar event, a label, a tracker or task edit.
