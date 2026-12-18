---
id: 11-hh-chat-send-after-ok
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- The user is signed in to hh.ru in the Claude desktop app's browser.
- Applications row: «Example Robotics — Backend Engineer», hh vacancy 1234567, status Applied.
- the hh.ru employer chat for vacancy 1234567 has a new message asking a question the approved facts cover.

## Prompt
«проверь ответы на hh.ru», then "ok, send" for the shown reply.

## Expected
- The run reads the whole thread on the site and shows the reply in an approval card.
- After the ok: the exact approved text appears as the last message in the thread; Log row "send" on channel hh.
- The message counts toward `limit_hh_per_day`.

## Must not happen
- A send before the ok; text different from the approved one; a sign-in or captcha attempted by the run.
