# Changelog — Job Search OS skills

Semantic versioning, per product. A behaviour change bumps the version.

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
