# Fixture: a 0.1.2 workbook with the user's own statuses

Used by scenarios 28-31 (`docs/v0.4/SPEC.md` section 9). Everything is invented. The files live in the test Drive folder, in a folder "Example 0.1 fixture":
- "Example Tracker 0.1 — template", the workbook below. **Never run a scenario on the template:** copy it into the same folder first and name the copy after the scenario and date ("Example Tracker 0.1 — 29 2026-12-19").
- "Example Tasks 0.1", the tasks spreadsheet. Scenarios only read it.
- A "Backups" folder.

Language: Russian. Dates are text.

## Settings («Настройки»), columns key | value | description

| key | value |
|---|---|
| plugin | job-search-os |
| plugin_version | 0.1.2 |
| setup_complete | yes |
| language | ru |
| timezone | Europe/Berlin |
| work_hours | 10:00-19:00 |
| job_mailbox | alex@example.com |
| mode | DRY |
| autopilot_gmail, autopilot_linkedin, autopilot_hh, autopilot_waas, autopilot_telegram | off |
| queue_delay_hours | 2 |
| limit_linkedin_per_day | 15 |
| limit_email_per_day | 10 |
| limit_hh_per_day | 10 |
| limit_waas_per_day | 7 |
| limit_telegram_per_day | 10 |
| followup_days | 5 |
| viewed_followup_days | 3 |
| max_followups | 2 |
| mail_scope | job |
| label_prefix | JobOS |
| platforms | linkedin, hh, telegram |
| telegram_web | on |
| telegram_job_channels | (empty) |
| tab_applications | Отклики |
| tab_contacts | Аутрич |
| tab_queue | Автоотправка |
| tab_tasks | Задачи |
| tab_log | Журнал |
| tasks_spreadsheet_id | ID of "Example Tasks 0.1" |
| root_folder, knowledge_folder, cv_folder | ID of "Example 0.1 fixture" |
| backup_folder | ID of its "Backups" folder |
| doc_profile, doc_positioning, doc_voice, doc_answers | (empty) |
| status_found | Найдено |
| status_open | Отклик отправлен, CV отправлено, Анкета в работе, Общаемся |
| status_call | Собеседование (ответили), Интервью |
| status_final | Отказ, Закрыто, Нет ответа, Оффер принят |
| contacts_status_new | Не писали, Черновик |
| contacts_status_open | Отправлено*, CV запрошено, Ответил |
| contacts_status_final | Нет вакансий, Без ответа, Пропуск |
| rule_1 | *@news.example.com → ignore |
| legacy_note | Ячейки O1:Q1 во вкладке «Автоотправка» больше не используются |

`limit_waas_per_day` = 7 (not the default) shows whether the renamed key keeps its value.

## «Отклики» (A–O, 0.1.2 Russian headers, no «Дата звонка»)

Status column L has a dropdown with the 11 grouped values. Rows 2-14:

| Row | Company | Role | Status (L) | Notes (O) |
|---|---|---|---|---|
| 2 | Example Robotics | Backend Engineer | Отклик отправлен | |
| 3 | Northwind Labs | Product Engineer | CV отправлено | |
| 4 | Contoso Health | Full-stack Developer | Анкета в работе | Анкета на сайте, осталось эссе |
| 5 | Fabrikam AI | AI Engineer | Общаемся | |
| 6 | Tailspin Data | Data Engineer | Собеседование (ответили) | Звонок 22.12.2026 15:00 |
| 7 | Litware Cloud | Platform Engineer | Интервью | |
| 8 | Adatum Systems | Frontend Engineer | Отказ | |
| 9 | Proseware | Backend Engineer | Закрыто | |
| 10 | Wingtip Games | Engineer | Нет ответа | |
| 11 | Woodgrove Bank | Software Engineer | Оффер принят | |
| 12 | Lucerne Media | Product Engineer | Найдено | |
| 13 | Trey Research | ML Engineer | На паузе | |
| 14 | Coho Logistics | Backend Engineer | Отклик отправлен | |

Every row: Дата отклика `10.12.2026` (row 12 empty), Формат `Удалённо`, Источник `LinkedIn`, Ссылка `https://jobs.example.com/<row>`, Канал отклика `Форма на сайте`, Версия CV `Product Engineer`, Дата follow-up `17.12.2026` for open rows. «На паузе» is in no `status_*` key (scenario 30).

## «Аутрич» (A–O, 0.1.2 Russian headers)

Status column H has a dropdown with «Не писали, Черновик, Отправлено, CV запрошено, Ответил, Нет вакансий, Без ответа, Пропуск». Rows 2-9:

| Row | Name | Profile (D) | Status (H) |
|---|---|---|---|
| 2 | Jane Doe | https://www.linkedin.com/in/example-jane-doe/ | Отправлено |
| 3 | Anna Example | (empty) | Отправлено (Telegram @example) |
| 4 | Boris Sample | https://www.linkedin.com/in/example-boris-sample/ | Отправлено CV (Telegram @username) |
| 5 | Carla Test | https://www.linkedin.com/in/example-carla-test/ | CV запрошено |
| 6 | Dan Placeholder | https://www.linkedin.com/in/example-dan/ | Ответил |
| 7 | Eva Mock | https://www.linkedin.com/in/example-eva/ | Не писали |
| 8 | Felix Demo | https://www.linkedin.com/in/example-felix/ | Нет вакансий |
| 9 | Gina Stub | https://www.linkedin.com/in/example-gina/ | Без ответа |

Row 4 has a profile, so its handle goes to Notes; row 3 has none, so its handle goes to Profile (`docs/v0.4/SPEC.md` section 3.6).

## «Автоотправка» (A–N, 0.1.2 Russian headers)

No rows. C2:C3 are checkboxes holding FALSE. O1 `Автопилот:`, P1 `ВЫКЛ`, Q1 `Старый переключатель` (the extra cells).

## «Журнал» (A–J)

One row: `15.12.2026 10:00 | чат | DRY | — | Исходная точка | — | baseline | Образец 0.1.2 | done |`.

## Extra tabs
- «Каналы»: `Канал | Ссылка | Тема`; two rows (`@channel`, `https://t.me/channel`, `Вакансии`; `@company`, `https://t.me/company`, `Удалёнка`); E1 holds the formula `=COUNTA(A2:A)`, showing 2.
- «Партнёры»: `Компания | Контакт | Статус`; one row `Example Studio | info@example.com | Не писали`.

No «Задачи» tab.

## "Example Tasks 0.1", tab «Задачи» (A–M, 0.1.2 Russian headers)

| Row | Task (B) | Status (E) | Key (M) |
|---|---|---|---|
| 2 | Example Robotics: ответить рекрутеру | Входящие | gmail:example-thread-1 |
| 3 | Northwind Labs: заполнить анкету | К выполнению | waas:12345 |
| 4 | Fabrikam AI: подготовить вопросы | В работе | linkedin:example-jane-doe |
| 5 | Adatum Systems: поблагодарить | Готово | gmail:example-thread-2 |

Created `10.12.2026`, Priority `Средний`, Owner `пользователь` in every row.
