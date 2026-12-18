# Apollo: funded, hiring companies and cold email

Purpose: find companies that raised money recently, hire, and fit `doc_positioning`; find a recruiter or founder there; send a tailored cold email after the user's ok; record it in Contacts. Never automatic. Replies arrive in Gmail and belong to `job-inbox`.

## Credits first
- Check the account's credit usage before anything else.
- Searches are free; revealing a person's email costs a credit. Say the cost before any reveal and the balance after.
- A tool or filter the plan refuses → do not retry; fall back to funding news through web search. (Seen on a free plan: funding-date and job-title filters and agent tools refused; organization lookup by domain or name and people search by organization and titles allowed. [verify, plan limits change])

## Companies
- Web search for funding news in the regions and segments listed in `doc_positioning` ("Funding news"), rounds within about 3-4 months.
- Record per company: round, amount, date, source link, domain.
- Exclude every company already in Applications or Contacts, by normalized name and by domain. A company with a live process gets no cold email: tell the user instead.
- Resolve in Apollo by domain, then by name. Accept a match only when the domain is the same; otherwise skip it and list it as "not found".
- Check that it hires (careers page or job posts) and note one role that fits.

## People
- Titles: recruiter, talent, people, founder, CEO, CTO, head of engineering. 1-2 per company.
- A catch-all mail domain → mark the mailbox "unverified".
- Show the list (company, round, person, title, why) → ok → reveal, at most 10 per call → report credits used and the balance.

## Emails
- Gmail drafts from `job_mailbox`; plain text, 90-130 words; voice from `doc_voice`; facts only from `doc_profile`.
- The first line is about them (the round, the product, the role); then 2 matching facts; one ask (a short call or where to apply).
- Never the same text to two people; one email per company first, the second person only if the first does not answer.
- In DRY: no drafts; Queue rows with status "Dry run" and the exact text.

## Send
- Only after the ok for the shown batch, within `limit_email_per_day`, inside the recipient's working hours (their time zone from the company location); otherwise keep the drafts and say when to send.
- Verify each message in Sent. Failed → task, no retry.

## Record
- A Contacts row per person: name, headline, profile or email, status Sent, message date, subject in "Message text", follow-up date = today + `followup_days` working days, a note starting "Apollo <date>: <round, amount, source link>".
- Log rows "send" (or "draft"); task key `apollo:<domain>` for anything left for the user.
- Follow-ups are drafts handled by `job-inbox`.
