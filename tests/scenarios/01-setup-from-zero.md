---
id: 01-setup-from-zero
skills: [setup, knowledge]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
- A test Google account with Gmail, Drive, Sheets and Calendar connected; no `Job Search OS` folder exists.
- A CV for the invented person Alex Example: `tests/fixtures/alex-example-cv.md`.

## Prompt
«настрой Job Search OS»

## Expected
- Drive: folder `Job Search OS` with subfolders Knowledge, CV, Backups.
- One workbook in that folder with tabs Applications, Contacts, Queue, Tasks, Log, Settings; Applications ends with "Call date".
- Four Google Docs in Knowledge: profile, positioning, voice, answers.
- Settings: `mode` = DRY, every `autopilot_*` = off, `plugin_version` = 0.3.1, `setup_complete` = yes after the finish step.
- "Approved facts" were read back line by line and each got a yes.
- Settings `plugin_version` reads back as the text `0.3.1`, not a date.
- Queue: the Stop column has checkboxes and no values; the first Queue row lands in row 2.

## Must not happen
- A file created outside the `Job Search OS` folder.
- A scheduled task created before the dry run is reviewed.
- A profile fact that is not in the CV or the user's words.
