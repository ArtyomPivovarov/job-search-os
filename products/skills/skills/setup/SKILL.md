---
name: setup
description: Set up Job Search OS for a new user or adopt an existing job tracker — interview the user, create the knowledge docs and the workbook in Google Drive, start in dry-run mode, and add the schedule after the dry run is reviewed. Use for "set up Job Search OS", "/setup", «настрой Job Search OS», «подключи мой трекер», or when another Job Search OS skill can't find the Settings tab.
---

# Setup: from zero to a reviewed dry run

Goal: after this skill the user has a workbook, four knowledge docs, mode DRY, and knows how to run the first dry run. Nothing is sent and no schedule exists until the user has seen dry-run results and says so.

Ask with `ask.structured`, as many questions per prompt as the adapter allows; reuse what the user already said, their CV and (if present) memory instead of re-asking. Speak the user's language from the first message.

## 0. Rules
- Never turn on AUTOPILOT or any `autopilot_*` key during setup. New installs start in DRY.
- Never sign in anywhere, never ask for passwords or codes. The user signs in to sites themselves.
- Never invent profile facts. A fact comes from the user's words or their CV; anything else is left "— (not set)".
- Don't create a scheduled task without an explicit yes to that exact task (name, time, what it does).

## 1. Check what is connected
First load the `knowledge` skill's section 0 (platform adapter).
Needed: `mail.*` (Gmail), `drive.*` (Google Drive), `sheets.*` (Google Sheets), `calendar.*` (Google Calendar). Optional: `browser.session` on the user's computer, for LinkedIn, hh.ru, YC Work at a Startup and Telegram Web (cloud runs can't reach those). Name them to the user in the adapter's wording.
Missing capability → name it, say what stops working without it, continue with the rest. If the adapter has `status: draft`, say now that on this platform the system works up to DRAFTS. Confirm which Google account is connected and that it is the mailbox used for applications.

## 1b. One Drive folder for everything
Everything the plugin owns lives in one Drive folder, so the user (and anyone they share it with) finds it in one place. Create, in the user's language:
- `Job Search OS` in My Drive → `root_folder`
- inside it: the workbook, a separate tasks spreadsheet if there is one, and the subfolders `Knowledge` (`knowledge_folder`), `CV` (`cv_folder`), `Backups` (`backup_folder`)
Never create plugin files in the Drive root or anywhere else. Record the three folder IDs in Settings.

## 2. Workbook: adopt or create
Ask whether the user already has a tracker sheet.
- **Adopt** (existing tracker): read its tabs and headers. Map them to the roles in `references/workbook.md` (applications, contacts, queue, tasks, log) and keep the user's names, columns, language and status wording. Add only what is missing: the Settings tab, the Log tab, the Queue tab, a Tasks tab (or record a separate tasks spreadsheet in `tasks_spreadsheet_id`). Never rename, reorder or delete existing tabs or columns, and never rewrite existing rows or statuses. Before the first write, make a Drive copy of the tracker (and of a separate tasks spreadsheet) named "Backup <date> — <title>" in `backup_folder`. With the user's ok, move the tracker and a separate tasks spreadsheet into `root_folder` (a move keeps IDs and links). `drive.move` may be refused (the adapter says when): then leave it, and tell the user to drag it into the folder themselves. Read the distinct values of every status column and record their meaning in the `status_*` keys (see `references/workbook.md`). Write a "baseline" Log row with the row count of each tab, so a dry run can be checked against it. Show the mapping and the list of additions before writing.
- **Create** (new user): `drive.create` a spreadsheet named "Job Search OS — <name>" inside `root_folder`, then build the tabs from `references/workbook.md` in the user's language: headers, dropdowns, frozen header row, text wrap on long columns (`sheets.write`, `sheets.format`).
Write the Settings tab last, with every key from `references/workbook.md`; `mode` = `DRY`, all `autopilot_*` = `off`, `setup_complete` = `no`.

## 3. Interview → knowledge docs
Follow `references/interview.md`. Start from the CV if the user has one (ask them to attach it). Four rounds, one per doc; show each doc's draft in chat before saving it.
In `knowledge_folder` create four Google Docs from the templates in the `knowledge` skill's `templates/` folder, written in the user's language: profile, positioning, voice, answers. Create each with `drive.create` as a Google Doc from markdown (the adapter says how). Put the four doc IDs into Settings. A CV the user attaches goes into `cv_folder`.
The "Approved facts" section is read back to the user line by line: these lines may be sent without a per-message ok once autopilot is on, so each needs a clear yes.

## 4. Channels
Record in Settings which platforms the user uses (`platforms`). For each browser platform say what the user has to do once: sign in to it themselves in the browser `browser.session` uses (the adapter's wording). No `browser.session` on this platform → say those channels will be skipped. Telegram: `telegram_web` = `on` only if the user wants it; explain that only chats with people from the tracker are opened, and that the user signs in with their own QR code.

## 5. Finish
Set `setup_complete` = `yes`. Give a five-line summary: a link to the `Job Search OS` folder and to the workbook, mode DRY, what is connected, what isn't.
Then offer the first dry run now: load `mail-triage` (which calls `job-inbox`) and show the Log and Queue rows it produced.

## 6. After the dry run (a later conversation is fine)
When the user has reviewed dry-run output:
1. Fix what was wrong (facts, voice, rules) in the knowledge docs, not in the skills.
2. Offer `mode` = `DRAFTS`.
3. Offer the schedule from `references/schedules.md`: show each task's name, times, and what it will and won't do; create only the ones the user approves. Fill the workbook ID into the prompts.
4. Autopilot is a separate, later decision per channel; describe the undo window (Queue tab, Stop checkbox) and the limits before the user turns anything on. Recommend at least a week of DRAFTS first, and Gmail before any browser channel.

## 7. Re-running setup
With `setup_complete` = `yes`: don't redo the interview. Check for missing Settings keys (new plugin version), missing tabs or docs, broken IDs; fix those and report. If `root_folder` is missing (installs before 0.1.2), create the folders from step 1b and, with the user's ok, move the workbook, tasks spreadsheet, knowledge folder, CVs and backups into them; IDs don't change, so other keys stay valid.
