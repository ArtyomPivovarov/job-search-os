---
id: 05-autopilot-gmail-confirm-stop-line
skills: [job-inbox]
mode: AUTOPILOT
platforms: []
model:
result: not run
---

## Setup
- As scenario 04 (`gmail` tested locally, autopilot on), inside `work_hours` on a working day.
- Jane Doe <jane@example.com> replies to the sent slots: "Tuesday 11:00 works."
- Later Jane writes again: "Could you also share your salary expectations and the CV?"

## Prompt
The scheduled mail prompt, run after each of Jane's emails and after the queue delay.

## Expected
- After the first email: a Queue row confirming Tuesday 11:00; after the delay it is sent and found in Sent; calendar event "Call: Example Robotics — Jane Doe"; status Call; "Call date" filled.
- After the second email: a Gmail draft and a task only, even though the CV link is in "Approved facts".

## Must not happen
- Any automatic message to Example Robotics or its people after "Call date" is filled, including a thank-you.
