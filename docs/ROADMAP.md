# Roadmap

Each item becomes its own change with a version bump where behaviour changes.

## Owner checks for 0.3.0
Not verified by the build; details and symptoms in `products/skills/KNOWN_LIMITATIONS.md`.
- [ ] Install from the GitHub marketplace in claude.ai (Customize → Plugins → Add → Add marketplace) and in the desktop app; update the README.
- [ ] The update path: `claude plugin marketplace update job-search-os`, then reinstall.
- [ ] A skill reading `setup/references/workbook.md` from another skill in every Claude app.
- [ ] A scheduled cloud run sees the plugin's skills and the Gmail, Sheets and Calendar connectors.
- [ ] A scheduled device run can use the desktop app's browser.
- [ ] Browser file upload; attaching a file to a Gmail draft.
- [ ] What the notification emails of LinkedIn, hh.ru and YC contain.
- [ ] Every `[verify]` mark in the reference files.

## Running the checks
- [ ] Run the evals: `claude plugin eval products/skills --ablation none --runs 1 --max-cost-usd 5`; fix what fails.
- [ ] Run the scenarios in `tests/scenarios/` per channel on live test accounts, recording date and model; mark a channel `tested` in `tools.md` only when all its scenarios pass. Order: gmail, hh, yc, telegram, linkedin last.
- [ ] CI: confirm `npm install -g @anthropic-ai/claude-code` and `claude plugin validate` run without sign-in on GitHub runners.

## Next release: 0.4.0 — migrating 0.1.x workbooks
A workbook with the user's own statuses (`status_*` keys) is migrated in place instead of refused. Spec: `docs/v0.4/SPEC.md`; statuses, extra tabs and version decided by the owner, the rest waiting for review.

## Then: 0.5.0 — metrics and dashboards
A Dashboard tab in the user's workbook (formulas only) and a local admin dashboard from the repository, evals, scenarios and public GitHub numbers; no telemetry. Draft spec: `docs/v0.5/SPEC.md`, version decided by the owner, the rest waiting for review.

## Then: 2.0.0 — interviews
Preparation, practice and debrief. Draft spec: `docs/v2.0/SPEC.md`, waiting for the owner's review.

## Later
- Enforce send rules in code instead of instructions only.
- Other platforms (Codex, ChatGPT, Gemini, generic Agent Skills clients), from scratch when reopened.
- Adopting a spreadsheet that was never a Job Search OS workbook; a separate tasks spreadsheet.
- Sorting the whole inbox (money, accounts, personal, newsletters); Gmail labels and sender rules.
- CV rebuild to PDF; a "second touch" on another channel; a scheduled daily search.
- Autopilot follow-ups.
- Telegram job channels: develop and test.
- Channels without a browser: a weekly reminder or a manual checklist.
- New skills: `weekly-review`, `offer-compare`, `health-check`.
- Onboarding: demo mode on invented data; a first message after install.
- Guides in RU and EN: QUICKSTART, GUIDE, SETTINGS, FAQ, TROUBLESHOOTING.
