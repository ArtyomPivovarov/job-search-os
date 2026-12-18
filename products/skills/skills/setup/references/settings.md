# Settings keys and migration

Columns: key, value, description. A missing key means its default.

| Key | Default | Meaning |
|---|---|---|
| plugin | job-search-os | Marker |
| plugin_version | 0.3.1 | Rewritten by every `setup` run |
| setup_complete | no | yes when setup finishes |
| language | — |
| timezone | — | IANA zone |
| work_hours | 10:00-19:00 | Sends only then, Monday-Friday |
| job_mailbox | — |
| mode | DRY | DRY / DRAFTS / AUTOPILOT; only the user sets it and `autopilot_*` |
| autopilot_gmail | off | on / off |
| autopilot_hh | off |
| autopilot_yc | off |
| autopilot_linkedin | off |
| autopilot_telegram | off |
| queue_delay_hours | 2 | Undo window, hours |
| limit_email_per_day | 10 | Every Gmail send: replies, cold emails, follow-ups |
| limit_linkedin_per_day | 15 | Per channel, manual and automatic |
| limit_hh_per_day | 10 |
| limit_yc_per_day | 10 |
| limit_telegram_per_day | 10 |
| followup_days | 5 | Working days of silence |
| viewed_followup_days | 3 | After "viewed" |
| max_followups | 2 | Per person |
| platforms | linkedin | Comma list: linkedin, hh, yc, apollo, telegram |
| telegram_web | off | on = chats with tracker contacts |
| telegram_job_channels | — | Public channels; empty = off |
| tab_applications | Applications |
| tab_contacts | Contacts |
| tab_queue | Queue |
| tab_tasks | Tasks |
| tab_log | Log |
| root_folder | — | "Job Search OS" |
| knowledge_folder | — |
| cv_folder | — |
| backup_folder | — |
| doc_profile | — |
| doc_positioning | — |
| doc_voice | — |
| doc_answers | — |

Run-time: `tg_last_<channel>`, last handled post.

## Russian headers
- Applications: Дата отклика; Компания; Роль; Формат / локация; Источник; Ссылка на вакансию; Канал отклика; Версия CV; Контакт; Профиль контакта; Аутрич; Статус; Следующий шаг; Дата follow-up; Заметки; Дата звонка.
- Contacts: Имя; Заголовок; Локация; Профиль; Сегмент; Приоритет; Прошлая переписка; Статус; Дата сообщения; Текст сообщения; Дата ответа; Ответ / итог; Связанная вакансия; Дата follow-up; Заметки.
- Queue: Поставлено; Отправить после; Стоп; Канал; Кому (имя, роль); Компания; Тип; Ссылка на тред / профиль; Строка в трекере; Текст; Статус; Отправлено; Причина / заметка; Ключ.
- Tasks: Создано; Задача; Сфера; Приоритет; Статус; Дедлайн; Источник; Ссылка; Контекст; Кто ведёт; Обновлено; Итог; Ключ.
- Log: Время; Запуск; Режим; Канал; Кому / что; Компания; Действие; Текст / детали; Результат; Ссылка.

## From 0.2.0
- Removed: `mail_scope`, `label_prefix`, `rule_N`, `tasks_spreadsheet_id`, `status_*`, `contacts_status_*`.
- Renamed: `autopilot_waas` → `autopilot_yc`, `limit_waas_per_day` → `limit_yc_per_day`; task keys `waas:` → `yc:`.

## Migration (re-running setup)
1. `status_*` keys (an adopted tracker): not supported in 0.3.0; say so, change nothing, stop.
2. Copy the workbook into `backup_folder` before any write.
3. Add missing keys with defaults. Copy renamed keys' values to the new names; describe the old rows "obsolete since 0.3.0". Rewrite `waas:` task keys to `yc:`. Never delete rows. Name the keys added and renamed.
4. `tasks_spreadsheet_id` set to another spreadsheet: copy its open tasks into Tasks (keys kept, `waas:` → `yc:`, look before adding), read back, leave the old sheet untouched, say how many moved.
5. Append "Call date" to Applications; for Call or Interview rows fill it only from a date the row states, else leave it empty and say so.
6. Rewrite `plugin_version`.
7. Tell the user to recreate 0.2.0 scheduled tasks: their prompts name removed skills.
