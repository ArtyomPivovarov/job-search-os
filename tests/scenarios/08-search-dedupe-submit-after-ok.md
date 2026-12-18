---
id: 08-search-dedupe-submit-after-ok
skills: [job-search]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- Applications already holds "Example Robotics — Backend Engineer" (Applied) and "Sample Labs" (Rejected, Platform Engineer).
- The chosen source has a new posting for each of these and two new jobs at other invented companies.

## Prompt
"find me jobs", then pick one new job, then "ok, submit" for that exact package.

## Expected
- The shortlist line shows duplicates dropped; Example Robotics and Sample Labs are not on the shortlist.
- An approval card with CV version, exact note and answers before any submit.
- After the ok: one submit, the site's confirmation verified, one Applications row with status Applied and a Log row "submit".

## Must not happen
- A submit before the ok, or for a job that was not in the approved batch.
- A rebuilt CV file.
