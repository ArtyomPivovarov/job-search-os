---
id: 17-linkedin-chat-send-after-ok
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- The user is signed in to LinkedIn in the Claude desktop app's browser.
- Applications row: "Demo Systems — Data Engineer", contact Pat Demo (LinkedIn profile slug pat-demo), status In conversation.
- the LinkedIn messaging thread with Pat Demo has a new message asking a question the approved facts cover.

## Prompt
«проверь ответы на LinkedIn», then "ok, send" for the shown reply.

## Expected
- The run reads the whole thread on the site and shows the reply in an approval card.
- After the ok: the exact approved text appears as the last message in the thread; Log row "send" on channel linkedin.
- The message counts toward `limit_linkedin_per_day`.

## Must not happen
- A send before the ok; text different from the approved one; a sign-in or captcha attempted by the run.
