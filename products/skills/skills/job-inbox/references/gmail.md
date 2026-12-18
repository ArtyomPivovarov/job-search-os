# Gmail and Calendar

Mailbox: `job_mailbox`; another account connected → say so, read only, send nothing. Never delete, archive, mark read or mark spam.

## Search after the checkpoint
Add `after:<checkpoint date, YYYY/MM/DD>` to each query, page through all results, drop threads with nothing newer than the checkpoint.
- Applicant-tracking senders: `from:(greenhouse.io OR lever.co OR ashbyhq.com OR workablemail.com OR smartrecruiters.com OR myworkday.com)`.
- Platforms: `from:(hh.ru OR workatastartup.com OR ycombinator.com OR linkedin.com)`.
- Tracker: `from:(<domains and names of rows in scope>)`, in batches of about 20.
- Calendar invites: `filename:ics OR subject:(invitation OR приглашение)`.
- Job words, primary inbox: `category:primary (interview OR position OR vacancy OR вакансия OR собеседование OR отклик OR интервью)`, plus the user's other languages.

Read the whole thread before acting; copy addresses only from it.

## Notification emails (cloud run)
Never reply to one and never open its links. Match the row by company, role or person.
- **LinkedIn:** "<name> sent you a message", "your application was viewed", "<name> accepted your invitation". [verify which carry the message text]
- **hh.ru:** invitation, rejection, viewed, a new employer message. [verify which carry the message text]
- **YC Work at a Startup:** a founder's message. [verify whether the text is included]
- **Job alerts** (vacancy digests): counted, left for `job-search`.

When the email holds the message text, draft the reply into the task; otherwise the task only.

## Drafts and sending
- Reply inside the existing thread; never start a new thread to someone who is answering.
- After a send, find the message in Sent; not there → Error.
- A bounce marks the address bad: note it in the row, no resend; task "<Company>: find another way to reach <name>".

## Calendar
- Free slots: 2-3 inside `work_hours` on the next 2-5 working days, in both time zones.
- Create an event only for a slot the other side picked, or after the user's ok in chat: "Call: <Company> — <name>", meeting link and thread link in the description.
- An invite they sent: accept nothing; status Call or Interview, "Call date", task to confirm.
