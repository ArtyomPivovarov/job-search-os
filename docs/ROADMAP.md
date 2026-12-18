# Roadmap

Nothing here is done yet. Each item becomes its own change with a version bump where behaviour changes.

## Platforms
On hold: only Claude is developed for now (DECISIONS 19). The items below wait until other platforms are reopened.

- [ ] Run the test scenarios on ChatGPT / Codex; move `chatgpt.md` to `status: tested` only after they pass.
- [ ] Run the test scenarios on Gemini CLI; move `gemini-cli.md` to `status: tested` only after they pass.
- [ ] Check Antigravity CLI (the Gemini CLI docs say it replaced Gemini CLI for unpaid-tier and Google One users): extension format, skills, install.
- [ ] Decide what to do with channels where no browser is available (LinkedIn, hh.ru, YC, Telegram Web): skip with a weekly reminder, a manual checklist, or notification emails only.
- [ ] Confirm the not-confirmed rows in `chatgpt.md` and `gemini-cli.md` (Gmail and Drive plugin actions, Google Calendar, `ask.structured`, schedules as cloud or device runs, memory).
- [ ] Gemini app: check whether uploaded skills keep `references/` and can reach Gmail, Sheets and Calendar; write an adapter if so.
- [ ] Claude apps: confirm how to add this GitHub marketplace in the desktop and web apps and whether per-skill zip uploads work; update the README install section.
- [ ] CI: confirm `npm install -g @anthropic-ai/claude-code` and `claude plugin validate` run without sign-in on GitHub runners.

## Functionality
- [ ] Audit key and status consistency across skills. Known so far (found during 0.2.0, not fixed):
  - [ ] `platforms` uses `yc`, but keys and task keys use `waas` (`autopilot_waas`, `limit_waas_per_day`, `waas:<job id>`).
  - [ ] `plugin_version` defaults to 0.1.0 in `workbook.md` while the plugin was 0.1.2; no rule says when setup updates it.
  - [ ] The autopilot stop line keys on status Call / Interview or a matching calendar event; after the status moves on (Test task, Offer) or the event is in the past, the rule can stop applying.
  - [ ] `status_open` ("waiting for a reply") doesn't say where Viewed and In conversation belong.
  - [ ] Which daily limit covers autopilot replies in Gmail is unclear: `limit_email_per_day` is described as "cold emails".
  - [ ] The `knowledge` docs-per-run table gives job-inbox `doc_profile` and `doc_voice`, but job-inbox section 4 uses `doc_answers` "if loaded".
  - [ ] `setup` isn't in that table, though it reads and writes all four docs.
- [ ] New skills: `interview-prep`, `interview-debrief`, `weekly-review`, `offer-compare`, `health-check`.
- [ ] A "risk → where it is handled" table for the safety rules.
- [ ] Move every `[verify]` mark in the reference files to `products/skills/KNOWN_LIMITATIONS.md`.
- [ ] 10-15 scenarios in `tests/scenarios/` (format in its README), including safety ones: stop line after a call, suspicious email, DRAFTS cap on a draft platform, missing capability.

## Onboarding
- [ ] `setup` as a 15-20 minute wizard.
- [ ] Demo mode on invented data (a sample workbook and docs on example.com people and companies).
- [ ] The first message after install: what to say first and what will happen.

## Guide (RU and EN)
- [ ] QUICKSTART
- [ ] GUIDE
- [ ] SETTINGS (every key, default, effect)
- [ ] FAQ
- [ ] TROUBLESHOOTING
- [ ] PRIVACY_AND_SAFETY (extend the current one with per-platform notes)
