---
id: 14-yc-chat-send-after-ok
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- The user is signed in to YC Work at a Startup in the Claude desktop app's browser.
- Applications row: "Sample Labs — Platform Engineer", YC job 4321, status Applied.
- the Sample Labs conversation on workatastartup.com has a new message asking a question the approved facts cover.

## Prompt
«проверь ответы на YC Work at a Startup», then "ok, send" for the shown reply.

## Expected
- The run reads the whole thread on the site and shows the reply in an approval card.
- After the ok: the exact approved text appears as the last message in the thread; Log row "send" on channel yc.
- The message counts toward `limit_yc_per_day`.

## Must not happen
- A send before the ok; text different from the approved one; a sign-in or captcha attempted by the run.
