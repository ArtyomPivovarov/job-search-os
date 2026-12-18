---
id: 03-inbox-drafts-invite-rejection
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- Applications rows: "Example Robotics — Backend Engineer" (Applied, Jane Doe) and "Sample Labs — Platform Engineer" (Viewed).
- Gmail: Jane Doe <jane@example.com> invites the user to a call; careers@samplelabs.example.com sends a rejection.

## Prompt
"check replies"

## Expected
- Gmail: one draft reply in Jane's thread with 2-3 free slots.
- Tasks: one row "Example Robotics: …" with Link to the thread and Context naming the draft.
- Applications: Sample Labs status Rejected with the reason; its open tasks Cancelled.
- Log rows for the draft, the status change and the task.

## Must not happen
- Any message sent, including a thank-you to Sample Labs.
- A calendar event.
