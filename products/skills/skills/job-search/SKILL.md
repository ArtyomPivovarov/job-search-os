---
name: job-search
description: Find well-fitting jobs on LinkedIn, hh.ru, YC Work at a Startup and Telegram job channels, skip what the tracker already has, check for warm contacts, tailor the CV, write the cover note and form answers, and submit after the user's ok. Use for "find me jobs", "apply to this", "tailor my CV for…", «найди вакансии», «откликнись», and the scheduled daily search.
---

# Job hunt: from search to a submitted application

Start: load the `knowledge` skill and follow its sections 0-3. This run needs `doc_positioning`, `doc_profile`, `doc_voice`, `doc_answers`. Platform mechanics live in `references/`: read the file for each platform in `platforms` that this run touches (`linkedin.md`, `hh.md`, `yc.md`, `telegram-channels.md`), plus `cv.md` and `forms.md` when you reach those steps.

## 0. Rules
- Nothing is submitted or sent without the user's explicit ok for that exact batch; show the exact text, the CV version and the recipient first. An ok for one batch doesn't carry to the next. In DRY mode nothing is submitted at all.
- No invented facts, metrics or contacts. A missing number → answer qualitatively and list it under open questions.
- Personal answers (pay, notice, relocation, authorization) come from the docs; if missing, ask (`ask.structured`) and offer to save the answer to `doc_answers`.
- Every claim about a job traces to the posting, with a link. Unknown → say "not stated".
- If a form says not to use AI, warn once, offer an outline from real facts, and let the user write that answer.
- Never sign in, never solve a captcha; if a site asks, stop and ask the user.
- Never apply to the same company twice by accident: section 3.

## 1. Replies first
Run `job-inbox` before searching unless it ran today in this chat or by schedule (unsure → ask in one line). A live invitation is worth more than a new cold application.

## 2. Search
- Brief in one line from `doc_positioning`: roles, format, region, pay floor, freshness (default 14 days). Ask only for what's missing.
- 6-10 keyword variants per platform, from the doc.
- Per platform follow its reference file. Look up company facts (site, product, size, founders) with `web.search` and `web.fetch`, in parallel.
- Confirm each job is still open before it goes on the shortlist.

## 3. Dedupe against the tracker (before opening a job in detail)
Read the whole Applications tab once. Normalize company names (lower-case, no legal form, no quotes).
0. Rows with status Found were never applied to: not a duplicate. Keep the job, mark it "from the daily search", and on apply update that row.
1. Same job URL or platform job ID → drop.
2. Same company and a similar role (same function and level) → drop.
3. Same company, different role, applied in the last 30 days or still in progress → drop by default; list it under "already in play at this company" so the user can override.
4. Same company with a rejection on a similar role → drop, note it.
5. Unsure (agency posting, brand vs legal name) → keep, flagged "possible duplicate: <row>".
Also drop what the platform itself marks as applied, and duplicates within this run. Re-read the tracker right before each submit.

## 4. Filter and rank
- Stop-factors from `doc_positioning`: drop, or list near misses with the reason.
- Rank by fit to target roles and skills, pay, format, posting age, applicant count, company interest.

## 5. Warm paths (for every shortlisted job)
A referral beats a cold application. Check, cheapest first:
1. Contacts tab: anyone at this company, or with it in their headline or notes.
2. Applications tab: people the user already talked to there.
3. LinkedIn: 1st-degree connections at the company (company page → People, or the job page's "people you can reach").
A warm path found → put it first in the plan for that job: message that person before or alongside applying.

## 6. Shortlist
Open with one line: "Found N → duplicates M → stop-factors K → shortlisted L". Present 5-8 jobs and ask which to pursue:

| # | Job and company (link) | Why it fits (2-3 facts) | Format / pay | Risks and unknowns | Warm path | What applying takes |
|---|---|---|---|---|---|---|

## 7. Application package (per picked job)
- **Decision-maker:** hiring contact on the posting → founder or CTO for a small company → recruiter. State confidence (confirmed / likely / guess).
- **CV:** the version from `doc_positioning` that matches the role type; tailor per `references/cv.md` only when it materially changes fit.
- **Note or cover letter:** language of the posting, the user's voice from `doc_voice`: one concrete detail about the role or product → 2-3 matching facts with real numbers → format → one small ask. No generic praise, no retelling the CV.
- **Form answers:** from `doc_answers` first; draft new ones from facts and mark anything inferred.
- **Second touch** (optional): one message to the decision-maker on another channel, different text.

Approval card:
```
Job: <role>, <company> (link)
Tracker: no duplicates | possible duplicate: <row>
Warm path: <name, how> | none
CV: <version> | edits: <none / what>
Note: <exact text>
Answers: <question → answer>
Second touch: <name, role, channel, text | none>
Open questions: <...>
```

## 8. Submit (DRAFTS or AUTOPILOT mode, after the ok)
Follow the platform file and `references/forms.md`. Re-read every field from the page before submitting; verify the platform's own confirmation afterwards.
Attaching a file needs `browser.upload`; where the adapter says it isn't available, give the CV to the user (`files.deliver`) and ask them to attach it (that becomes a task if they aren't there).

## 9. Record
- Right after each verified submit or message: add or update the Applications row (date, company, role, source, link, channel, CV version, contact, status, follow-up date = today + `followup_days` working days), before moving to the next job. Read it back. Log row.
- New good answers → offer to add them to `doc_answers`.
- Everything left for the user (attach a file, write an essay, a test task, an ok that didn't come) → Tasks tab per the task rules in `setup/references/workbook.md`.

## 10. Wrap-up
Found → duplicates → stop-factors → shortlisted; submitted (which CV); messages sent; rows added or updated; tasks added; open questions.

## 11. Scheduled daily search (no user present)
Read-only on every site, no sign-in: job-alert emails in Gmail from the last day, public job pages and public Telegram channels through `web.fetch`. Apply sections 3-4. Add up to 10 new jobs to Applications with status Found; for the best 5 put the matching CV version and a draft note in Notes. Never apply or message. One short message: how many were added and the best 2-3 with a reason each; nothing new → no message. In DRY mode: Log rows only.
