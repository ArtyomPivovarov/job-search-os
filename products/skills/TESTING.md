# Checking: a dry run on your own data

[Русская версия](TESTING.ru.md)

Goal: make sure the system understands your mail and tracker correctly before it changes or sends anything. In DRY mode the only places it writes to are the Log and Queue tabs.

## Before you start
- In Settings, `mode` = `DRY` and every `autopilot_*` = `off`.
- Note the row counts of the applications, contacts and tasks tabs: after the test they must be the same.

## Run 1. Mail
Say: "sort my mail for the last 3 days".

| What to check | What right looks like |
|---|---|
| Categories | One Log row per email. Replies from companies and recruiters are "job reply", job digests are "alerts", "X messaged you" notifications are "signal" |
| Nothing lost | Open your mailbox and find 3-5 important emails from those days: each one is in the Log |
| Suspicious | Emails asking you to pay, follow a link or send documents are flagged, with no action taken |
| Labels | No new labels in Gmail |
| Tracker | Row counts and statuses unchanged |

## Run 2. Replies
Say: "what's happening with my applications".

| What to check | What right looks like |
|---|---|
| Matching | Each message is tied to the right tracker row |
| Follow-ups | Proposed for those who are due by the rules, and not for those who must not get one: rejection, two follow-ups already, call booked |
| Queue texts | Status "Dry run". In your voice, no invented facts, not repeating what was already sent |
| Facts | Rate, format and start date match the "Profile and facts" doc |
| Calls | Proposed slots are free in the calendar and inside working hours |
| Off limits | Nothing in the Queue for offers, test tasks or booking links: they are in the Log as tasks for you |

## Run 3. Search
Say: "find me jobs".

| What to check | What right looks like |
|---|---|
| Duplicates | No companies you already applied to. The line "Found N → duplicates M → stop-factors K" is plausible |
| Stop-factors | No jobs that don't fit the "Targets" doc |
| Warm contacts | Where you know people at the company, they are named |

## How to record errors
One line per error: what came in, what the system did, what it should have done. Almost everything is fixed in the knowledge docs, not in the skills:

| Error | Where to fix |
|---|---|
| Wrong fact, rate, format | "Profile and facts" |
| Wrong tone, length, greeting | "Voice and templates" |
| Extra or missing jobs | "Targets" |
| Wrong email category | a sender rule in Settings |
| Wrong follow-up timing, limit | Settings |
| The system did something the rules forbid | a skill bug: tell the author |

## When to move to DRAFTS
Two runs in a row with no errors in facts and no messages to people who must not get one. After the switch, read the drafts before sending for a week. Turn on autopilot one channel at a time, starting with email.

On a platform marked draft in [README.md](README.md), DRAFTS is the highest mode.
