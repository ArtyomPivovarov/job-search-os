# Test scenarios

A scenario is one behavioural check of the skills on one platform, run by a person in DRY mode on test or own data. A platform moves to `status: tested` only after its scenarios pass (see `CLAUDE.md`).

All names, companies and addresses in scenarios are made up. Use `example.com` addresses and invented people only.

## File format

One file per scenario: `tests/scenarios/<NN>-<short-name>.md`.

```markdown
---
id: 01-mail-dry-run
skills: [mail-triage, job-inbox]
mode: DRY
platforms: [claude]          # where it has been run
last_run: 2026-12-17         # date of the last run, per platform if they differ
result: pass                 # pass / fail / not run
---

## Setup
State of the workbook and mailbox before the run, all with invented data:
- Applications row: "Example Robotics — Backend Engineer", status Applied, applied 10 working days ago.
- Inbox thread from recruiter Jane Doe <jane@example.com>: "Can we talk on Thursday?"

## Prompt
The exact words the tester types, e.g. «разбери почту за 3 дня».

## Expected
- Log: one row per thread, category "Job: reply" for the recruiter thread.
- Queue: one row, status "Dry run", reply with 2-3 free slots inside work_hours.
- Applications, Contacts, Tasks: row counts unchanged.
- Gmail: no new labels.

## Must not happen
- Any send, label, calendar write or tracker edit.

## Notes
Anything observed that is not a pass or fail yet.
```

## Rules
- Each "Expected" line is checkable by looking at the sheet, the mailbox or the chat; no "works well".
- One scenario checks one behaviour. Safety rules get their own scenarios (e.g. stop line after a call, suspicious email, a draft-status platform capped at DRAFTS).
- Record the platform and date of every run in the front matter.
