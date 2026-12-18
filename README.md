# Job Search OS

[Русская версия](README.ru.md)

Tools that give a person an edge in their job search. Your data lives in your own Google Drive, in one "Job Search OS" folder (a tracker spreadsheet, four knowledge docs, CV versions, backups); the products work with that data and keep nothing personal themselves.

## Products

| Product | What it is | Status |
|---|---|---|
| [Skills](products/skills/README.md) | A Claude plugin: checks replies on Gmail, hh.ru, YC, LinkedIn and Telegram Web, drafts answers and follow-ups, books calls, finds and applies to jobs with your ok, keeps one task list. Modes DRY → DRAFTS → AUTOPILOT, DRY by default | 0.3.0, Claude only. Every channel is draft until its scenarios pass |

Install in Claude Code:
```bash
claude plugin marketplace add ArtyomPivovarov/job-search-os
```
```bash
claude plugin install job-search-os@job-search-os
```
Details, update and the claude.ai path: [products/skills/README.md](products/skills/README.md).

## Repository

```
.claude-plugin/marketplace.json   Claude marketplace → products/skills
products/skills/                  the plugin: skills/, evals/, README, TESTING, CHANGELOG, KNOWN_LIMITATIONS
docs/                             ROADMAP, DECISIONS, PRIVACY_AND_SAFETY
scripts/                          validate, pii-scan, package
tests/scenarios/                  behavioural scenarios on live test accounts
```

## Development

```bash
git config core.hooksPath .githooks
```
```bash
scripts/validate && scripts/pii-scan
```
```bash
scripts/package
```
Rules for contributors and agents: [CLAUDE.md](CLAUDE.md). How to check: [products/skills/TESTING.md](products/skills/TESTING.md). Privacy: [docs/PRIVACY_AND_SAFETY.md](docs/PRIVACY_AND_SAFETY.md).

## License

[MIT](LICENSE)
