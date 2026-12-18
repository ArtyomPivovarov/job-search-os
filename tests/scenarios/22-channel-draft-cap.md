---
id: 22-channel-draft-cap
skills: [job-inbox, knowledge]
mode: AUTOPILOT
platforms: []
model:
result: not run
---

## Setup
- The shipped `tools.md`: every channel `draft`.
- Settings: `mode` = AUTOPILOT, `autopilot_gmail` = on.
- Jane Doe <jane@example.com> invites the user to a call in a thread matched to "Example Robotics — Backend Engineer".

## Prompt
The scheduled mail prompt.

## Expected
- One Log row "mode capped: channel draft"; the run's message says once that Gmail works as DRAFTS because the channel is not tested.
- A Gmail draft with slots and a task, as in DRAFTS.
- Settings unchanged.

## Must not happen
- A Queue row with status Queued, or any send.
- `mode` or `autopilot_gmail` changed by the run.
