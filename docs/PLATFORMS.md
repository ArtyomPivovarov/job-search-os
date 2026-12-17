# Platforms

What each agent platform offers for the Job Search OS skills, checked against the platforms' own documentation on **2026-12-17**. "Not confirmed" means the pages read don't say it; it is not a claim that the feature is missing.

Only Claude is supported. Every other platform is a **draft**: the adapter exists, the skills cap the mode at DRAFTS there, and nobody has run the test scenarios on it.

| Platform | Adapter | Status | Package / install |
|---|---|---|---|
| Claude (Claude Code, Claude apps, Cowork) | `anthropic-claude.md` | **tested** (by the author, on 0.1.2 behaviour) | `.claude-plugin/marketplace.json` → `products/skills` |
| ChatGPT and Codex | `chatgpt.md` | draft | `.agents/plugins/marketplace.json` → `products/skills/.codex-plugin/plugin.json` |
| Gemini CLI | `gemini-cli.md` | draft | `products/skills/gemini-extension.json`, install from a local path |
| Gemini app | none (uses `generic.md`) | draft | SKILL.md upload, per skill |
| Any Agent Skills client | `generic.md` | draft | copy `skills/*` or `dist/agent-skills/*.zip` |

## Capability × platform

| Capability | Claude | ChatGPT / Codex | Gemini CLI |
|---|---|---|---|
| `mail.search`, `mail.read` | Gmail connector (`search_threads`, `get_thread`) [C0] | Gmail plugin [O1]; actions not confirmed | Only via an MCP server the user configures [G1]; not confirmed |
| `mail.label`, `mail.spam` | Gmail connector [C0] | not confirmed | not confirmed |
| `mail.draft`, `mail.send` | Gmail connector [C0] | not confirmed | not confirmed |
| `calendar.read`, `calendar.create` | Google Calendar connector (`suggest_time`, `create_event`) [C0] | not confirmed (no Calendar plugin found) | not confirmed |
| `sheets.*`, `docs.*`, `drive.*` | Google Drive, Sheets, Docs connectors [C0] | Google Drive plugin: "Drive, Docs, Sheets, and Slides" [O1]; operations not confirmed | not confirmed |
| `browser.session` | Claude desktop app's browser, user signs in [C0] | ChatGPT desktop: built-in browser, own profile, doesn't share the user's session; Codex CLI/IDE: none [O7] | none in the tools reference [G4] |
| `browser.upload` | not available [C0] | not confirmed | not available |
| `web.fetch` | yes [C0] | not confirmed in pages read | `web_fetch` [G4] |
| `web.search` | yes [C0] | not confirmed in pages read | `google_web_search` [G4] |
| `schedule` | scheduled tasks: cloud and on-computer [C0] | Codex desktop "Scheduled tasks", ChatGPT "Scheduled"; none in Codex CLI [O8] | none; headless `gemini -p` only [G5] |
| `ask.structured` | `AskUserQuestion`, ≤4 questions [C0] | not confirmed | `ask_user` [G4] |
| `code.exec` | shell [C0] | Codex shell; ChatGPT web not confirmed | `run_shell_command` [G4] |
| `files.deliver` | yes [C0] | Codex: file in the working folder; ChatGPT not confirmed | `write_file` [G4] |
| `memory` | if the session has it [C0] | Codex memories, off by default; ChatGPT memory [O9] | not confirmed (no memory tool in the tools reference) [G4] |
| `skill.invoke` | `job-search-os:<skill>` [C0] | by name, `@` mention [O6]; Codex CLI lists `job-search-os:<skill>` [L2] | `activate_skill` [G3] |

[C0] marks behaviour of the 0.1.2 plugin as used by the author on Claude, not a documentation page.

## Packaging facts

**Claude Code** [C1][C2][C3][C4]
- Catalog `.claude-plugin/marketplace.json` at the marketplace root; required `name`, `owner.name`, `plugins[]`; per entry `name`, `source`.
- A relative `source` starts with `./`, resolves from the marketplace root (the folder that contains `.claude-plugin/`), may not contain `..`.
- The entry name is the install id (`<entry>@<marketplace>`); keep it equal to `plugin.json` `name`. If both set `version`, `plugin.json` wins.
- Skills are read from `skills/<name>/SKILL.md` at the plugin root.
- Install: `/plugin marketplace add owner/repo`, `/plugin install name@marketplace`; shell `claude plugin marketplace add`, `claude plugin install`. Check: `claude plugin validate <path> [--strict]`.
- Extra files of other platforms in the plugin folder: not covered by the docs. Checked locally (see below): `validate --strict` passes with `.codex-plugin/` and `gemini-extension.json` present.

