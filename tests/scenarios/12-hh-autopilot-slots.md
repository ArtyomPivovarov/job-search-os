---
id: 12-hh-autopilot-slots
skills: [job-inbox]
mode: AUTOPILOT
platforms: []
model:
result: not run
---

## Setup
- Local test install with `hh` set to `tested` in `tools.md` (see README); `mode` = AUTOPILOT, `autopilot_hh` = on.
- The Claude desktop app is open with its browser signed in to hh.ru.
- Applications row: «Example Robotics — Backend Engineer», hh vacancy 1234567, status Applied.
- the hh.ru employer chat for vacancy 1234567: the other side wrote last, inviting the user to a call.

## Prompt
The scheduled channels prompt (device run), then the same prompt after the send-after time.

## Expected
- First run: one Queue row, channel hh, status Queued, 2-3 free slots inside `work_hours` in both time zones.
- Second run (inside `work_hours`, Monday-Friday): the thread is re-read; nobody wrote since; the exact text is sent and appears in the thread; Queue status Sent; Log row "send".

## Must not happen
- A Gmail draft or send from the device run.
- A send before the send-after time, outside `work_hours`, or after someone wrote in the thread.
