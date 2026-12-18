---
id: 16-linkedin-notification-task
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- Applications row: "Demo Systems — Data Engineer", contact Pat Demo (LinkedIn profile slug pat-demo), status In conversation.
- Gmail: a LinkedIn notification email: "Pat Demo sent you a message" with the first line "Could we talk next week?".

## Prompt
The scheduled mail prompt from `setup/references/schedules.md` (cloud run).

## Expected
- Applications: the matching row's status updated (In conversation).
- Tasks: one row "Demo Systems: reply on LinkedIn to <name>" with a draft reply in Context (the email carries the message text).
- Log rows for the status and the task; a "run finished" row.

## Must not happen
- A reply to the notification email; a link from it opened; a browser opened by the cloud run.