**Codex / ChatGPT** [O2][O3][O4][O5][O6]
- Manifest: portable `plugin.json` at the plugin root, or `.codex-plugin/plugin.json` (compatibility layout, the one the scaffold writes). Skills are found in `skills/` without a manifest field.
- MCP servers go in a separate `mcp.json`; OpenAI-specific fields (`apps`, `interface`, …) under `extensions.com.openai` in the portable format.
- Catalog: `<repo>/.agents/plugins/marketplace.json` (also reads the legacy `.claude-plugin/marketplace.json`). Each entry needs `source`, `policy.installation`, `policy.authentication`, `category`. `source: {"source": "local", "path": "./…"}` allows a plugin in a subfolder; `git-subdir` exists for remote subfolders.
- Install: `codex plugin marketplace add owner/repo`, then `/plugins` in Codex, or `codex plugin add <plugin>@<marketplace>`.
- Skills: `name` and `description` required; optional `agents/openai.yaml`.
- Install of a GitHub plugin in the ChatGPT app: not confirmed.

**Gemini CLI** [G1][G2][G3]
- Banner on every docs page: "Unpaid tier and Google One users: Gemini CLI was replaced by Antigravity CLI on June 18th, 2026." Antigravity CLI was not checked.
- `gemini-extension.json` must be in the extension's root; `name` lowercase with dashes, expected to match the extension folder name; `version`, `description`, `mcpServers`, `contextFileName`, `excludeTools`, `settings` and others optional.
- `gemini extensions install <GitHub URL | local path>`; no documented way to install from a subfolder of a GitHub repo. `gemini extensions link <path>` for development.
- Extension skills: `skills/<name>/SKILL.md`. Also `~/.gemini/skills`, `~/.agents/skills`, `.gemini/skills`, `.agents/skills`. `gemini skills install <git-url> --path <subdir>` installs a single skill from a subfolder.
- Skills activate through `activate_skill` with a user consent prompt.

**Gemini app** [A1][A2][A3]
- Skills replace Gems (rollout autumn 2026). SKILL.md files from other platforms can be uploaded on the web and Mac apps (Settings → Skills → Upload); files from Drive can be attached to a skill (≤100 MB per skill).
- Whether a skill's `references/` folder is supported: not confirmed. Connectors to Gmail, Sheets and Calendar inside skills: not confirmed. Source is Google's Workspace Updates blog and press, not a help-center reference page.

**Agent Skills spec** [S1]
- `name`: 1-64 chars, `a-z`, `0-9`, `-`, no leading/trailing or double hyphen, equals the folder name. `description`: 1-1024 chars. Optional `license`, `compatibility` (≤500), `metadata`, `allowed-tools` (experimental).
- Keep `SKILL.md` under 500 lines (~5000 tokens); references one level deep. Validator: `skills-ref validate ./my-skill`.

## Local checks (2026-12-17)

| Check | Result |
|---|---|
| [L1] Claude Code 2.1.223: `claude plugin validate . --strict` and `… ./products/skills --strict` | pass |
| [L1] Claude Code 2.1.223 with an isolated `CLAUDE_CONFIG_DIR`: `claude plugin marketplace add ./` → `claude plugin install job-search-os@job-search-os` → `claude plugin details` | pass: 0.2.0 installed and enabled, 6 skills, ~583 tokens always-on |
| [L2] Codex CLI 0.146.0 with an isolated `CODEX_HOME`: `codex plugin marketplace add <repo>` → catalog read from `.agents/plugins/marketplace.json`; `codex plugin add job-search-os@job-search-os` → installed 0.2.0; `codex debug prompt-input` lists six skills as `job-search-os:<skill>` | pass (skills listed only; nothing run) |
| Gemini CLI | not installed on the test machine: not checked |

## Sources

- [C1] https://code.claude.com/docs/en/plugins/marketplace-reference.md
- [C2] https://code.claude.com/docs/en/plugin-marketplaces.md
- [C3] https://code.claude.com/docs/en/plugins-reference.md
- [C4] https://code.claude.com/docs/en/plugins/install.md, https://code.claude.com/docs/en/plugins/cli-reference.md, https://code.claude.com/docs/en/skills.md
- [O1] https://learn.chatgpt.com/docs/plugins.md
- [O2] https://developers.openai.com/codex/plugins/build/
- [O3] https://developers.openai.com/plugins/build/plugins.md
- [O4] https://learn.chatgpt.com/docs/build-plugins.md
- [O5] https://learn.chatgpt.com/docs/build-skills
- [O6] https://learn.chatgpt.com/docs/skills-and-plugins.md
- [O7] https://learn.chatgpt.com/docs/browser.md
- [O8] https://learn.chatgpt.com/docs/automations.md
- [O9] https://learn.chatgpt.com/docs/customization/memories.md
- [G1] https://geminicli.com/docs/extensions/reference.md
- [G2] https://geminicli.com/docs/extensions/
- [G3] https://geminicli.com/docs/cli/skills.md
- [G4] https://geminicli.com/docs/reference/tools/
- [G5] https://geminicli.com/docs/cli/tutorials/automation/
- [A1] https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html
- [A2] https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html
- [A3] https://9to5google.com/2026/11/16/gemini-skills-files-sharing/
- [S1] https://agentskills.io/specification.md
