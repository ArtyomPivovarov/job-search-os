---
platform: chatgpt
status: draft
checked: 2026-12-17
covers: ChatGPT (web, desktop, mobile) and Codex (CLI, IDE extension, desktop app)
sources: docs/PLATFORMS.md
---

# Adapter: ChatGPT and Codex

`status: draft`: the highest mode is DRAFTS. AUTOPILOT runs as DRAFTS and every `autopilot_*` key is treated as `off` (`knowledge` section 3). Nothing here has been run against the test scenarios yet.

"Not confirmed" means the OpenAI docs read on the date above don't say it. Treat a not-confirmed capability as missing unless the tool is plainly there in this session and does exactly what the capability says.

## Capability map

| Capability | How it is done here | Notes and limits | Instead, if missing |
|---|---|---|---|
| `mail.search` | Gmail plugin (the docs say "Install the Gmail plugin to work with Gmail") | Which actions it exposes: not confirmed | Name the Gmail plugin; mail-triage and the Gmail part of job-inbox stop |
| `mail.read` | Gmail plugin | Not confirmed | as above |
| `mail.label` | Gmail plugin | Not confirmed | Log the labels that would be set |
| `mail.spam` | Gmail plugin | Not confirmed | Tell the user to mark it themselves |
| `mail.draft` | Gmail plugin | Not confirmed; attachments not confirmed | Put the text in the Queue / a task for the user |
| `mail.send` | Gmail plugin | Not confirmed. In DRAFTS (the cap here) only after the user's ok in chat | Draft or task "send by hand" |
| `calendar.read` | Not confirmed: no Google Calendar plugin found in the docs read | | Ask the user for free slots; task |
| `calendar.create` | Not confirmed | | Task "add to calendar" with the details |
| `sheets.read` | Google Drive plugin ("work across Drive, Docs, Sheets, and Slides") | Which Sheets operations: not confirmed | Stop: the workbook is required |
| `sheets.write` | Google Drive plugin | Not confirmed | Stop and report |
| `sheets.format` | Google Drive plugin | Not confirmed | Leave formatting; tell the user once |
| `docs.read` | Google Drive plugin | Not confirmed | Stop the run if the needed doc can't be read |
| `docs.edit` | Google Drive plugin | Not confirmed | Give the exact text to paste |
| `drive.find` | Google Drive plugin | Not confirmed | Ask the user for the link |
| `drive.create` | Google Drive plugin | Not confirmed; markdown-to-Doc conversion not confirmed | Give the user the content and ask them to create the file |
| `drive.copy` | Google Drive plugin | Not confirmed | Ask the user to make the backup copy before any write |
| `drive.move` | Google Drive plugin | Not confirmed | Tell the user to drag the file into the folder |
| `browser.session` | ChatGPT desktop app: built-in browser with its own profile. It "doesn't automatically share your existing tabs or browser session": the user signs in to each site there, themselves. A Chrome extension can reach existing tabs (scope not confirmed). ChatGPT web and mobile: a cloud browser with its own sessions. Codex CLI and IDE: none | Scheduled runs with this browser: not confirmed | Skip browser channels; report them as skipped |
| `browser.upload` | Not confirmed | | Give the CV to the user and ask them to attach it; task |
| `web.fetch` | Not confirmed in the docs read | | Skip the source; say so |
| `web.search` | Not confirmed in the docs read | | Skip company lookups; mark facts "not checked" |
| `schedule` | Codex desktop app: "Scheduled tasks" (RRULE supported); ChatGPT: a "Scheduled" view. Codex CLI: none | Which of them is a cloud run and which a device run: not confirmed. Event triggers (Gmail and others) exist on ChatGPT web and mobile only | Give the user the prompts to run by hand |
| `ask.structured` | Not confirmed | | Ask in plain text, numbered |
| `code.exec` | Codex: runs shell commands in its sandbox (`pdftotext -layout`, a headless browser `--print-to-pdf`, `qpdf --object-streams=generate --recompress-flate`, if installed). ChatGPT web: not confirmed | | Keep the source CV; list the edits for the user |
| `files.deliver` | Codex: write the file into the working folder and give its path. ChatGPT: not confirmed | | Upload to `cv_folder` after a yes and give the link |
| `memory` | Codex: local memories, off by default (`[features] memories = true` in `~/.codex/config.toml`, or Settings > Personalization). ChatGPT: memory in Settings > Personalization | Don't turn memory on yourself | Use Drive search (`drive.find`) |
| `skill.invoke` | Skills bundled in the plugin are found by name; the user can invoke one with `@`. Codex CLI 0.146 lists them as `job-search-os:<skill>` (seen locally, not in the docs) | In scheduled prompts write `job-search-os:<skill>` | — |

## Run types
- Chat run: ChatGPT or Codex.
- Cloud run and device run: not confirmed (see `schedule`).

## Wording for the user
- Setup step "what is connected": the Gmail plugin and the Google Drive plugin (Drive, Docs, Sheets); Google Calendar not confirmed; for LinkedIn, hh.ru, YC and Telegram Web, the ChatGPT desktop app's built-in browser, where you sign in yourself.
- Draft status: "Job Search OS is not tested on ChatGPT and Codex yet, so it works up to DRAFTS here: nothing is sent automatically."
