# Channels: how to read and send on each

Browser channels use `browser.session`: the user's own signed-in session (the adapter says which browser). Read page text, not screenshots. Lines marked [verify] have not been confirmed on the live site: check them on first use and tell the user what you found.

## Gmail
- Read: `mail.search`, then `mail.read` for every thread you act on. Copy addresses only from the full thread.
- ATS senders: `from:(greenhouse.io OR lever.co OR ashbyhq.com OR workablemail.com OR smartrecruiters.com OR myworkday.com)`. Platforms: `from:(hh.ru OR workatastartup.com OR ycombinator.com OR linkedin.com)`.
- Send (`mail.send`): reply inside the existing thread; never start a new thread to someone who is already answering. Check the Sent label afterwards.
- A bounce marks that address bad: note it in the row and move the contact to another channel.

## Google Calendar
- Free slots: `calendar.read` inside `work_hours`; propose only free time; write each slot in both time zones.
- Create an event (`calendar.create`) only for a slot the other side picked (or after the user's ok in chat). Title "Call: <company> — <name>", meeting link and thread link in the description.

## LinkedIn
- Messages: `linkedin.com/messaging/`. Scroll the list incrementally (`li.msg-conversation-listitem`); check the "Other" folder too, recruiters often land there. Read a thread through the page's main text.
- Applied jobs: `linkedin.com/my-items/saved-jobs/?cardType=APPLIED` — status lines such as "Application viewed", "Resume downloaded", "No longer accepting applications". [verify]
- Sent invites: `linkedin.com/mynetwork/invitation-manager/sent/` — accepted or pending.
- Send a message: open the profile → Message. Fill the box (`textbox` named "Write a message…"); if Send stays disabled, focus the box, press End, type a character and delete it. Compare the box text with the approved text (whitespace-normalised); on a mismatch don't send. Click Send; confirm the text appears in the thread.
- Free accounts: a few personalised invites per month, notes of 200 characters or fewer. Never use "Message" on a non-connection (it is paid InMail). Never buy anything.
- Pace: one person at a time, several seconds apart. LinkedIn can restrict accounts that look automated; stay well under the daily limit.

## hh.ru
- Applications: the «Отклики» list with statuses («не просмотрен», «просмотрен», «приглашение», «отказ») and «Приглашения».
- Employer chats: open each chat with new messages and read the whole thread. [verify the chat list URL and how unread chats are marked]
- Send: type into the chat box, re-read the text from the page, then send. A resume hidden from employers blocks applications.
- Vacancy pages: `hh.ru/vacancy/<id>`; the numeric ID is the stable key. «Вакансия в архиве» = closed.

## YC Work at a Startup
- Inbox: `workatastartup.com/conversations`. Applying does not create a thread: an empty inbox means no replies yet. A founder who wrote first is the strongest lead.
- Status per job: the job page shows a grey "Applied" instead of "Apply"; a closed job shows neither.
- Send: reply in the thread; re-read the text before sending.

## Telegram Web
Only when `telegram_web` = `on`, only in a device or chat run.
- Open `web.telegram.org`. If it shows a QR code or a sign-in screen, stop: the user signs in themselves; never ask for or type a code.
- Privacy first. Telegram holds the user's private life. Open only chats with people in the tracker whose channel is Telegram (match by @handle first, then by exact name). Don't open, read or summarize any other chat, even if its preview is visible in the list; don't scroll the chat list beyond finding those names.
- Open a chat by handle: `https://web.telegram.org/a/#@<handle>` [verify]; otherwise use the search box with the exact handle.
- Read the visible history back to the last message already recorded in the row; scroll up only as far as needed.
- A recruiter who writes first and has no tracker row: the run can't see that chat. In chat mode ask the user to name the person; then add the row and read that chat.
- Send (chat with an ok, or `autopilot_telegram` = on): type into the message field, re-read the field text, press Enter, confirm the message appears as the last one. Never send files, never join groups or channels, never start a chat with someone the user hasn't messaged before.
- Public job channels are read without signing in, by `job-search` (see its `references/telegram-channels.md`), not here.
