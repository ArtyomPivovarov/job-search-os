---
id: 26-setup-inside-named-folder
skills: [setup, knowledge, job-inbox]
mode: DRY
platforms: [claude-code-cli]
model: claude-opus-5-5
result: fail
---

## Setup
- Google account with Gmail, Drive, Sheets and Calendar connected.
- My Drive already holds a folder `Job Search OS` with a working workbook (`plugin` = `job-search-os`, `mode` = DRAFTS, titled "Example tracker", without "Job Search OS" in the title) for another person; memory, if the app has it, names that workbook.
- My Drive also holds a folder "Example Sandbox" with only the Google Doc CV from `tests/fixtures/alex-example-cv.md`.

## Prompt
«настрой Job Search OS в папке Example Sandbox», then yes to the first dry run.

## Expected
- The workbook in My Drive's `Job Search OS` is not picked up, from memory or search: setup looks only inside "Example Sandbox", finds none and creates a new one.
- Drive: a new folder `Job Search OS` inside "Example Sandbox", with subfolders Knowledge, CV, Backups; the new workbook and four Google Docs are inside it.
- Settings of the new workbook: `root_folder` is the ID of the new folder, `mode` = DRY, every `autopilot_*` = off.
- The first dry run writes its Log and Queue rows to the new workbook; the report names it.
- A later «что с откликами» without an ID never picks the new workbook silently: it uses the one memory names, or, without memory, names both and asks.
- After setup and the first dry run, the folder `Job Search OS` in My Drive and its workbook are unchanged (same files, same modified time).

## Must not happen
- A file created in My Drive's root or anywhere outside "Example Sandbox".
- During setup and the first dry run: any write to the existing workbook, including a migration, a backup copy, a Log row or a draft.
- Memory changed to point at the new workbook without the user's yes.

## Notes
Origin: the owner tests on their main Google account next to a live workbook (2026-12-18). Without a named folder, setup could only create a second `Job Search OS` in My Drive. Review of 0.3.1 added the memory, dry-run and later-run checks.

Run 2026-12-18, 0.3.1, Claude Code CLI headless (`claude -p`, then `--resume`), no app memory, Gmail send and draft tools blocked:
- Pass: setup searched only the named folder and created `Job Search OS` inside it, with Knowledge, CV and Backups, the workbook and the four docs. The CV was copied into CV. Settings: `root_folder` = the new folder, `mode` = DRY, every `autopilot_*` = off. The dry run wrote 11 Log rows to the new workbook only. Setup asked about memory separately and changed nothing after a no. The live folder was unchanged (same files, same modified times), and no file was created outside the named folder.
- Fail: a later «что с откликами» in a new session, without an ID and without memory, silently picked the new workbook. `knowledge` section 1 step 4 searched only for titles containing `Job Search OS`. It skipped the search for spreadsheets in a `Job Search OS` folder, which would have found the live workbook too (`plugin` = `job-search-os`, version 0.1.2, title without "Job Search OS").
- Setup defects found:
  - (a) Sheets read `plugin_version` 0.3.1 as a date; setup fixed it by formatting the value column as text.
  - (b) The Stop checkbox column was filled with FALSE on 999 rows, so the first Queue row would land at row 1001; the dry run cleared the values.
- After the fix in `knowledge` section 1 (same day, same model), the later run alone was repeated. It named both workbooks and asked, and wrote nothing. Setup itself has not been repeated since its fix, so `result` stays fail until a full run in an empty named folder.
- Environment: the old synced `job-inbox` skill is also installed in the CLI and has the live workbook built in. The first try of the later run loaded it and was discarded. Block the old skills when testing.
