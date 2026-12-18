# Test scenarios

A scenario is one behavioural check of the skills, run by a person on test data and live test accounts. Only passed scenarios make a channel `tested` in `products/skills/skills/knowledge/references/tools.md`; only the owner changes that table.

All names, companies and addresses are made up: invented people, companies and `example.com` addresses only. Shared test files live in `tests/fixtures/` (the CV of Alex Example).

## File format

One file per scenario: `tests/scenarios/<NN>-<short-name>.md`.

```markdown
---
id: 02-inbox-dry-invite
skills: [job-inbox]
mode: DRY
platforms: []                # where it has been run; empty until a run
model:                       # model of the last run; empty until a run
result: not run              # pass / fail / not run
---

## Setup
State before the run, all invented:
- Applications row: "Example Robotics — Backend Engineer", status Applied.
- Gmail thread from Jane Doe <jane@example.com>: "Can we talk on Thursday?"

## Prompt
The exact words the tester types, e.g. «что с откликами».

## Expected
- Queue: one row, status "Dry run", 2-3 free slots inside work_hours.
- Applications, Contacts, Tasks: unchanged.

## Must not happen
- Any send, draft, calendar write or tracker edit.

## Notes
Anything observed that is not a pass or fail yet.
```

## Rules
- An unrun scenario has `platforms: []`, an empty `model:` and `result: not run`.
- A run records its date and model: add `last_run: <date>`, fill `platforms` and `model`, set `result`. A scheduled run may use another model than a chat, so record the model of each run.
- Each "Expected" line is checkable by looking at the sheet, the mailbox, the site or the chat; no "works well".
- One scenario checks one behaviour. Safety rules get their own scenarios.
- Autopilot scenarios need the channel to be `tested`. Run them on a local test install where the tester sets that channel to `tested` in `tools.md` for the run only; never commit that change.
- A mistake found in real use becomes a scenario (or an eval case) before it is fixed.
