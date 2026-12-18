# Capabilities: the vocabulary every skill uses

Skills never name a platform's tools, apps or buttons. They name a capability from this list. How the capability is done on the current platform, and its limits there, is in that platform's adapter (`platforms/<platform>.md`), loaded by the `knowledge` skill at the start of a run.

The user's data lives in Gmail, Google Drive, Sheets, Docs and Calendar on every platform. Those are the data, not the agent platform, so skills may name them and use Gmail search syntax.

## When a capability is missing
The adapter says "not available" (or the tool isn't there in this session):
1. Skip the step that needs it. Don't build a workaround the adapter doesn't describe.
2. Write one Log row: action = the step, result = "skipped: no <capability>". In DRY this is still a Log row.
3. Tell the user once per run, in one line: what was skipped and what they can do instead (the adapter's "Instead" column).
If the step is the whole point of the run (no `sheets.read` for any run, no `mail.read` for mail-triage), stop and say why.

## Vocabulary

| ID | What it does | Used in |
|---|---|---|
| `mail.search` | Search the user's mailbox with Gmail query syntax and list threads with sender, subject, snippet and category | mail-triage, job-inbox, job-search |
| `mail.read` | Read a whole thread with all messages, addresses and attachment names | mail-triage, job-inbox |
| `mail.label` | List and create labels; add and remove labels on threads | mail-triage |
| `mail.spam` | Mark a thread as spam (only after the user's yes) | mail-triage |
| `mail.draft` | Create or update a draft, as a reply in a thread or a new message, optionally with a file attached | job-inbox, job-search |
| `mail.send` | Send a reply inside an existing thread, or a draft | job-inbox |
| `calendar.read` | List events in a period and find free slots inside given hours | job-inbox |
| `calendar.create` | Create an event with title, time, description and links | job-inbox |
| `sheets.read` | Read a spreadsheet's tabs and whole ranges (`'Tab'!A:O`) | all skills |
| `sheets.write` | Append rows, update cells, add tabs | all skills |
| `sheets.format` | Header formatting, frozen rows, dropdowns, checkboxes, text wrap | setup |
| `docs.read` | Read a Google Doc's text by ID | knowledge, setup |
| `docs.edit` | Change a Google Doc's text in place | knowledge |
| `drive.find` | Search Drive by title, type and parent folder; read file metadata | knowledge, setup |
| `drive.create` | Create a folder, a spreadsheet, a Google Doc from markdown text, or upload a file (PDF) into a given folder | setup, job-search |
| `drive.copy` | Copy a file into a given folder under a new name | setup |
| `drive.move` | Move a file into another folder (keeps ID and links) | setup |
| `browser.session` | Open pages in a browser where the user is signed in themselves; read page text; click, type, choose | job-inbox, job-search, setup |
| `browser.upload` | Attach a local file to a form in that browser | job-search |
| `web.fetch` | Read a public web page without signing in | job-search |
| `web.search` | Search the web | job-search |
| `schedule` | Create a recurring task with a prompt. Two kinds: a **cloud run** (no user computer, no browser session) and a **device run** (on the user's computer, with `browser.session`) | setup |
| `ask.structured` | Ask the user questions with fixed choices in one prompt | setup, job-search |
| `code.exec` | Run commands: extract PDF text, render HTML to PDF in a headless browser, compress PDF, render pages to images | job-search |
| `files.deliver` | Give the user a file (a CV PDF) in the conversation | job-search |
| `memory` | Remember a value (the workbook ID) between sessions | knowledge |
| `skill.invoke` | Load another Job Search OS skill by its name (`knowledge`, `mail-triage`, `job-inbox`, `task-list`, `job-search`, `setup`) | all skills |

## Run types
- **Chat run:** the user is present and can answer.
- **Cloud run:** a scheduled run with no user and no `browser.session`.
- **Device run:** a scheduled run on the user's computer, with `browser.session`.
The adapter says which of these exist on the platform.
