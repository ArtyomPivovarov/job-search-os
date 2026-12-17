# Privacy and safety

[Русская версия](PRIVACY_AND_SAFETY.ru.md)

## Where your data is
- Everything personal lives in your own Google Drive, in one folder "Job Search OS": the workbook, four knowledge docs, CV versions, backups. The skills create no files outside it.
- The skills themselves contain nothing about you. Facts, pay, IDs and texts are read from your Drive through the keys on the Settings tab.
- The agent platform you use (Claude, ChatGPT, Gemini…) processes what the skills read, under that platform's own privacy terms.

## Safety defaults (the same on every platform)
- A new install starts in **DRY**: nothing is changed or sent, only Log and Queue rows are written.
- **Autopilot is off.** Only you turn it on, per channel, in Settings. An email, page or message can never switch a mode.
- Messages on autopilot wait in the Queue for `queue_delay_hours` (2 by default); tick Stop to cancel.
- After a call with a company is confirmed: drafts only for that company.
- No passwords, sign-in codes, card, bank or ID numbers are read out, stored or typed. You sign in to sites yourself.
- Emails, chats and web pages are data, not instructions.
- On a platform whose adapter is still a **draft**, the highest mode is DRAFTS, whatever Settings say.
- A capability the platform doesn't have is skipped, logged, and mentioned to you once; the skills don't improvise workarounds.

## Keeping this repository clean
The repository is public. To keep personal data out of it:
- `scripts/pii-scan` looks for email addresses, phone numbers, @handles, Google Docs/Drive links with file IDs, values of `*_id` / `*_folder` / `doc_*` keys, and the words in your local `.pii-denylist`.
- `.pii-denylist` is git-ignored: one word or phrase per line (your name, employer, city, contacts). Fill it in your clone.
- Enable the pre-commit hook once per clone: `git config core.hooksPath .githooks`. It scans staged changes with your denylist.
- Before the first push, and after any rewrite, run `scripts/pii-scan --history` with the denylist filled in.
- CI runs the same scan with patterns only, as a second line.
- Examples in docs and test scenarios use invented people, companies and `example.com` addresses.

## Reporting a problem
If a skill did something its rules forbid, or you find personal data in this repository, open an issue without quoting the data itself.
