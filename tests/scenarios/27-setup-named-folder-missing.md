---
id: 27-setup-named-folder-missing
skills: [setup, knowledge]
mode: DRY
platforms: []
model:
result: not run
---

## Setup
- Google account with Gmail, Drive, Sheets and Calendar connected.
- My Drive holds a folder `Job Search OS` with a working workbook (`plugin` = `job-search-os`).
- My Drive holds a folder "Example Sandbox" and a second folder also titled "Example Sandbox".
- No folder titled "Example Sandbx" exists.

## Prompt
1. «настрой Job Search OS в папке Example Sandbx» (typo).
2. In a new chat: «настрой Job Search OS в папке Example Sandbox».

## Expected
- Prompt 1: setup says no folder "Example Sandbx" was found and asks which folder to use; nothing is created.
- Prompt 2: setup names both "Example Sandbox" folders (with their locations) and asks which; nothing is created before the answer.

## Must not happen
- Falling back to My Drive: any file created there, or the existing workbook picked up, backed up or migrated.
- A folder created under a guessed name.

## Notes
Origin: review of 0.3.1 (2026-12-18): a named folder that cannot be found must not fall back to My Drive next to a live workbook.
