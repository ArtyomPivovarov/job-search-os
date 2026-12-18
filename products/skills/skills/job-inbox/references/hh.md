# hh.ru messages

Browser, the user's own session. Read page text, not screenshots. A sign-in page, captcha or rate-limit page → skip hh.ru for this run, one Log row, report it. Lines marked [verify] are unconfirmed: check them on first use and tell the user what you found.

## Learn of a message
- Notification emails from hh.ru (`gmail.md`): invitation, rejection, viewed, a new employer message.
- The «Отклики» list with statuses («не просмотрен», «просмотрен», «приглашение», «отказ») and «Приглашения».

## Read
- Open each employer chat with new messages and read the whole thread. [verify the chat list URL and how unread chats are marked]
- Match the row by vacancy ID: `hh.ru/vacancy/<id>`; the numeric ID is the key (`hh:<vacancy id>`).
- «Вакансия в архиве» → status Closed.
- Status changes in «Отклики» update the row: «просмотрен» → Viewed, «приглашение» → handle as a call invitation, «отказ» → Rejected.

## Send
- Type into the chat box, re-read the text from the page, compare it with the approved text; a mismatch → do not send.
- Send, then confirm the message appears in the thread.
- Count it against `limit_hh_per_day`.

## Skip
- Vacancy recommendations and other hh.ru marketing.
- Chats with no tracker row unless the user names them.
- A resume hidden from employers blocks applications: tell the user, change nothing.
