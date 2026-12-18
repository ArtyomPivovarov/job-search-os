# Changelog — Job Search OS skills

Semantic versioning, per product. A behaviour change bumps the version.

## 0.4.0 — 2026-12-18

Workbooks from 0.1.x are migrated instead of refused. Spec: `docs/v0.4/SPEC.md`. Interviews move to 0.5.0.

### Added
- `setup/references/migration.md` (limit 500 words): the migration for 0.1.x and 0.2.0 workbooks, read only when setup re-runs on an existing workbook. Scenarios 28-31, fixture `tests/fixtures/example-tracker-0.1.md`.
- A workbook with the user's own statuses (`status_*` keys): setup shows one plan (a status table per column with row counts, handle moves, keys, tasks, what stays untouched) and writes nothing before the user's ok. A value in no group is asked about, never guessed; unsure between an open status and Call or Interview → Call. The old status is kept in Notes; status dropdowns get the current lists.
- A Telegram handle inside a status moves to Profile (`https://t.me/<handle>`) or Notes; `job-inbox` Telegram matching looks there.
- A missing Tasks tab is created before open tasks are copied from the old tasks spreadsheet.

### Changed
- Re-running setup: plan, ok, then backup; nothing to migrate → no backup and no write. Scenario 25 now answers the plan with «ок».
- The migration moved from `settings.md` to `migration.md`; `settings.md` keeps keys and Russian headers.
- Tabs not named in `tab_*` and cells right of a tab's last column are left untouched and named in the report.
- Removed and renamed Settings rows are described "obsolete since 0.3.0", the version that removed them; the first run of scenario 29 wrote "0.2.0".

### Removed
- Setup's refusal of workbooks with `status_*` keys (0.3.0).

## 0.3.1 — 2026-12-18

### Changed
- `setup` works inside a Drive folder the user names («настрой Job Search OS в папке …»): it looks for an existing workbook and creates the `Job Search OS` folder only there; without a named folder, it searches all of Drive and creates in My Drive as before. Scenario 26.
- `knowledge` finding the workbook: a named folder limits the search and skips memory; a folder that is not found or matches several → ask, create nothing (scenario 27); several workbooks → name each and ask.
- The first dry run after setup uses the new workbook's ID; memory points at it only after the user's yes.
- Re-running `setup` writes `plugin_version` from its default in `settings.md` instead of a fixed number; the migration names the keys it added and renamed.
- `scripts/validate` checks that the `plugin_version` default in `settings.md` equals the `plugin.json` version.

### Fixed
- `knowledge` Drive search runs both queries and keeps every result, so a workbook whose title lacks "Job Search OS" is still found; several → ask, never pick one. Found by the live run of scenario 26.
- `setup` reads the Queue back after building it and clears the FALSE values Sheets puts in new Stop checkboxes, and the write rules count a row with only FALSE in Stop as empty, so the first Queue row lands in row 2; Settings values are plain text, so `plugin_version` is not read as a date. Scenario 01.

## 0.3.0 — 2026-12-18

A small Claude-only plugin: fewer instructions per run, every channel `draft` until its scenarios pass. Spec: `docs/v0.3/SPEC.md`.

### Removed
- Other platforms: the Codex and Gemini manifests, the Codex catalog, the capability vocabulary, the platform adapters, `scripts/check-neutral`.
- Skills `mail-triage` and `task-list` (folded into `job-inbox`); sorting the whole inbox, Gmail labels, sender rules.
- Adopting an existing tracker and the `status_*` keys; a separate tasks spreadsheet.
- The CV rebuild to PDF (`cv.md`), the "second touch", the scheduled daily search.
- Autopilot follow-ups and any automatic first message.
- Settings keys `mail_scope`, `label_prefix`, `rule_N`, `tasks_spreadsheet_id`, `status_*`, `contacts_status_*`.

### Renamed
- Skill `job-hunt` → `job-search`.
- `autopilot_waas` → `autopilot_yc`, `limit_waas_per_day` → `limit_yc_per_day`, task keys `waas:` → `yc:`.

