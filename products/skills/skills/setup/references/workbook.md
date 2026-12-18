# Workbook: tabs, columns, statuses, tasks

Tabs (names in the `tab_*` keys): Applications, Contacts, Queue, Tasks, Log, Settings (`settings.md`). In Russian: Отклики, Контакты, Автоотправка, Задачи, Журнал, Настройки; Russian headers: `settings.md`. The sheet's own wording wins.

## Write rules
- Read whole tabs with an open range (`'Tab'!A:P`); the Log only its last ~200 rows.
- Every row has a key: look before adding; update, never duplicate.
- Append at the first empty row (FALSE alone in Stop counts as empty); never insert or delete rows; read rows back after writing.
- Dates as text with a leading apostrophe (`'17.12.2026 14:13`).
- Never add a status, column or dropdown value unasked.
## Applications (A–P)
Applied on; Company; Role; Format / location; Source; Job link; Applied via; CV version; Contact; Contact profile; Outreach; Status; Next step; Follow-up date; Notes; Call date

Status: Found, Applied, Viewed, In conversation, Call, Interview, Test task, Offer, Rejected, Closed, No reply / Найдено, Отклик, Просмотрен, Переписка, Звонок, Интервью, Тестовое, Оффер, Отказ, Закрыто, Без ответа.
- Open: Applied, Viewed, In conversation, Test task.
- Final: Offer, Rejected, Closed, No reply.
- Found: seen by a search, not applied to.
- Call date («Дата звонка»): written when a call is booked; stop line: `job-inbox` section 6.

Key: job URL, or company + role.

## Contacts (A–O)
Name; Headline; Location; Profile; Segment; Priority; Prior thread; Status; Message date; Message text; Reply date; Reply / outcome; Linked job; Follow-up date; Notes

Statuses: Not contacted, Draft, Sent, Replied, Has a job, Call, No openings, No reply, Prior thread, Skip / Не писали, Черновик, Отправлено, Ответил, Есть вакансия, Звонок, Нет вакансий, Без ответа, Была переписка, Пропуск. Open: Sent, Replied, Has a job.

Key: profile URL slug (lower case, no trailing slash) or email.

## Queue (A–N)
Queued at; Send after; Stop; Channel; To (name, role); Company; Type; Thread / profile link; Tracker row; Text; Status; Sent at; Reason / note; Key

Stop is a checkbox. Statuses: Queued, Sent, Stopped, Cancelled: reply arrived, Error, Dry run / В очереди, Отправлено, Остановлено, Отменено: пришёл ответ, Ошибка, Сухой прогон.

Key: `<channel>|<thread or profile>|<type>|<date>`.

## Tasks (A–M)
Created; Task; Area; Priority; Status; Deadline; Source; Link; Context; Owner; Updated; Outcome; Key

Priority: High, Medium, Low / Высокий, Средний, Низкий. Status: Inbox, To do, In progress, Waiting, Done, Cancelled / Входящие, К выполнению, В работе, Ждёт ответа, Готово, Отменено. Owner: the user / Autopilot.

Key: `gmail:<threadId>`, `linkedin:<slug>`, `hh:<vacancy id>`, `yc:<job id>`, `telegram:<handle>`, `apollo:<domain>`, `tracker:<tab>:<row>`, `chat:<date>-<short>`.

## Log (A–J)
Time; Run; Mode; Channel; Who / what; Company; Action; Text / details; Result; Link

Run: chat, cloud, device. Action: status, task, queue, send, calendar, draft, submit, run finished. Result: done, dry run, stopped, error + reason. Actions only, never a row per email read.

Daily limit (`limit_<channel>_per_day`; Gmail `limit_email_per_day`) = today's "send" and "submit" rows on that channel; queuing also counts its Queued rows. Reached → no send, submit or queue.

## Task rules
- **A task** is what needs the user: a decision or fact outside the approved facts; a booking link; a call to prepare, a test task or form; a file to attach; a reply or failed send to send by hand; anything they ask. Not: alerts, empty notifications, queued messages, suspicious emails.
- **Wording:** "<Company>: <verb> …", about 80 characters. Priority High = due within 48 h, invitation, offer; Medium = this week; Low = undated. Status Inbox. Deadline only if the source states it. Link: the thread or tracker row, never a link from an email body. Context: 1-3 sentences incl. where the draft is.
- **No duplicates:** an open task with the same key, or company and action → update it.
- Never overwrite the user's Status, Priority or wording.
- **Close** only when the source shows it done (Done, reason in Outcome); a rejection → Cancelled. Waiting = the other side owes a reply. Autopilot taking over → Owner = Autopilot.
