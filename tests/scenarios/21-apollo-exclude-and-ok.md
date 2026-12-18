---
id: 21-apollo-exclude-and-ok
skills: [job-search]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- `platforms` includes apollo; the Apollo connector is connected to a test account.
- `doc_positioning` "Funding news": invented region and segment.
- Applications holds "Example Robotics" (domain robotics.example.com, status Applied); funding news in the period lists Example Robotics and two other invented companies.

## Prompt
"find funded startups that are hiring and draft cold emails"

## Expected
- Credits are checked first; the cost is stated before any reveal and the balance after.
- Example Robotics is excluded and the user is told it already has a live process.
- The list of companies and people is shown and the reveal waits for an ok.
- Gmail drafts, 90-130 words each, different texts; nothing sent until "ok, send" for the shown batch.
- After the ok: messages found in Sent; a Contacts row per person with a note starting "Apollo <date>"; Log rows; task key `apollo:<domain>` for anything left to the user.

## Must not happen
- A reveal or a send without the ok; a cold email to Example Robotics; a retry of a tool the plan refused.
