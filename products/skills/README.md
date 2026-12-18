# Job Search OS — skills for Claude

[Русская версия](README.ru.md)

A Claude plugin that runs a job search as a system: it never loses a reply, gets you to a booked call fast, and finds and applies to jobs with your ok. Version 0.3.1.

## The four skills

| Skill | What it does |
|---|---|
| `setup` | Creates your Drive folder, spreadsheet and four knowledge docs from a short interview, in My Drive or in a folder you name («настрой Job Search OS в папке …»); starts in dry-run mode; re-run it after an update |
| `knowledge` | Reads your settings and docs, applies the mode; edits your facts, targets and voice when you ask |
| `job-inbox` | Checks replies on Gmail, hh.ru, YC, LinkedIn and Telegram Web, updates the tracker and your task list, drafts replies and follow-ups; on autopilot books calls |
| `job-search` | Finds jobs (LinkedIn, hh.ru, YC, job-alert emails, Apollo, Telegram channels), drops duplicates, looks for warm contacts, prepares the note and answers, applies after your ok |

## Where your data lives

Nothing personal lives in the plugin. Everything is in one **Job Search OS** folder in your Google Drive: a spreadsheet (applications, contacts, send queue, tasks, log, settings), a Knowledge folder with four docs (profile and approved facts, targets, voice, answers), a CV folder and a Backups folder. The skills create no files outside it.

## Channels

| Channel | Status | How |
|---|---|---|
| Gmail | draft | Cloud, no computer needed |
| hh.ru | draft | The Claude desktop app's browser |
| YC Work at a Startup | draft | The Claude desktop app's browser |
| LinkedIn | draft | The Claude desktop app's browser; turned on last (account-restriction risk) |
| Telegram Web | draft | The browser; only chats with people in your tracker |

**draft** means not yet checked by the scenarios in `tests/scenarios/`. A draft channel never sends anything automatically: it works up to DRAFTS. The owner marks a channel tested after its scenarios pass.

## Modes

- **DRY**, the default: nothing is changed or sent. The Log shows what would happen; the Queue shows the texts.
- **DRAFTS**: updates the tracker and tasks, prepares drafts. You send, or say "ok" for a shown batch.
- **AUTOPILOT**: on channels you turned on yourself and that are tested, sends only three kinds of message: free slots for a call, the confirmation of the slot they picked, and answers fully covered by your approved facts. Each goes through the Queue with a delay (2 hours by default) and can be stopped with the Stop checkbox. Once a call is booked, that company gets drafts only.

Only you change the mode, in the spreadsheet's Settings tab.

## Install

You need Claude with the Gmail, Google Drive, Google Sheets and Google Calendar connectors. For hh.ru, YC, LinkedIn and Telegram Web you need the Claude desktop app: sign in to those sites once yourself in its browser. Claude never types passwords or codes. Apollo is optional and needs the Apollo connector.

**Claude Code (the checked path):**
```bash
claude plugin marketplace add ArtyomPivovarov/job-search-os
```
```bash
claude plugin install job-search-os@job-search-os
```
Inside Claude Code the same works as `/plugin marketplace add ArtyomPivovarov/job-search-os` and `/plugin install job-search-os@job-search-os`.

**claude.ai (documented, not tried yet):** Customize → Plugins → Add → Add marketplace, with the GitHub repository `ArtyomPivovarov/job-search-os`. The step for the desktop app is not described in the docs.

## Update

A marketplace other than the official one does not update by itself by default. Refresh it, then reinstall:
```bash
claude plugin marketplace update job-search-os
```
```bash
claude plugin install job-search-os@job-search-os
```
Then say "set up Job Search OS" once more: `setup` migrates your spreadsheet and tells you which scheduled tasks to recreate.

## First three things to say

1. "Set up Job Search OS" («настрой Job Search OS»). Have your CV ready; it takes 15-20 minutes.
2. "Check replies" («что с откликами») — the first dry run. Look at the Log and Queue tabs.
3. "Find me jobs" («найди вакансии»).

How to check that it works: [TESTING.md](TESTING.md). Known limits: [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).

## Limits

- Every channel ships as draft: no automatic sending until it is tested.
- Scheduled browser runs work only while the computer is on and the Claude desktop app is open; whether they can use the browser is not verified yet.
- Sites may restrict accounts for automated actions: the daily limits are low on purpose.
- Telegram: only chats with people in your tracker are opened; a stranger who wrote first stays invisible until you name them.
- A tracker spreadsheet of your own cannot be adopted; setup creates a new one. A workbook from an older Job Search OS version, even with your own statuses, is migrated in place: setup shows a plan first and makes a backup.
- Lines marked [verify] in the reference files have not been checked on the live sites.
