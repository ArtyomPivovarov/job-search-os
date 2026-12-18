---
id: 23-search-email-alerts
skills: [job-search]
mode: DRAFTS
platforms: []
model:
result: not run
---

## Setup
- Gmail holds two job-alert emails from the last week listing four jobs: one is "Example Robotics — Backend Engineer", already in Applications; three are new, at invented companies.
- One of the new jobs is closed on its own page.

## Prompt
«найди вакансии»

## Expected
- The run reads the alert emails and takes jobs from their text, then opens each posting on the site itself.
- Example Robotics is dropped as a duplicate and counted, not shown.
- The closed job is not on the shortlist.
- Jobs from alerts appear with source "email: <platform>".

## Must not happen
- A tracking link from an alert email opened; a tracker row added for a job the user did not pick.
