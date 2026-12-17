# Job Search OS

[Русская версия](README.ru.md)

Tools that give a person an edge in their job search. Your data lives in your own Google Drive, in one "Job Search OS" folder (a tracker spreadsheet, four knowledge docs, CV versions, backups); the products work with that data and keep nothing personal themselves.

## Products

| Product | What it is | Status |
|---|---|---|
| [Skills](products/skills/README.md) | Agent skills that sort job mail, track replies on every channel, draft answers and follow-ups, find and apply to jobs, keep one task list. Modes DRY → DRAFTS → AUTOPILOT, DRY by default | 0.2.0. Claude: supported. ChatGPT / Codex, Gemini CLI, other Agent Skills clients: draft |

Install for Claude Code:
```
/plugin marketplace add ArtyomPivovarov/job-search-os
/plugin install job-search-os@job-search-os
```
Other platforms: [products/skills/README.md](products/skills/README.md#platforms-and-install).

## Repository

```
.claude-plugin/marketplace.json   Claude catalog → products/skills
.agents/plugins/marketplace.json  Codex catalog → products/skills
products/skills/                  the skill set: skills/, manifests per platform, README, CHANGELOG
docs/                             PLATFORMS, ROADMAP, DECISIONS, PRIVACY_AND_SAFETY
scripts/                          validate, check-neutral, pii-scan, package
tests/scenarios/                  behavioural test scenarios (format in README)
```

## Development

```bash
git config core.hooksPath .githooks
```
```bash
scripts/validate && scripts/check-neutral && scripts/pii-scan
```
```bash
scripts/package
```
Rules for contributors and agents: [CLAUDE.md](CLAUDE.md). Platform support and sources: [docs/PLATFORMS.md](docs/PLATFORMS.md). Privacy: [docs/PRIVACY_AND_SAFETY.md](docs/PRIVACY_AND_SAFETY.md).

## License

[MIT](LICENSE)
