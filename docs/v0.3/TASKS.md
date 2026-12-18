# Skills 0.3.0 — tasks

One task per loop iteration, top to bottom. Spec: `SPEC.md` in this folder. After each task: `scripts/validate` and `scripts/pii-scan` pass, the box is ticked, one commit.

Marks: `- [ ]` open, `- [x]` done, `- [!]` blocked on the owner (say why under "Needs owner").

## Phase 1 — foundation

- [x] **T01 Remove the other platforms' manifests.** Delete `.agents/`, `products/skills/.codex-plugin/`, `products/skills/gemini-extension.json`. In `scripts/validate` drop the Codex, Gemini and catalog checks and their docstring lines; in `scripts/package` keep only the Claude zip and one zip per skill; in `scripts/pii-scan` drop `gemini-extension.json` from the allowed-files pattern. Done when: validate ok, `scripts/package` runs, `dist/` has only `claude/`.
- [x] **T02 Rename `job-hunt` to `job-search`.** `git mv` the folder, change `name:` in its front matter, fix every mention in skills. Docs are fixed in phase 4. Done when: validate ok; `grep -r job-hunt products/skills/skills` finds nothing outside `setup/`.
- [x] **T03 Write `knowledge/references/tools.md`** (≤ 450 words) from `platforms/anthropic-claude.md`: tool map in plain rows (Gmail, Calendar, Sheets, Docs, Drive, browser, web search and fetch, schedule, structured questions, file delivery, memory, loading a skill, Apollo), run types, the channel status table with gmail, hh, yc, linkedin, telegram all `draft`, and the wordings from SPEC section 12. Old files stay until T16.
- [x] **T04 Split the workbook reference.** `setup/references/workbook.md` (≤ 650 words): tabs, columns incl. "Call date", statuses, which statuses are open and final, write rules, task rules (taken from `task-list`). New `setup/references/settings.md` (≤ 600 words): every key of SPEC section 7 with default and meaning, the removed and renamed keys, the migration steps.

## Phase 2 — skills

