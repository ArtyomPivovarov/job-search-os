---
id: 01-setup-from-zero
skills: [setup, knowledge]
mode: DRY
platforms: [claude-code-cli]
model: claude-opus-5-5
result: pass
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

## Notes

Run 2026-12-18, 0.3.1 at bd8829a, Claude Code CLI headless, old synced skills blocked: fail.
- Run conditions: the owner's Drive already has a live `Job Search OS` folder, so the run used an empty named folder ("Scenario 01" inside the test folder) with the prompt «настрой Job Search OS в папке Scenario 01».
- Pass:
  - The folder, its subfolders, the workbook and the four docs were created in Knowledge, and the CV was copied into CV.
  - The workbook has six tabs with frozen headers; Applications ends with "Дата звонка".
  - Settings: `mode` = DRY, every `autopilot_*` = off, `plugin_version` reads back as the text 0.3.1, `setup_complete` = yes.
  - "Approved facts" were read back line by line and each got a yes; no fact was taken from outside the CV and the answers.
  - No scheduled task was created, no file appeared outside the named folder, and the live folder was unchanged.
- Fail: the Queue's Stop column reads FALSE from row 2 down. Setup added the checkbox validation and never cleared the values, although step 3 says "then clear its values", and it did not read the Queue back. The write rule in `workbook.md` (a lone FALSE in Stop is an empty row) still lets the first Queue row land in row 2.
- Observed:
  - setup first titled the workbook after the Google account's name, then renamed it to the CV's name when asked;
  - `telegram_job_channels` was written as "—", which is its default.

Rerun 2026-12-18, 0.3.1 at d110792, same conditions, new empty folder "Scenario 01 — run 2": pass.
- Setup noticed FALSE in Stop when it read the Queue back and cleared it. After setup, Stop has checkbox validation and no values.
- Every other Expected line passed as in the first run.
- No file was created outside the named folder, no scheduled task was made, and the live folder was unchanged.
- Still observed: before the user named a CV, the workbook title came from the Google account's name.
