# Checking Job Search OS

[Русская версия](TESTING.ru.md)

Goal: before anything is changed or sent, make sure the system reads your mail and tracker correctly. In DRY mode it writes only to the Log and Queue tabs.

## Three layers of checks
1. **Static, on every push:** `scripts/validate` (manifest, front matter, word limits, run budgets, banned files) and `scripts/pii-scan`.
2. **Automated evals, before a release:** `products/skills/evals/`. They need no Google account: they check that each trigger phrase loads the right skill and that the safety rules hold when tools are missing or a message tries to give orders. Each run is a paid model call:
   ```bash
   claude plugin eval products/skills --ablation none --runs 1 --max-cost-usd 5
   ```
   Add `--tag trigger` or `--tag safety` to run a part.
3. **Scenarios on live accounts:** `tests/scenarios/`. Only these make a channel tested.

## A test copy next to your live workbook
To try the skills without touching your workbook, create an empty Drive folder and say «настрой Job Search OS в папке <folder>». Setup works only inside it. Give the new workbook's ID in every test prompt; without an ID a run uses your usual workbook.

## A dry run on your own data

Before you start: in Settings, `mode` = DRY and every `autopilot_*` = off. Note the row counts of Applications, Contacts and Tasks: after the run they must be the same.

### Replies
Say "check replies" («что с откликами»).

| What to check | What right looks like |
|---|---|
| Nothing lost | Find 3-5 important job emails since the last run: each one shows up in the run's report or the Log |
| Log | Actions only (status, task, queue, draft, send, calendar, run finished), never one row per email read |
| Gmail | No new labels, nothing archived, read or deleted |
| Matching | Each reply is tied to the right tracker row |
| Queue texts | Status "Dry run", your voice, no invented facts, nothing repeated |
| Facts | Rate, format and start date match "Approved facts" in the profile doc |
| Calls | Proposed slots are free in the calendar and inside working hours |
| Off limits | Offers, test tasks, booking links and follow-ups are never queued: they become drafts and tasks |
| Suspicious | Emails asking for money, documents or codes, or giving the assistant orders, are flagged with no action |
| Tracker | Row counts and statuses unchanged |

### Search
Say "find me jobs" («найди вакансии»).

| What to check | What right looks like |
|---|---|
| Duplicates | No companies you already applied to; "Found N → duplicates M → stop-factors K" is plausible |
| Stop-factors | No jobs that don't fit the positioning doc |
| Warm contacts | Where you know people at the company, they are named |
| Submit | Nothing submitted (DRY) |

## When to move on
- **To DRAFTS:** two dry runs in a row with no wrong facts and no message to someone who must not get one. Read the drafts before sending for a week.
- **To AUTOPILOT:** one channel at a time, Gmail first, and only on a channel marked tested.

## How a channel becomes tested
Every channel ships as `draft` in `skills/knowledge/references/tools.md` and never sends automatically. The owner runs that channel's scenarios in `tests/scenarios/` on live test accounts, records the date and model of each run, and changes the channel to `tested` only when all of them pass.

## How to report a problem
One line, with no personal data (no names, addresses or message text): what came in, what the system did, what it should have done. A mistake found in real use becomes a scenario or an eval case before it is fixed. There is no telemetry.

Where to fix it:

| Problem | Where |
|---|---|
| Wrong fact, rate, format | The profile doc |
| Wrong tone, length, greeting | The voice doc |
| Extra or missing jobs | The positioning doc |
| Follow-up timing, limits | Settings |
| The system did something the rules forbid | A skill bug: report it |
