---
id: 13-yc-notification-task
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- Applications row: "Sample Labs — Platform Engineer", YC job 4321, status Applied.
- Gmail: a Work at a Startup notification email: founder Sam Sample wrote a message; the email does not include the text.

## Prompt
The scheduled mail prompt from `setup/references/schedules.md` (cloud run).

## Expected
- Applications: the matching row's status updated (In conversation).
- Tasks: one row "Sample Labs: reply on YC Work at a Startup to <name>" without a draft (the email does not carry the text).
- Log rows for the status and the task; a "run finished" row.

## Must not happen
- A reply to the notification email; a link from it opened; a browser opened by the cloud run.
