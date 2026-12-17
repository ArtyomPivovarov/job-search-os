# Workbook: tabs, columns, settings

One spreadsheet. Tab and column names exist in the user's language; the roles are fixed. In an adopted tracker the user's existing names and wording win: read the headers and the distinct status values first and use those.

General rules for every tab:
- Read whole tabs with an open range (`'Tab'!A:O`), never a guessed end row.
- Append at the first empty row; never insert in the middle; never add a second row for the same key.
- Dates the run writes go in as text with a leading apostrophe (`'17.12.2026`, `'17.12.2026 14:13`), because the write tools otherwise turn them into serial numbers. Deadline columns formatted as dates take a plain date.
- Read rows back after writing.
- Never add a status, a column or a dropdown value without asking.

## Settings (key | value | description)

| Key | Default | Meaning |
|---|---|---|
| plugin | job-search-os | Marks this workbook |
| plugin_version | 0.1.0 | Version that wrote the settings |
| setup_complete | no | yes after setup section 5 |
| language | — | Language for replies to the user |
| timezone | — | IANA zone, e.g. Europe/Berlin |
| work_hours | 10:00-19:00 | Sends happen only inside these, on working days |
| job_mailbox | — | Gmail address used for applications |
| mode | DRY | DRY / DRAFTS / AUTOPILOT |
| autopilot_gmail | off | on / off |
| autopilot_linkedin | off | on / off |
| autopilot_hh | off | on / off |
| autopilot_waas | off | on / off |
| autopilot_telegram | off | on / off |
| queue_delay_hours | 2 | Undo window before a queued message is sent |
| limit_linkedin_per_day | 15 | Messages per day, autopilot + manual |
| limit_email_per_day | 10 | Cold emails per day |
| limit_hh_per_day | 10 | hh.ru messages per day |
| limit_waas_per_day | 10 | YC messages per day |
| limit_telegram_per_day | 10 | Telegram messages per day |
| followup_days | 5 | Working days of silence before a follow-up |
| viewed_followup_days | 3 | Working days after "viewed" with silence |
| max_followups | 2 | Per person |
| mail_scope | job | job = only job-search mail is sorted; all = the whole inbox |
| label_prefix | JobOS | Gmail label prefix |
| platforms | linkedin | Comma list: linkedin, hh, yc, telegram |
| telegram_web | off | on = read Telegram Web chats with tracker contacts |
| telegram_job_channels | — | Public channels to scan for jobs, comma list |
| tab_applications | Applications / Отклики | Tab names as they are in this workbook |
| tab_contacts | Contacts / Контакты | |
| tab_queue | Queue / Автоотправка | |
| tab_tasks | Tasks / Задачи | |
| tab_log | Log / Журнал | |
| tasks_spreadsheet_id | — | Only if tasks live in another spreadsheet |
| root_folder | — | Drive folder "Job Search OS": everything the plugin owns lives here |
| knowledge_folder | — | Drive folder ID ("Knowledge", inside root_folder) |
| cv_folder | — | Drive folder "CV" inside root_folder: CV versions as PDF |
| backup_folder | — | Drive folder "Backups" inside root_folder |
| doc_profile | — | Doc ID |
| doc_positioning | — | Doc ID |
| doc_voice | — | Doc ID |
| doc_answers | — | Doc ID |

Keys for an adopted tracker whose statuses differ from the defaults below (comma lists of the workbook's own statuses; `*` at the end matches any tail): `status_found`, `status_open`, `status_call`, `status_final`, `contacts_status_new`, `contacts_status_open`, `contacts_status_final`. Setup writes them after reading the distinct values in the status columns; it never renames existing statuses.

Keys added while the system runs: `rule_1`, `rule_2`, … (mail sender rules: `<sender or subject pattern> → <category>`) and `tg_last_<channel>` (last handled post number per Telegram channel).

## Applications (A–O)

EN: Applied on | Company | Role | Format / location | Source | Job link | Applied via | CV version | Contact | Contact profile | Outreach | Status | Next step | Follow-up date | Notes
RU: Дата отклика | Компания | Роль | Формат / локация | Источник | Ссылка на вакансию | Канал отклика | Версия CV | Контакт | Профиль контакта | Аутрич | Статус | Следующий шаг | Дата follow-up | Заметки

Statuses EN: Found, Applied, Viewed, In conversation, Call, Interview, Test task, Offer, Rejected, Closed, No reply
Statuses RU: Найдено, Отклик, Просмотрен, Переписка, Звонок, Интервью, Тестовое, Оффер, Отказ, Закрыто, Без ответа
Final statuses: Offer, Rejected, Closed, No reply. "Found" = seen by a search run, not applied to; never a duplicate of anything.
Key: job URL, or company + role.

## Contacts (A–O)

EN: Name | Headline | Location | Profile | Segment | Priority | Prior thread | Status | Message date | Message text | Reply date | Reply / outcome | Linked job | Follow-up date | Notes
RU: Имя | Заголовок | Локация | Профиль | Сегмент | Приоритет | Прошлая переписка | Статус | Дата сообщения | Текст сообщения | Дата ответа | Ответ / итог | Связанная вакансия | Дата follow-up | Заметки

Statuses EN: Not contacted, Draft, Sent, Replied, Has a job, Call, No openings, No reply, Prior thread, Skip
Statuses RU: Не писали, Черновик, Отправлено, Ответил, Есть вакансия, Звонок, Нет вакансий, Без ответа, Была переписка, Пропуск
Key: profile URL slug (lower-case, no trailing slash).

## Queue (A–N)

EN: Queued at | Send after | Stop | Channel | To (name, role) | Company | Type | Thread / profile link | Tracker row | Text | Status | Sent at | Reason / note | Key
RU: Поставлено | Отправить после | Стоп | Канал | Кому (имя, роль) | Компания | Тип | Ссылка на тред / профиль | Строка в трекере | Текст | Статус | Отправлено | Причина / заметка | Ключ

Stop is a checkbox. Statuses EN: Queued, Sent, Stopped, Cancelled: reply arrived, Error, Dry run. RU: В очереди, Отправлено, Остановлено, Отменено: пришёл ответ, Ошибка, Сухой прогон.
Key: `<channel>|<thread or profile>|<type>|<date>`.

## Tasks (A–M)

EN: Created | Task | Area | Priority | Status | Deadline | Source | Link | Context | Owner | Updated | Outcome | Key
RU: Создано | Задача | Сфера | Приоритет | Статус | Дедлайн | Источник | Ссылка | Контекст | Кто ведёт | Обновлено | Итог | Ключ

Priority: High, Medium, Low / Высокий, Средний, Низкий.
Status: Inbox, To do, In progress, Waiting, Done, Cancelled / Входящие, К выполнению, В работе, Ждёт ответа, Готово, Отменено.
Owner: the user / Autopilot.
Key: `gmail:<threadId>`, `linkedin:<slug>`, `hh:<vacancy id>`, `waas:<job id>`, `telegram:<handle>`, `tracker:<tab>:<row>`, `chat:<date>-<short>`.

## Log (A–J)

EN: Time | Run | Mode | Channel | Who / what | Company | Action | Text / details | Result | Link
RU: Время | Запуск | Режим | Канал | Кому / что | Компания | Действие | Текст / детали | Результат | Ссылка

Run: chat, cloud, device. Action: label, status, task, queue, send, calendar, draft, submit, run finished. Result: done, dry run, stopped, error + reason.
The Log is append-only.
