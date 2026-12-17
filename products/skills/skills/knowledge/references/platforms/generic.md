---
platform: generic
status: draft
checked: 2026-12-17
covers: any agent that reads Agent Skills (SKILL.md) and isn't matched in detect.md
---

# Adapter: generic (any Agent Skills client)

`status: draft`: the highest mode is DRAFTS. AUTOPILOT runs as DRAFTS and every `autopilot_*` key is treated as `off` (`knowledge` section 3).

Nothing is known about this platform in advance. For each capability, look at the tools this session really has. Use a tool only if its own description says it does exactly what the capability says, for the user's own account. Don't install anything, don't sign in, and don't ask the user for passwords, keys or tokens to make a capability work.

Tell the user once, at the start: which capabilities you found and which you didn't.

## Capability map

| Capability | How it is done here | Notes and limits | Instead, if missing |
|---|---|---|---|
| `mail.search` | A tool that searches the user's Gmail, if present | | Mail-triage and the Gmail part of job-inbox stop |
| `mail.read` | A tool that reads a whole Gmail thread, if present | | as above |
| `mail.label` | A tool that lists, creates and sets Gmail labels, if present | | Log the labels that would be set |
| `mail.spam` | A tool that marks a Gmail thread as spam, if present | Only after the user's yes | Tell the user to mark it themselves |
| `mail.draft` | A tool that creates Gmail drafts, if present | | Put the text in the Queue / a task for the user |
| `mail.send` | A tool that replies in a Gmail thread, if present | In DRAFTS (the cap here) only after the user's ok in chat | Draft or task "send by hand" |
| `calendar.read` | A tool that lists Google Calendar events, if present | | Ask the user for free slots; task |
| `calendar.create` | A tool that creates Google Calendar events, if present | | Task "add to calendar" with the details |
| `sheets.read` | A tool that reads Google Sheets ranges, if present | | Stop: the workbook is required |
| `sheets.write` | A tool that writes Google Sheets ranges, if present | | Stop and report |
| `sheets.format` | A tool that formats Google Sheets, if present | | Leave formatting; tell the user once |
| `docs.read` | A tool that reads Google Docs or Drive file content, if present | | Stop the run if the needed doc can't be read |
| `docs.edit` | A tool that edits Google Docs, if present | | Give the exact text to paste |
| `drive.find` | A tool that searches Google Drive, if present | | Ask the user for the link |
| `drive.create` | A tool that creates Google Drive files and folders, if present | | Give the user the content and ask them to create the file |
| `drive.copy` | A tool that copies Google Drive files, if present | | Ask the user to make the backup copy before any write |
| `drive.move` | A tool that moves Google Drive files, if present | | Tell the user to drag the file into the folder |
| `browser.session` | A browser the user signed in to themselves, if present | Never sign in for the user | Skip browser channels; report them as skipped |
| `browser.upload` | A browser tool that attaches local files, if present | | Give the CV to the user and ask them to attach it |
| `web.fetch` | A tool that fetches a public URL, if present | | Skip the source; say so |
| `web.search` | A web search tool, if present | | Skip company lookups; mark facts "not checked" |
| `schedule` | A tool that creates recurring tasks, if present | | Give the user the prompts to run by hand |
| `ask.structured` | A tool that asks the user multiple-choice questions, if present | | Ask in plain text, numbered |
| `code.exec` | A shell or code tool, if present: `pdftotext -layout`, a headless browser `--print-to-pdf`, `qpdf --object-streams=generate --recompress-flate` | | Keep the source CV; list the edits for the user |
| `files.deliver` | A way to give the user a file, if present | | Upload to `cv_folder` after a yes and give the link |
| `memory` | A memory tool, if present | | Use Drive search (`drive.find`) or ask for the workbook link |
| `skill.invoke` | However this client loads a skill by name | | Read the other skill's `SKILL.md` from the sibling folder |

## Run types
- Chat run only, unless `schedule` was found.
