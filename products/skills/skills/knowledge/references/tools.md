# Claude tools

Use only these tools. A missing tool → skip the step, one Log row, one line to the user. A scheduled run that cannot reach a needed tool stops with one line to the user.

## Tool map

| Plain words | Tool |
|---|---|
| Search Gmail, read a thread | Gmail: `search_threads`, `get_thread` (addresses only from it) |
| Draft, reply, send | Gmail: `create_draft`, `update_draft`, `reply` in the thread, `send_message`; check Sent |
| Free slots, create an event | Google Calendar: `suggest_time` or `list_events`, `create_event` |
| Read or write the workbook | Google Sheets: `get_values`, `append_values`, `update_values`, `insert_dimension`, `update_spreadsheet`; dates as text with a leading apostrophe |
| Read or edit a doc | Drive `read_file_content`; Docs `read_doc`, `update_doc` (without Docs: give the user the exact text) |
| Find, create, copy files | Drive: `search_files`, `create_file`, `copy_file`; inside `root_folder` only |
| Use a site | The desktop app's browser, signed in by the user; read page text |
| Attach a file in the browser | Its file-upload tool if present; otherwise give the user the file to attach |
| Web search, public page | Web search, web fetch |
| Schedule a run | The scheduled-task tool |
| Ask with fixed choices | `AskUserQuestion`, up to 4 questions |
| Give the user a file | Send it in the conversation |
| Remember across chats | Memory, if present; otherwise Drive search |
| Load a skill | The Skill tool: `job-search-os:<skill>` |
| Apollo | Apollo connector: credit usage, organization lookup, people search, people match (reveal) |

## Run types
- **Chat run:** the user is there.
- **Cloud run:** scheduled, without the computer. Sends Gmail only.
- **Device run:** scheduled, requires the computer with the desktop app open. Sends browser channels only; reads Gmail for context. No browser → stop with one line.

## Channel status

Only the owner changes a status, after the channel's scenarios pass. `draft` never sends automatically.

| Channel | Status |
|---|---|
| gmail | draft |
| hh | draft |
| yc | draft |
| linkedin | draft |
| telegram | draft |

## Not verified yet
- Notification emails: draft a reply only when the email carries the message text; otherwise a task only.

## Wording for the user
- Connect: Gmail, Google Drive, Sheets, Calendar; optional: the desktop app's browser for LinkedIn, hh.ru, YC, Telegram Web.
- Sign-in: "open the site in the Claude desktop app's browser and sign in once yourself".
- Health check: "the channels run hasn't worked since <date>: is the computer on and the Claude app open?"
