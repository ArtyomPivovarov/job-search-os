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
