# Decisions

Newest last. Each entry: date, decision, why.

## 2026-12-17 — Restructure into a multi-product repo, skills 0.2.0

1. **License MIT; no other products yet.** Owner's choice. `products/` holds only `skills/` until another product exists.

2. **One `skills/` tree, three manifests side by side, no build step for Claude or Codex.** `products/skills/` holds `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` and `gemini-extension.json` around the same `skills/` folder. `claude plugin validate --strict` passes with the other manifests present (checked locally), and Codex installs and lists the skills from the same folder. No copies of the skills exist in git.

3. **Codex manifest at `.codex-plugin/plugin.json`, not a root `plugin.json`.** Both are documented. The `.codex-plugin/` form is what the Codex scaffold writes, is namespaced like `.claude-plugin/`, and keeps a bare `plugin.json` from sitting in the folder Claude Code also reads. It has no `interface` block: its fields weren't needed and weren't verified.

4. **Codex catalog at the repo root, `.agents/plugins/marketplace.json`.** Codex looks for catalogs only at the repo root, so `codex plugin marketplace add owner/repo` needs a file there. It is one entry pointing at `./products/skills`, not a copy. Checked locally: Codex reads this file, not the legacy `.claude-plugin/marketplace.json`.

5. **Gemini CLI: no manifest at the repo root; install from a local path.** Gemini CLI installs extensions from the root of a GitHub repo, and a root `gemini-extension.json` would need `skills/` at the root too. Minimal answer: users clone and run `gemini extensions install ./job-search-os/products/skills`; `scripts/package` also builds `dist/gemini-cli/job-search-os/`. Revisit if Gemini CLI documents subfolder installs.

6. **The Claude adapter is `platforms/anthropic-claude.md`, not `claude.md`.** On case-insensitive file systems (macOS default) `claude.md` is the same file name as `CLAUDE.md`, and Claude Code loaded it as project instructions while we worked in that folder. The other adapters keep plain names.

7. **What "neutral" means.** Skills outside `references/platforms/` may not name agent platforms, their apps or UI, connector or runtime tool names, `mcp__` prefixes, the `job-search-os:<skill>` namespace, or the word "connector". They may name the user's data stores (Gmail, Google Drive, Sheets, Docs, Calendar, Gmail search syntax) and the job sites (LinkedIn, hh.ru, YC, Telegram): those are the domain and are the same on every platform. The token list lives in `scripts/check-neutral`.

8. **Vocabulary beyond the minimum.** Added because the 0.1.2 skills use them: `mail.spam` (offer to mark suspicious mail as spam), `browser.upload` (forms with file inputs), `web.fetch` and `web.search` (public Telegram channels, company lookups), `files.deliver` (give the CV to the user), `skill.invoke` (skills load each other; scheduled prompts name skills), and run types (chat, cloud, device) inside `schedule`.

9. **Platform detection by self-identity first, then tools.** The agent's own system instructions name the product reliably; tool names overlap between platforms (Codex also lists skills as `job-search-os:<skill>`, so that namespace is no longer a Claude sign). Unsure → `generic.md`.

10. **Mode cap on draft platforms without touching Settings.** On `status: draft`, AUTOPILOT runs as DRAFTS and `autopilot_*` are treated as `off`; Settings keep their values, so moving to a tested platform restores the user's choice. One Log row, one sentence to the user per run.

11. **`generic.md` is `status: draft`.** Unknown tools on an unknown platform never get autopilot.

12. **Scheduled prompts use `<SKILL:name>` placeholders.** The neutral texts stay in `setup/references/schedules.md`; the adapter's `skill.invoke` row says how to write the name (Claude: `job-search-os:<skill>`, as in 0.1.2).

13. **Languages.** Skills: English. Documents for users exist in EN and RU (`X.md` English, `X.ru.md` Russian): root and product README, TESTING, PRIVACY_AND_SAFETY. Engineering documents are English only: PLATFORMS, DECISIONS, ROADMAP, CLAUDE.md, test scenario format. The 0.1.2 Russian README and TESTING became `*.ru.md`.

14. **Commit identity.** The repo is public, so this clone uses the owner's GitHub noreply address as `user.email` (repo-local setting; the global one is untouched). `pii-scan --history` fails on any other author or committer email.

