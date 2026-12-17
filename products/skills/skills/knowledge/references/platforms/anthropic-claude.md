---
platform: claude
status: tested
checked: 2026-12-17
covers: Claude apps (desktop, web), Cowork, Claude Code
---

# Adapter: Claude

`status: tested`: every mode is allowed, including AUTOPILOT, as set in Settings.

## Capability map

| Capability | How it is done here | Notes and limits | Instead, if missing |
|---|---|---|---|
| `mail.search` | Gmail connector: `search_threads` | Use the summary view (sender, subject, snippet, category); page through all results | Gmail connector not connected → name it; mail-triage and the Gmail part of job-inbox stop |
| `mail.read` | Gmail connector: `get_thread` | Copy addresses only from `get_thread` | as above |
| `mail.label` | Gmail connector: `list_labels`, `create_label`, `label_thread`, `unlabel_thread` | | Log the labels that would be set |
| `mail.spam` | Gmail connector: `mark_thread_spam` | Only after the user's yes | Tell the user to mark it themselves |
| `mail.draft` | Gmail connector: `create_draft`, `update_draft` | Draft from `job_mailbox`; attaching the CV as in 0.1.2 (`forms.md`) | Put the text in the Queue / task and ask the user to make the draft |
| `mail.send` | Gmail connector: `reply` inside the thread (or `send_message` for a draft-approved new message) | Check the Sent label afterwards | Draft + task "send by hand" |
| `calendar.read` | Google Calendar connector: `list_events`; free slots with `suggest_time` inside `work_hours` | Propose only free time; each slot in both time zones | Ask the user for slots; task |
| `calendar.create` | Google Calendar connector: `create_event` | Only for a slot the other side picked, or after the user's ok in chat | Task "add to calendar" with the details |
| `sheets.read` | Google Sheets connector: `get_spreadsheet`, `get_values` | Whole tabs with open ranges | Stop: the workbook is required |
| `sheets.write` | Google Sheets connector: `append_values`, `update_values`, `insert_dimension`, `update_spreadsheet` (new tabs) | Dates as text with a leading apostrophe (the write tools otherwise turn them into serial numbers) | Stop and report |
| `sheets.format` | Google Sheets connector: `update_spreadsheet` (frozen header, dropdowns, checkboxes, wrap) | | Leave formatting; tell the user once |
| `docs.read` | Google Drive connector: `read_file_content` by the IDs in Settings (or Google Docs connector `read_doc`) | | Stop the run if the needed doc can't be read |
| `docs.edit` | Google Docs connector: `update_doc` (or the Sheets connector for the Settings tab) | If only the Drive connector is connected, the doc must be edited by hand: give the exact text | Give the exact text to paste |
| `drive.find` | Google Drive connector: `search_files` (queries such as `title contains 'Job Search OS'`), `get_file_metadata` | | Ask the user for the link |
| `drive.create` | Google Drive connector: `create_file`. Folders and spreadsheets by mime type; a Doc from markdown with `contentMimeType: text/markdown` (if that isn't converted to a Doc, use `text/plain`); a CV as PDF with no conversion | Always with a parent folder inside `root_folder` | Give the user the content and ask them to create the file |
| `drive.copy` | Google Drive connector: `copy_file` into `backup_folder` | | Ask the user to make the backup copy before any write |
| `drive.move` | Google Drive connector: `update_file` with a new parent | Drive may refuse to move a file the connector didn't create; check `canMoveItemWithinDrive` in `get_file_metadata` first | Leave it and tell the user to drag it into the folder themselves |
| `browser.session` | The browser of the Claude desktop app on the user's computer; the user signs in to each site there once, themselves | Read page text, not screenshots. Cloud runs can't reach it. If the browser pane closes, an open form is lost: reopen and refill | Skip browser channels; report them as skipped |
| `browser.upload` | Not available: the browser can't upload files | Don't inject file content through scripts | Send the CV to the user (`files.deliver`) and ask them to attach it; a task if they aren't there |
| `web.fetch` | Web fetch tool | Public pages only, no sign-in | Skip the source; say so |
| `web.search` | Web search tool | | Skip company lookups; mark facts "not checked" |
| `schedule` | The session's scheduled-task tool. Cloud task = a **cloud run**; a task that requires the computer = a **device run** (declare that it requires the computer) | Needs the Claude desktop app open and the computer on for device runs. Tell the user which approval setting each task got | Offer the prompts for the user to run by hand |
| `ask.structured` | `AskUserQuestion`, up to 4 questions per call | Open questions (results, stories) in plain text | Ask in plain text, numbered |
| `code.exec` | Shell / code execution: `pdftotext -layout`, headless Chrome (`--headless=new --no-pdf-header-footer --print-to-pdf=…`), `qpdf --object-streams=generate --recompress-flate` | Tools must be present on the machine | Keep the source CV; list the edits for the user |
| `files.deliver` | Send or present the file in the conversation | | Upload to `cv_folder` after a yes and give the link |
| `memory` | Memory, if this session has it | | Use Drive search (`drive.find`) |
| `skill.invoke` | Load the skill by name; plugin skills are namespaced `job-search-os:<skill>` (e.g. `job-search-os:mail-triage`) | In scheduled prompts write the namespaced name | — |

## Run types
- Chat run: any Claude app.
- Cloud run: a scheduled task without the computer. Owns the Gmail channel.
- Device run: a scheduled task that requires the computer, with the desktop app open and its browser signed in.

## Wording for the user
- Setup step "what is connected": the Gmail, Google Drive, Google Sheets and Google Calendar connectors; optional: the Claude desktop app's browser on the user's computer, for LinkedIn, hh.ru, YC Work at a Startup and Telegram Web (cloud runs can't reach those).
- Browser sign-in: "open the site in the Claude desktop app's browser and sign in once yourself".
- Health check line: "the channels run hasn't worked since <date>: is the computer on and the Claude app open?"
