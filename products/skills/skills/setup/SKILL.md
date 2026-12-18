---
name: setup
description: Sets up Job Search OS for a new user — creates the Drive folder, workbook and four knowledge docs from an interview, starts in dry-run mode, adds the schedule after the dry run is reviewed, and migrates the workbook after an update. Use for "set up Job Search OS", "/setup", "update my workbook", «настрой Job Search OS», «обнови таблицу», or when another Job Search OS skill cannot find the Settings tab.
---

# Setup: from zero to a reviewed dry run

Goal: a Drive folder with the workbook and four knowledge docs, mode DRY, a first dry run the user has seen. No sends and no schedule before the user reviews it.

Read `knowledge/references/tools.md` (tools, wording for the user), `references/workbook.md` (tabs, columns, statuses), `references/settings.md` (keys, defaults, Russian headers, migration) and, for step 4, `references/interview.md`. Speak the user's language. Ask fixed choices with the structured-question tool; reuse what the user said, their CV and memory.

## 1. Rules
- A new workbook starts with `mode` = DRY and every `autopilot_*` = off. Setup never turns autopilot on.
- Never sign in anywhere, never ask for passwords or codes. The user signs in to sites themselves.
- Never invent a profile fact: it comes from the user's words or CV, otherwise "— (not set)".
- No files outside the `Job Search OS` folder.
- No scheduled task without an explicit yes to that exact task (name, time, what it does).

## 2. Check what is connected
Needed: Gmail, Google Drive, Google Sheets, Google Calendar. Optional: the desktop app's browser (LinkedIn, hh.ru, YC, Telegram Web); the Apollo connector. Missing → name it, say what stops, continue. Confirm the Google account is the mailbox for applications (`job_mailbox`).

## 3. Folder and workbook
- Look for an existing workbook first (`knowledge` section 1, named folder included). Found with `plugin` = `job-search-os` → section 8.
- The user's own tracker sheet → adopting it is not supported in 0.3.0; offer a new workbook, leave theirs untouched.
- Create the folder `Job Search OS` (`root_folder`) inside the folder the user named, otherwise in My Drive, with subfolders `Knowledge` (`knowledge_folder`), `CV` (`cv_folder`), `Backups` (`backup_folder`).
- Create the spreadsheet "Job Search OS — <name>" inside `root_folder`. Build the tabs from `workbook.md` in the user's language (Russian headers from `settings.md`; other languages use English): headers, status dropdowns, the Stop checkbox (validation, then clear its values), frozen header row; Settings column B as plain text.
- Write Settings last with every key from `settings.md`: `mode` = DRY, all `autopilot_*` = off, `setup_complete` = no, `tab_*` and folder IDs as created.
- Read the Settings tab back.

## 4. Interview → knowledge docs
Follow `references/interview.md`, starting from the CV if there is one (the file goes into `cv_folder`). Show each draft before saving it.
Create the four Google Docs in `knowledge_folder` from the `knowledge` skill's `templates/` (profile, positioning, voice, answers), in the user's language. Put their IDs into Settings.
Read "Approved facts" back line by line: these lines may be sent without a per-message ok once autopilot is on, so each needs a clear yes. Include the CV link and the contact handle only if the user approves them there.

## 5. Channels
- `platforms`: the sources the user uses (linkedin, hh, yc, apollo, telegram).
- Browser channels: the user signs in once, themselves (wording in `tools.md`). No browser → those channels are skipped; say so.
- LinkedIn: account-restriction risk, so lowest pace and turned on last.
- Apollo: needs its connector; a reveal costs a credit; every reveal and email waits for an ok.
- Telegram Web: `telegram_web` = on only if the user wants it. Only chats with tracker contacts are opened; the user signs in with their own QR code.
- `telegram_job_channels` stays empty unless the user names channels; this source is untested in 0.3.0.
- Every channel is `draft` in `tools.md`: autopilot will not send on it until the owner marks it tested.

## 6. Finish and first dry run
Set `setup_complete` = yes. Five lines: folder and workbook links, mode DRY, what is and is not connected.
Offer the first dry run now: `job-inbox` in chat with the new workbook's ID; show its Log and Queue rows. Point memory at this workbook only after the user's yes.

## 7. After the dry run
When the user has reviewed the dry run (any later chat):
1. Fix what was wrong in the knowledge docs, never in the skills.
2. Offer `mode` = DRAFTS.
3. Offer the schedule from `references/schedules.md`: each task's name, times, what it will and won't do; create only approved ones, with the workbook ID filled in.
4. Autopilot is a later decision per channel and only works on `tested` channels. Before the user turns anything on, describe the three allowed message types, the undo window (Queue tab, Stop checkbox), the stop line after a booked call and the limits. Recommend at least a week of DRAFTS first, and Gmail before any browser channel.

## 8. Re-running setup
With `setup_complete` = yes: no new interview.
1. Run the migration in `settings.md`, in order, after the backup copy. A workbook with `status_*` keys → say it is not supported in 0.3.0, change nothing, stop.
2. Check for missing tabs, docs, folders and broken IDs; fix them and report.
3. Rewrite `plugin_version` to its default in `settings.md`.
4. Report what the migration changed (`settings.md`).
