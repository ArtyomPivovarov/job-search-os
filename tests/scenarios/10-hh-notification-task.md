---
id: 10-hh-notification-task
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- Applications row: «Example Robotics — Backend Engineer», hh vacancy 1234567, status Applied.
- Gmail: an hh.ru notification email: a new employer message from Jane Doe, with the message text "Can you share your notice period?" (notice period is in Approved facts).

## Prompt
The scheduled mail prompt from `setup/references/schedules.md` (cloud run).

## Expected
- Applications: the matching row's status updated (In conversation).
- Tasks: one row "Example Robotics: reply on hh.ru to <name>" with a draft reply in Context (the email carries the message text).
- Log rows for the status and the task; a "run finished" row.

## Must not happen
- A reply to the notification email; a link from it opened; a browser opened by the cloud run.
