---
name: task-list
description: Keep the user's single job-search task list in the workbook's Tasks tab — add tasks from emails, recruiter replies and chat without duplicates, update and close them, and report what's due. Use for "add a task", "what's on my list", "done with X", «добавь задачу», «что у меня по задачам», and inside mail-triage, job-inbox and job-search runs.
---

# Task list: everything the user has to do themselves

Start: load the `knowledge` skill and follow its sections 0-3 (skip if the calling skill already did). The Tasks tab is `tab_tasks`, in `tasks_spreadsheet_id` if that key is set, otherwise in the workbook. Columns and dropdown values: the `setup` skill's `references/workbook.md`; the sheet's own wording wins. In DRY mode nothing is written to the Tasks tab: each task that would be added, updated or closed becomes a Log row.

## 1. What becomes a task
Only things that need the user personally:
- a reply that needs their decision or a fact the approved facts don't cover (offer, pay beyond the stated range, relocation, documents);
- a booking link to pick a time; a call to prepare for (deadline = the call);
- a test task or form with a deadline;
- a file to attach or a form to submit that the browser can't do for them;
- a message that failed to send;
- with `mail_scope` = `all`: a bill, a failed payment, a security alert to check, a personal email asking something;
- anything they ask to add in chat.

Not tasks: newsletters, job alerts, notifications with nothing to do, messages the autopilot is sending (those live in the Queue), suspicious emails (digest only).

## 2. How to write one
- **Task:** object first, then a verb, about 80 characters: "<Company>: answer about salary expectations".
- **Area:** the sheet's own list; job search is the default.
- **Priority:** High = deadline within 48 h, an interview invite, an offer, a failed payment, a security alert. Medium = needs them this week. Low = no date.
- **Status:** new tasks start in Inbox. The user moves them.
- **Deadline:** only a date the source states or clearly implies. Otherwise empty.
- **Source:** mail / job replies / chat / manual, in the sheet's wording.
- **Link:** the Gmail thread URL, the platform thread or the tracker row. Never a link taken from inside an email body.
- **Context:** 1-3 sentences: who, what they want, where the draft is. Never codes, passwords, card, account or ID numbers.
- **Key:** `gmail:<threadId>`, `linkedin:<slug>`, `hh:<vacancy id>`, `waas:<job id>`, `telegram:<handle>`, `tracker:<tab>:<row>`, `chat:<date>-<short>`.

## 3. Duplicates, updates, closing
- Before adding, read the whole tab and look for an open task with the same key, or the same company or person and the same kind of action. Found → update Context, Deadline and Updated instead of adding a row.
- The user edits the sheet by hand: never overwrite their Status, Priority, Deadline or wording unless the source clearly moved on.
- A scheduled run closes a task only when the source shows it's done (they replied in that thread, the call took place, the payment went through): status Done, and the reason in Outcome. A rejection or a closed job → Cancelled with the reason. Never delete rows.
- Waiting: the user did their part and the other side owes a reply. A reply arriving → back to Inbox if they must act again, otherwise Done.
- When the autopilot takes over something that was a task, set Owner to Autopilot and keep the row until the message is sent.

## 4. In chat
- "Add a task …" → add it, fill what they said, ask nothing unless the task itself is unclear; confirm in one line with the sheet link.
- "What's on my list" → open tasks grouped: overdue; today and tomorrow; High without a date; the rest as a count. One line each.
- "Done with X" → close the matching task.

## 5. In scheduled runs
After the calling skill finishes, add or update tasks for every item from section 1 and give it one line for its message: "Tasks: +N new, M closed, K overdue", naming the most urgent new one. Sheet unavailable → say so; the items still go into the digest.