15. **Scripts in Python 3.9+, standard library only**, no file extension, so they run on a stock macOS and in CI without installs. CI installs the Claude Code CLI from npm only for `claude plugin validate`; locally `scripts/validate` warns and skips it if `claude` is missing.

16. **`pii-scan` details.** Findings print masked, so the scan itself never leaks into CI logs. Handles are matched from 5 characters (Telegram's minimum). Allowed: `example.com/.org/.net`, GitHub and Anthropic noreply addresses, a few placeholder handles, the owner name only in manifest `name` fields and the LICENSE copyright line, and the `<owner>/job-search-os` repository slug. CI runs patterns only; the denylist stays local and is enforced by the pre-commit hook.

17. **Version 0.2.0 for every manifest**, with `plugin.json` as the source of truth; `scripts/validate` fails if versions differ or CHANGELOG lacks the entry. The Claude marketplace entry carries no version (plugin.json wins anyway).

18. **Inconsistencies found in skill logic are recorded, not fixed** (see ROADMAP, "Audit key and status consistency"), to keep 0.2.0 behaviour on Claude equal to 0.1.2.

## 2026-12-18 — Focus on Claude

19. **Only Claude is developed for now; the other platforms' groundwork stays as is.** Owner's choice. The neutral skills, the capability vocabulary and `anthropic-claude.md` cost nothing on Claude, so they stay. The Codex and Gemini manifests, the Codex catalog and the draft adapters `chatgpt.md` and `gemini-cli.md` stay in the repo, unmaintained and marked draft, until the owner reopens other platforms. Skill and adapter changes are checked on Claude only; `scripts/check-neutral` still requires a row per capability in every adapter, so a new capability gets a "Not confirmed" row in the draft adapters.

## 2026-12-18 — Skills 0.3.0: a small Claude-only plugin

Spec: `docs/v0.3/SPEC.md`.

20. **Claude only; the neutrality layer is removed.** The Codex and Gemini manifests, the Codex catalog, the capability vocabulary, the platform adapters and `scripts/check-neutral` are deleted. Skills name Claude tools through one short map, `knowledge/references/tools.md`. Supersedes 2-12 and 19. Owner's decision; why: fewer instructions per run, so rules are followed.

21. **Four skills.** `mail-triage` and `task-list` are folded into `job-inbox` (their triggers move to its description); task rules live once in `setup/references/workbook.md`. Sorting the whole inbox, Gmail labels and sender rules are dropped. Why: one owner per job, and a cloud run that fits its word budget.

22. **`job-hunt` is renamed `job-search`.** Owner's decision, as part of the 0.3.0 scope (SPEC section 2). Scheduled prompts made under 0.2.0 name the old skills and must be recreated.

23. **Out of scope for 0.3.0:** adopting an existing tracker and the `status_*` keys, a separate tasks spreadsheet, the CV rebuild to PDF, the "second touch", the scheduled daily search, autopilot follow-ups and any automatic first message, development of Telegram job channels. Interview preparation is the next release, 0.4.0. Owner's decision (SPEC section 2); they go to the ROADMAP "Later" list.

24. **Autopilot sends three message types only**, in an existing thread where the other side wrote last: slots, the confirmation of a picked slot, answers covered by approved facts. A filled "Call date" stops all automatic sending to that company. Why: the goal is a booked call; everything after it needs the user.

25. **Channel status, all `draft` at release.** `tools.md` lists gmail, hh, yc, linkedin, telegram as `draft` or `tested`; a channel becomes `tested` only after its scenarios pass, and only the owner changes it. A `draft` channel works up to DRAFTS. Why: nothing is called tested until it is.

26. **No hooks, no bundled MCP servers, no `bin/`, no `userConfig`.** Hooks are ignored in the chat app, and a plugin hook would act on every session of the user, not only on job-search work; `bin/` blocks installation in the Claude apps; the apps show no dialog for `userConfig`. Safety rules live in the skills and are checked by scenarios and evals. Enforcing send rules in code stays on the ROADMAP.

27. **Word limits and run budgets are hard**, checked by `scripts/validate`. Why: the cloud run reads `knowledge`, `tools.md`, `job-inbox`, `gmail.md` and `workbook.md` every time; a budget keeps it small enough to follow.

28. **`limit_email_per_day` counts every Gmail send**, replies in live threads included, manual and automatic together. SPEC section 5 (every send on a channel) and section 7 (people who have not replied, cold emails, follow-ups) disagreed; the owner chose the stricter reading. A busy day can turn a reply into a draft; nothing is sent beyond the limit.

## 2026-12-18 — Review of PR #1: where the skills leave SPEC.md

`docs/v0.3/SPEC.md` is frozen since the `v0.3-loop-start` tag (`scripts/accept-v03` fails if it changes) and is deleted with `docs/v0.3/` after the release, so it is not updated. The skills, the scenarios and `CHANGELOG.md` are the source of truth. The review found seven defects in the spec's own rules; the fixes below are the decisions.

29. **A queued message is re-checked when it is due, and expires.** SPEC section 7 ("Queue") re-checked only mode, gates, Stop and the thread. Before each queued send `job-inbox` now also checks the stop line and the daily limit, re-checks every slot (a slot taken or under 24 hours away → Stopped, slots proposed anew) and stops a row over 48 hours past its send-after time (draft + task instead). Why: a queue that outlives its assumptions sends stale slots after a weekend or after autopilot was off, and sends to a company after a call is booked.

30. **The stop line also fires on status Call or Interview.** SPEC section 7 keyed it on a filled "Call date" alone; migration (settings.md) may leave Call/Interview rows with an empty date, and 0.2.0 stopped on the status. Both conditions now stop automatic sending.

31. **Every run writes "run finished", chat included, naming its skill.** SPEC section 5 made the checkpoint the last "run finished" row of the same run type but had only scheduled runs write it, so a chat run always fell back to the last 3 days; `job-search` section 2 and `email.md` depended on the same unrecorded time. Scenario 09 already expected a chat run to add the row.

32. **The daily limit lives in `workbook.md` and counts sends, submits and queued rows.** SPEC section 7 counted Log rows "send" only, while `job-search` logs "submit" and chat sends had no required Log row. It is checked when queuing, before each queued send and before each manual send or submit.

33. **Re-running setup moves open tasks from a 0.2.0 tasks spreadsheet.** SPEC section 7 removed `tasks_spreadsheet_id` without moving tasks (decision 23 dropped a *separate* tasks sheet as a feature, not the user's existing tasks). Open tasks are copied into the workbook's Tasks tab, keys kept, `waas:` → `yc:`, no duplicates; the old sheet is left untouched.

34. **Two scenarios added**, `24-autopilot-queue-rechecks` and `25-migration-tasks-sheet`, per the regression rule in CLAUDE.md; SPEC section 10 lists 23. Three smaller review findings (health-check condition in working days, self-contained `telegram-channels.md`, `[verify]` marks for LinkedIn and YC facts) are in `CHANGELOG.md` and `KNOWN_LIMITATIONS.md`.

35. **0.1.x workbooks are migrated in 0.4.0; interviews move to 0.5.0** (owner, 2026-12-18). Setup's refusal of `status_*` workbooks (0.3.0, decision 23) left the owner's own tracker unusable. The user's statuses are rewritten to the current lists after a table the user confirms, the old value kept in Notes; `status_*` support does not come back into the skills. Tabs not named in `tab_*` are left untouched. Spec: `docs/v0.4/SPEC.md`.

36. **Metrics and dashboards are 0.5.0; interviews move to 2.0.0** (owner, 2026-12-18). No telemetry stays true: the user's Dashboard tab is formulas over their own workbook, and the admin dashboard uses only the repository, evals, scenario notes and public GitHub numbers. The interviews' weekly review reads the Dashboard instead of recounting the funnel. Specs: `docs/v0.5/SPEC.md`, `docs/v2.0/SPEC.md` (moved from `docs/v0.5/`; interviews are a major version by the owner's choice); decision 35 and the 0.4.0 texts keep their original wording.

37. **Major versions are split by meaning** (owner, 2026-12-18). 1.x is getting the user to a first call: finding and reaching HR, C-level, developers and engineers who can lead to the person who decides; 1.0.0 is its stable release, when every channel is `tested`. 2.x is interview preparation. Why: to keep the focus on the first call. Interviews (`docs/v2.0/SPEC.md`) wait for 1.0.0; metrics (0.5.0) are judged by first calls booked.
