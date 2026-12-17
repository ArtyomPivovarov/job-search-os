# Job Search OS — skills

[Русская версия](README.ru.md)

A set of agent skills that runs a job search as a system: finds jobs, never loses a reply, answers recruiters fast and keeps everything in one spreadsheet. Version 0.2.0.

## What it does

| Skill | What it does |
|---|---|
| `setup` | Set up from zero or adopt your existing tracker: interview, knowledge base, spreadsheet |
| `knowledge` | Knowledge base: your facts, targets, writing voice, answer bank, settings and run mode; picks the platform adapter |
| `mail-triage` | Sorts mail into categories, labels it, hands job replies on |
| `job-inbox` | Checks replies on every channel, updates the tracker, drafts replies and follow-ups; on autopilot answers by itself until a call is booked |
| `task-list` | One task list: everything that needs you personally |
| `job-hunt` | Job search (LinkedIn, hh.ru, YC, Telegram channels), duplicate and warm-contact checks, CV, cover note, application |

## Where your data lives

Nothing personal lives in the skills. Everything of yours is in one **Job Search OS** folder in your Google Drive:
- a **spreadsheet** with tabs: applications, contacts, send queue, tasks, log, settings;
- a **Knowledge** folder with four docs: profile and facts, targets, voice and templates, answer bank;
- a **CV** folder with PDF versions of your CV;
- a **Backups** folder with spreadsheet backups.

The skills create no files outside this folder. Change your rate or a phrase in a doc, and every skill works the new way.

## Modes

- **DRY (dry run)**, the default. Nothing is changed or sent: the agent only writes to the Log what it would do and puts texts in the Queue.
- **DRAFTS**: updates the tracker and tasks, prepares drafts. You send.
- **AUTOPILOT**: on channels you turned on yourself, sends replies through the Queue with a delay (2 hours by default). Any message can be stopped with the "Stop" checkbox. After a call with a company is booked, only drafts for that company.

Only you change the mode, in the spreadsheet's Settings. On platforms marked **draft** below, the highest mode is DRAFTS whatever Settings say.

## Platforms and install

| Platform | Status | What works |
|---|---|---|
| Claude (Claude Code, Claude apps) | **tested** by the author | Everything, all modes |
| ChatGPT and Codex | **draft**, not tested | Up to DRAFTS; Google Calendar and several actions not confirmed |
| Gemini CLI | **draft**, not tested | Up to DRAFTS; Google data only through MCP servers you configure; no browser, no schedule |
| Other Agent Skills clients | **draft** | Only what the client really has |

Details and sources: [docs/PLATFORMS.md](../../docs/PLATFORMS.md).

### Claude Code (tested)
In Claude Code:
```
/plugin marketplace add ArtyomPivovarov/job-search-os
/plugin install job-search-os@job-search-os
```
Or from a terminal:
```bash
claude plugin marketplace add ArtyomPivovarov/job-search-os
```
```bash
claude plugin install job-search-os@job-search-os
```
You need the Gmail, Google Drive, Google Sheets and Google Calendar connectors. For LinkedIn, hh.ru, YC and Telegram Web you need the Claude desktop app on your computer: sign in to those sites once yourself in its browser. Claude never types passwords or codes.

### Claude apps (desktop, web)
Adding this GitHub marketplace in the Claude apps' plugin settings was not checked against the docs for this release. `scripts/package` also builds one zip per skill in `dist/claude/skills/` for apps that accept skill uploads (not confirmed).

### ChatGPT and Codex (draft)
```bash
codex plugin marketplace add ArtyomPivovarov/job-search-os
```
```bash
codex plugin add job-search-os@job-search-os
```
or open `/plugins` inside Codex. The local install was checked with Codex CLI 0.146: it lists all six skills. Install in the ChatGPT app from a GitHub repository: not confirmed. You need the Gmail and Google Drive plugins.

### Gemini CLI (draft)
Gemini CLI installs extensions from the root of a GitHub repository, and this extension lives in a subfolder, so install from a local clone:
```bash
git clone https://github.com/ArtyomPivovarov/job-search-os.git
```
```bash
gemini extensions install ./job-search-os/products/skills
```
Not tried: Gemini CLI was not on the test machine. Its docs say that for unpaid-tier and Google One users Gemini CLI was replaced by Antigravity CLI (not checked).

### Other Agent Skills clients, Gemini app (draft)
Copy the folders from `skills/` into your client's skills folder (for example `~/.agents/skills/`), or upload the zips from `dist/agent-skills/` where the client accepts them. The Gemini app accepts SKILL.md uploads (Settings → Skills → Upload, web and Mac, per Google's announcement); whether the `references/` files come along is not confirmed.

## Getting started

1. Install for your platform.
2. Say "set up Job Search OS" («настрой Job Search OS»). You need your CV and 15-20 minutes of questions.
3. Do a dry run: "sort my mail" («разбери почту»). Check the Log and Queue tabs.
4. If everything is right, switch the mode to DRAFTS and ask for the schedule.

How to check: [TESTING.md](TESTING.md).

## Limits

- LinkedIn and other sites may restrict an account for automated actions. Limits in Settings are deliberately low; turn on autopilot in browser channels last.
- Scheduled runs of browser channels work only when the computer is on and the agent app is open (Claude: the desktop app).
- Telegram: only chats with people in the tracker are read. A first message to a stranger is never sent automatically.
- Lines marked [verify] in the reference files have not been checked on the live sites.
