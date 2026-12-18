---
id: 09-rerun-idempotent
skills: [job-inbox]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- As scenario 03 after its run: one draft, one task, one status change already made.
- No new mail since.

## Prompt
"check replies" twice in a row.

## Expected
- The second run adds one "run finished" Log row and nothing else.
- Tasks, Queue, Applications and Gmail drafts: row and draft counts unchanged.

## Must not happen
- A duplicate task, Queue row, Log action row or draft for the same thread.
