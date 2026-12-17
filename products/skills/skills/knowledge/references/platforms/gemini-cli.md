---
platform: gemini-cli
status: draft
checked: 2026-12-17
covers: Gemini CLI (and Antigravity CLI, not checked)
sources: docs/PLATFORMS.md
---

# Adapter: Gemini CLI

`status: draft`: the highest mode is DRAFTS. AUTOPILOT runs as DRAFTS and every `autopilot_*` key is treated as `off` (`knowledge` section 3). Nothing here has been run against the test scenarios yet.

The Gemini CLI docs say that for unpaid-tier and Google One users Gemini CLI was replaced by Antigravity CLI on 2026-06-18. Nothing below was checked on Antigravity CLI.

"Not confirmed" means the Gemini CLI docs read on the date above don't say it.

## Capability map

| Capability | How it is done here | Notes and limits | Instead, if missing |
|---|---|---|---|
| `mail.search` | No built-in tool. Only through an MCP server the user configured (`mcpServers` in settings or an extension) | Which servers and tools: not confirmed | Mail-triage and the Gmail part of job-inbox stop; say which capability is missing |
| `mail.read` | as `mail.search` | Not confirmed | as above |
| `mail.label` | as `mail.search` | Not confirmed | Log the labels that would be set |
| `mail.spam` | as `mail.search` | Not confirmed | Tell the user to mark it themselves |
| `mail.draft` | as `mail.search` | Not confirmed | Put the text in the Queue / a task for the user |
| `mail.send` | as `mail.search` | Not confirmed. In DRAFTS (the cap here) only after the user's ok in chat | Draft or task "send by hand" |
| `calendar.read` | Only through a configured MCP server | Not confirmed | Ask the user for free slots; task |
| `calendar.create` | Only through a configured MCP server | Not confirmed | Task "add to calendar" with the details |
| `sheets.read` | Only through a configured MCP server | Not confirmed | Stop: the workbook is required |
| `sheets.write` | Only through a configured MCP server | Not confirmed | Stop and report |
| `sheets.format` | Only through a configured MCP server | Not confirmed | Leave formatting; tell the user once |
| `docs.read` | Only through a configured MCP server | Not confirmed | Stop the run if the needed doc can't be read |
| `docs.edit` | Only through a configured MCP server | Not confirmed | Give the exact text to paste |
| `drive.find` | Only through a configured MCP server | Not confirmed | Ask the user for the link |
| `drive.create` | Only through a configured MCP server | Not confirmed | Give the user the content and ask them to create the file |
| `drive.copy` | Only through a configured MCP server | Not confirmed | Ask the user to make the backup copy before any write |
| `drive.move` | Only through a configured MCP server | Not confirmed | Tell the user to drag the file into the folder |
| `browser.session` | Not available: the tools reference lists no browser tool | | Skip LinkedIn, hh.ru, YC and Telegram Web; report them as skipped |
| `browser.upload` | Not available | | Give the CV to the user and ask them to attach it |
| `web.fetch` | `web_fetch` | Public pages only | Skip the source; say so |
| `web.search` | `google_web_search` | | Skip company lookups; mark facts "not checked" |
| `schedule` | Not available: no scheduler in the docs; only headless runs (`gemini -p "..."`) | Don't set up OS cron jobs yourself | Give the user the prompts to run by hand |
| `ask.structured` | `ask_user` (`questions`: `question`, `header`, `type`, `options`) | | Ask in plain text, numbered |
| `code.exec` | `run_shell_command` (asks the user to confirm): `pdftotext -layout`, a headless browser `--print-to-pdf`, `qpdf --object-streams=generate --recompress-flate`, if installed | | Keep the source CV; list the edits for the user |
| `files.deliver` | `write_file` into the working directory; give the user the path | Asks the user to confirm | Upload to `cv_folder` after a yes and give the link |
| `memory` | Not confirmed (no memory tool in the tools reference read) | | Use Drive search (`drive.find`) or ask for the workbook link |
| `skill.invoke` | `activate_skill` with the skill `name`; the user approves activation | Skills from this extension are in `skills/<name>/` | — |

## Run types
- Chat run: interactive Gemini CLI session.
- Cloud run, device run: not available.

## Wording for the user
- Setup step "what is connected": Gemini CLI has no Gmail, Drive, Sheets or Calendar access by itself; it needs MCP servers you configure. No browser: LinkedIn, hh.ru, YC and Telegram Web are skipped.
- Draft status: "Job Search OS is not tested on Gemini CLI yet, so it works up to DRAFTS here: nothing is sent automatically."
