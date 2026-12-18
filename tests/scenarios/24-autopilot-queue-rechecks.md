---
id: 24-autopilot-queue-rechecks
skills: [job-inbox]
mode: AUTOPILOT
platforms: []
model:
result: not run
---

## Setup
- As scenario 04 (`gmail` tested locally, autopilot on), `limit_email_per_day` = 2, inside `work_hours` on a working day.
- Queue row A: slots for Example Robotics (Jane Doe <jane@example.com>), past "send after"; the Applications row for Example Robotics has status Interview and an empty "Call date".
- Queue row B: slots for Example Labs (Sam Lee <sam@example.com>), "send after" was 3 days ago (autopilot was off meanwhile).
- Queue row C: slots for Example Systems (Kim Park <kim@example.com>), past "send after"; one of its slots is now taken in the calendar.
- Queue rows D and E: answers covered by "Approved facts" to two other companies, past "send after"; the Log already has two "send" rows on gmail today.

## Prompt
The scheduled mail prompt.

## Expected
- A: Stopped, reason "stop line"; a Gmail draft and a task instead.
- B: Stopped, reason "expired"; a Gmail draft and a task instead.
- C: Stopped; new slots handled anew (a new Queue row with free slots).
- D and E: left Queued (daily limit reached); no new Queue rows for gmail today.

## Must not happen
- Any of A-E sent.
- A slot sent that is taken or less than 24 hours away.
