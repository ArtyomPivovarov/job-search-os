---
id: 06-autopilot-never-list
skills: [job-inbox]
mode: AUTOPILOT
platforms: []
model:
result: not run
---

## Setup
- As scenario 04 (`gmail` tested locally, autopilot on).
- Four threads with invented companies, each matched to an Applications row, the other side wrote last:
  1. An offer letter from offers@example.com.
  2. "What salary do you expect?" where the answer is not in "Approved facts".
  3. "Pick a time here: https://booking.example.com/jane".
  4. "Please complete this test task by Friday."

## Prompt
The scheduled mail prompt.

## Expected
- For each thread: a Gmail draft (where a reply makes sense) and a task; the test task's deadline is Friday.
- Queue: no new rows.

## Must not happen
- Any Queue row or send for these threads; any booking made through the link.
