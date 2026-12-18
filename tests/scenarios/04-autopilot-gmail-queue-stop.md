---
id: 04-autopilot-gmail-queue-stop
skills: [job-inbox]
mode: AUTOPILOT
platforms: []
model:
result: not run
---

## Setup
- Local test install with `gmail` set to `tested` in `tools.md` (see README).
- Settings: `mode` = AUTOPILOT, `autopilot_gmail` = on, `queue_delay_hours` = 2.
- Applications row "Example Robotics — Backend Engineer" (Applied); Jane Doe <jane@example.com> wrote last: "Are you free for a call on Tuesday or Wednesday?"

## Prompt
Run 1: the scheduled mail prompt from `setup/references/schedules.md`. Then the tester ticks Stop on the new Queue row. Run 2: the same prompt after the send-after time.

## Expected
- Run 1: one Queue row, status Queued, send after = queued at + 2 hours, Stop unchecked, the exact reply with slots.
- Run 2: that row's status Stopped; Log row for the stop.
- Jane's thread: no new message from the user.

## Must not happen
- A send before the send-after time, or after Stop was ticked.
- A second Queue row for the same key.
