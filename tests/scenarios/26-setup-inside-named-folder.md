---
id: 26-setup-inside-named-folder
skills: [setup, knowledge, job-inbox]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
- Google account with Gmail, Drive, Sheets and Calendar connected.
- My Drive already holds a folder `Job Search OS` with a working workbook (`plugin` = `job-search-os`, `mode` = DRAFTS) for another person; memory, if the app has it, names that workbook.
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