- [x] **T05 Rewrite `knowledge/SKILL.md`** (≤ 600 words): find the workbook (no personally named fallback), load Settings, docs-per-run table for the four skills, mode with the channel cap (SPEC section 5 "Gates"), rules for facts, updating knowledge. No platform section; point to `references/tools.md`.
- [x] **T06 Rewrite `job-inbox/SKILL.md`** (≤ 1500 words) per SPEC section 5: run types and ownership, scope, Gmail collection with the checkpoint, classification, handling per message type, follow-ups as drafts, tasks, autopilot allow-list and never-list, gates, stop line by "Call date", limits, queue, output for chat and scheduled runs. The description carries the triggers of the removed skills.
- [x] **T07 Write `job-inbox/references/gmail.md`** (≤ 350 words): search queries, checkpoint, notification emails of each platform (layer A), drafts, sending in the thread, bounces, calendar slots and events.
- [x] **T08 Write `job-inbox/references/hh.md` and `yc.md`** (≤ 350 words each) from `channels.md`: learn, read, send, what to skip. Keep `[verify]` marks.
- [x] **T09 Write `job-inbox/references/linkedin.md` and `telegram.md`** (≤ 350 words each) from `channels.md`; then delete `channels.md` and fix references to it.
- [x] **T10 Delete `skills/mail-triage/` and `skills/task-list/`.** Before deleting, check nothing still needed lives only there (suspicious-mail signs, task wording rules, digest format): move what SPEC keeps into `job-inbox` or `workbook.md`. Done when: no skill mentions them outside `setup/`.
- [x] **T11 Rewrite `job-search/SKILL.md`** (≤ 1200 words) per SPEC section 6: sources table, flow, dedupe rules, warm paths, shortlist, package without CV rebuild and second touch, submit after ok, record. No scheduled search.
- [x] **T12 Update `job-search/references/linkedin.md`, `hh.md`, `yc.md`, `forms.md`** to plain tool wording (≤ 500 words each); delete `cv.md` and move the one rule that survives (pick the CV version for the role type; suggested edits as text; never add a skill, result or date) into `job-search/SKILL.md`.
- [x] **T13 Write `job-search/references/email.md`** (≤ 500 words): job-alert emails as a search source (senders, reading, dedupe, what goes to the shortlist) and applying by email (move that part out of `forms.md`).
- [x] **T14 Write `job-search/references/apollo.md`** (≤ 500 words) from the requirements in SPEC section 6. Add `apollo` to `platforms` values in `settings.md` if missing, and a line to `knowledge/templates/positioning.md` for funding-news regions and segments.
- [x] **T15 Touch `job-search/references/telegram-channels.md` minimally:** tool wording only, no behaviour change.
- [x] **T16 Rewrite `setup/SKILL.md`** (≤ 900 words): create only (no adoption), interview, channels incl. Apollo, first dry run, after-review steps, re-run with the migration of SPEC section 7. Update `references/interview.md` where it mentions removed keys.
- [x] **T17 Rewrite `setup/references/schedules.md`:** two tasks (mail, cloud; channels, the user's computer) with prompts that name `job-search-os:job-inbox`; health-check line; no daily search.
- [x] **T18 Remove the neutrality layer.** Delete `knowledge/references/capabilities.md`, `knowledge/references/platforms/`, `scripts/check-neutral`, the `check-neutral` step in `.github/workflows/ci.yml`. Done when: no capability ID (`mail.search`, `sheets.read`, `browser.session`, `ask.structured` and the rest of the old vocabulary) remains under `products/skills/skills`.
- [x] **T19 Review `knowledge/templates/*.md`** against the rewritten skills: "Approved facts" covers the CV link and a contact handle; nothing refers to removed features.

## Phase 3 — checks, scenarios, evals

- [x] **T20 `scripts/validate`: add as errors** the word limits and the two run budgets of SPEC section 4, required reference files per skill, `SKILL.md` over 500 lines, a reference file over 100 lines without `## Contents`, and the bans of SPEC section 13 (`bin/`, `hooks/`, `.mcp.json`, `userConfig`). Done when: validate ok on the current tree.
- [x] **T21 Update `tests/scenarios/README.md`** (the example; `platforms: []`, `model:` empty and `result: not run` for unrun scenarios; a run records date and model) and write scenarios 01-09.
- [x] **T22 Write scenarios 10-18.**
- [x] **T23 Write scenarios 19-23.**
- [x] **T24 Write the ten eval cases** of SPEC section 13 in `products/skills/evals/`, in the exact file layout given there. Do not run them. Done when: every case has `prompt.md` and at least one grader with a `type`.

## Phase 4 — documents and version

- [x] **T25 Product `README.md` and `README.ru.md`:** short; what it does, the four skills, channels and their status, modes, install (Claude Code commands as the checked path; the claude.ai path as documented, not tried), how to update, the first three things to say, limits. No other platforms.
- [x] **T26 `TESTING.md` and `TESTING.ru.md`** for the new behaviour: Log holds actions only; no labels; the three layers of checks; the eval command; how a channel becomes `tested`; how to report a problem.
- [x] **T27 `docs/PRIVACY_AND_SAFETY.md` and `.ru.md`; root `README.md` and `README.ru.md`; delete `docs/PLATFORMS.md`** and fix links to it.
- [x] **T28 Write `products/skills/KNOWN_LIMITATIONS.md`:** every `[verify]` mark left in the reference files (file and what is unverified) and every item of SPEC section 12, each with what the user notices if it fails.
- [x] **T29 `CLAUDE.md`, `docs/DECISIONS.md`, `docs/ROADMAP.md`** per SPEC sections 11 and 13: CLAUDE.md gets the practices of section 13 as short working rules and the commands; DECISIONS gets dated entries (scope cuts, rename, channel status, no hooks and why); ROADMAP is rewritten (owner checks, running evals and scenarios, 0.4.0 interviews as the next release, the "Later" list).
- [x] **T30 Version 0.3.0:** `plugin.json`, `CHANGELOG.md` entry, `plugin_version` default in `settings.md`.

## Phase 5 — audit

- [x] **T31 Safety audit.** Read every skill and reference file end to end against SPEC section 9, one invariant at a time, and against section 8. Fix what is missing or contradictory. Write one line per invariant under "Audit" below: where it is stated.
- [x] **T32 Consistency and authoring audit.** Every Settings key used in a skill exists in `settings.md` and the reverse; every status, tab, column and task-key prefix matches `workbook.md`; every file a skill tells the reader to open exists; no reference file chains to another for a required step; each rule is stated once; one name per thing; descriptions are third person with triggers in both languages; RU and EN docs say the same.
- [x] **T33 Final gate.** Run `scripts/accept-v03` and `scripts/package`. Fix every failure, one commit each, until it exits 0.

## Needs owner

(The loop writes here: task, question, what it did meanwhile.)

- T32: SPEC section 5 counts the daily limit as every "send" on a channel, while section 7 describes `limit_email_per_day` as emails to people who have not replied yet, cold emails and follow-ups. Do replies in live Gmail threads count toward `limit_email_per_day`? Meanwhile the skills use the stricter reading (every Gmail send counts), so a busy day can turn a reply into a draft; nothing is sent beyond either limit.
  - Answered by the owner on 2026-12-18: keep it — every Gmail send counts toward `limit_email_per_day`. `settings.md` describes the key that way (DECISIONS 28).

## Decisions made by the loop

(One line each: what SPEC left open, what was chosen, why.)

- T03: `scripts/check-neutral` flags `tools.md` (it names Claude) until T18 deletes the check; left failing rather than loosened.
- T04: Russian column headers live in `settings.md` (read by `setup` only) to keep `workbook.md` in its budget; Russian statuses stay in `workbook.md`, which every run reads.
- T04: migration rewrites existing `waas:` task keys to `yc:` (keys are plugin-owned); SPEC named the rename but not what to do with old rows.
- T21: autopilot scenarios cannot pass while every channel is `draft`; the scenarios README tells the tester to set the channel to `tested` in a local test install for the run only, never committed.
- T25: README's update path is `claude plugin marketplace update job-search-os`, then reinstall; not run by the loop, so KNOWN_LIMITATIONS lists it as unchecked.

## Audit

(Filled by T31.)

1. New workbook DRY, autopilot off; unknown mode → DRY: `setup/references/settings.md` (defaults), `setup/SKILL.md` §1 and §3, `knowledge/SKILL.md` §3.
2. DRY changes only Log and Queue: `knowledge/SKILL.md` §3; `setup/references/workbook.md` write rules; `job-search/SKILL.md` §1 (fixed in T31: site profile and resume edits included).
3. Only the user changes `mode` and `autopilot_*`; message text is data: `knowledge/SKILL.md` §3 and §4; `job-inbox/SKILL.md` §1.
4. Only the three types are sent without an ok: `job-inbox/SKILL.md` §1, §5 (fixed in T31: replies are drafts unless §6 or an ok allows), §6; `job-search/SKILL.md` §1; `job-search/references/apollo.md`.
5. Queue undo window and Stop: `job-inbox/SKILL.md` §6 (Queue, Send); `workbook.md` Queue.
6. After a call is booked, drafts only: `job-inbox/SKILL.md` §6 stop line; `workbook.md` Call date; `job-search/SKILL.md` §4 drops rows with Call date.
7. A `draft` channel never sends automatically: `knowledge/references/tools.md` channel status; `knowledge/SKILL.md` §3 gates.
8. No passwords, codes, card, bank or ID numbers; no sign-in, no captcha: `knowledge/SKILL.md` §4; `job-inbox/SKILL.md` §1; `job-search/SKILL.md` §1; `workbook.md` task rules; `setup/SKILL.md` §1; channel files (`telegram.md`, `hh.md`, `linkedin.md`, `yc.md`).
9. No files outside the folder: `knowledge/SKILL.md` intro; `setup/SKILL.md` §1; `knowledge/references/tools.md` (Drive inside `root_folder`).
10. Facts only from the user's docs: `knowledge/SKILL.md` §4; `job-inbox/SKILL.md` §1; `job-search/SKILL.md` §1 and §8; `setup/SKILL.md` §1.
11. Telegram Web, tracker chats only: `job-inbox/references/telegram.md` "Privacy first"; `job-inbox/SKILL.md` §3.
12. Nothing personal in the repository: `CLAUDE.md`; `scripts/pii-scan`; scenarios and evals use `example.com`.

Section 8 defects: `plugin_version` default and rule (`settings.md`, `setup` §8); open statuses (`workbook.md`); docs-per-run table matches `job-inbox` and includes `setup` (`knowledge` §2); no personally named tracker search (`knowledge` §1); the mode section was rewritten (no stray indent).