### Added
- `knowledge/references/tools.md`: the Claude tool map, run types and the channel status table (gmail, hh, yc, linkedin, telegram, all `draft`).
- Gates: autopilot needs `mode` = AUTOPILOT, `autopilot_<channel>` = on and a `tested` channel; otherwise DRAFTS and a Log row "mode capped: channel draft".
- Autopilot sends three message types only: slots for a call, the confirmation of a picked slot, answers covered by approved facts.
- Applications column "Call date" («Дата звонка»): once filled, or once the status is Call or Interview, nothing more is sent automatically to that company; a queued message is re-checked against this stop line, the daily limit and its slots when it is due, and expires 48 hours after its send-after time.
- Gmail collection from a checkpoint (the last `job-inbox` "run finished" row of the same run type; every run, chat included, writes one); the Log holds actions only.
- Daily limits count submits and queued messages as well as sends (rule in `workbook.md`).
- The health-check line counts working days and appears only once a device run has finished at least once; Telegram job-channel replies follow their own rules in `telegram-channels.md`.
- Re-running setup moves open tasks from a 0.2.0 `tasks_spreadsheet_id` into the workbook's Tasks tab.
- Per-channel references for `job-inbox` (`gmail`, `hh`, `yc`, `linkedin`, `telegram`); search sources `email` and `apollo` for `job-search`.
- `setup/references/settings.md` (every key with its default, migration); task rules in `workbook.md`.
- Word limits and run budgets checked by `scripts/validate`; 25 scenarios; 10 eval cases; `KNOWN_LIMITATIONS.md`.

### Fixed
- `plugin_version` default is 0.3.0 and `setup` rewrites it on every re-run.
- Open statuses are defined (Applied, Viewed, In conversation, Test task).
- The docs-per-run table matches what each skill reads, and includes `setup`.
- No search for a personally named tracker in `knowledge`.

### Migration
Re-run `setup` ("set up Job Search OS"). After a backup copy it adds missing keys with defaults, copies renamed keys' values and marks the old rows obsolete, rewrites `waas:` task keys, appends "Call date" (filled only from dates the rows state) and rewrites `plugin_version`. Recreate scheduled tasks made under 0.2.0 from `setup/references/schedules.md`. A workbook with `status_*` keys (an adopted tracker) is not supported: setup says so and changes nothing.

## 0.2.0 — 2026-12-17

Portability release. On Claude the behaviour is meant to stay as in 0.1.2; the one new rule is the mode cap on draft platforms, which does not apply to Claude (`status: tested`).

### Changed
- Skills are platform-neutral: they name capabilities from `skills/knowledge/references/capabilities.md` instead of tools, connectors and app UI.
- Everything Claude-specific from 0.1.2 (Gmail, Drive, Sheets, Docs and Calendar tool names, `AskUserQuestion` and its 4-question limit, the desktop app's browser and its limits, scheduled task kinds and approval settings, the `job-search-os:<skill>` namespace, Drive move limits, markdown-to-Doc conversion) moved to `skills/knowledge/references/platforms/anthropic-claude.md`.
- Scheduled task prompts in `setup/references/schedules.md` use `<SKILL:name>` placeholders, filled per the adapter.
- Every skill now follows `knowledge` sections 0-3 (was 1-3).

### Added
- `knowledge` section 0: detect the platform (`platforms/detect.md`), read one adapter; fall back to `generic.md`.
- Missing capability rule: skip the step, one Log row, tell the user once, no workarounds.
- Mode cap: on an adapter with `status: draft` the highest mode is DRAFTS and `autopilot_*` keys are treated as `off`; the user is told why.
- Draft adapters for ChatGPT / Codex, Gemini CLI and any Agent Skills client (`generic.md`).
- Manifests for Codex (`.codex-plugin/plugin.json`) and Gemini CLI (`gemini-extension.json`) next to the Claude one.

## 0.1.2

First published version, Claude only.
