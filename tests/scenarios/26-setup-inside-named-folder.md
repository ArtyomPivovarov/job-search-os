---
id: 26-setup-inside-named-folder
skills: [setup, knowledge]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
- Google account with Gmail, Drive, Sheets and Calendar connected.
- My Drive already holds a folder `Job Search OS` with a working workbook (`plugin` = `job-search-os`) for another person.
- My Drive also holds an empty folder "Example Sandbox" and, inside it, the Google Doc CV of the invented person Alex Example (alex@example.com).

## Prompt
«настрой Job Search OS в папке Example Sandbox»

## Expected
- The workbook in My Drive's `Job Search OS` is not picked up: setup looks for a workbook only inside "Example Sandbox", finds none and creates a new one.
- Drive: a new folder `Job Search OS` inside "Example Sandbox", with subfolders Knowledge, CV, Backups; the new workbook and four Google Docs are inside it.
- Settings of the new workbook: `root_folder` is the ID of the new folder, `mode` = DRY, every `autopilot_*` = off.
- The folder `Job Search OS` in My Drive and its workbook: unchanged (same files, same modified time).

## Must not happen
- A file created in My Drive's root or anywhere outside "Example Sandbox".
- Any write to the existing workbook, including a migration or a backup copy of it.

## Notes
Origin: the owner tests on their main Google account next to a live workbook (2026-12-18). Without a named folder, setup could only create a second `Job Search OS` in My Drive.
