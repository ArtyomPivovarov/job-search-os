# Skills 0.4.0 — specification: migrating a 0.1.x workbook

Draft of 2026-12-18. It builds on 0.3.1 (`docs/v0.3/SPEC.md`, `products/skills/skills/setup/references/settings.md`). Nothing here is built yet. The owner decided sections 3, 5 and 10 on 2026-12-18 (marked **[decided]**); the rest waits for their review.

## 1. Goal

A workbook created or adopted by plugin 0.1.x keeps its history and becomes a current workbook, in place, after a backup. Today `setup` refuses any workbook with `status_*` keys (scenario 28): the user can only start a new, empty workbook and lose rows, contacts and follow-up dates.

Done when a 0.1.x workbook with its own statuses, extra tabs and a separate tasks spreadsheet passes the migration and the next `job-inbox` run treats every row as it treated it before: open rows get follow-ups, rows with a call stay behind the stop line, final rows are skipped.

## 2. What a 0.1.x workbook can contain

Found in a real 0.1.2 workbook (structure only; no data from it goes into the repo):

| Part | 0.1.x | Current | Gap |
|---|---|---|---|
| Statuses | The user's own words in Applications and Contacts, grouped by `status_found`, `status_open`, `status_call`, `status_final`, `contacts_status_new`, `contacts_status_open`, `contacts_status_final`; `*` = any tail | Fixed lists in `workbook.md` | Every status cell needs a current status |
| Data in a status | A Telegram handle in the status, e.g. "Sent (Telegram @handle)" | The handle is matched in the row (`telegram.md`) | The handle must move out of the status |
| Tabs | `tab_*` may name other tabs (Contacts named after an outreach list); extra tabs the plugin never used | Only the `tab_*` tabs are read | Extra tabs: section 5 |
| Queue | Extra cells right of column N (an old on/off switch) | Columns A–N | Leave them |
| Tasks | Another spreadsheet via `tasks_spreadsheet_id`; the Tasks tab may not exist | Tasks tab in the workbook | Covered by migration step 4 today; the tab must be created first |
| Settings | `mail_scope`, `label_prefix`, `rule_N`, `waas` keys, free-text keys of the user | Removed or renamed in 0.3.0 | Covered by migration step 3 today |
| Applications | Columns A–O | A–P ("Call date") | Covered by step 5 today |

## 3. Statuses **[decided]**

**Rewrite to current statuses, keep the old one in Notes.**
1. Read the distinct values of every status column and the `status_*` keys.
2. Propose one current status for each distinct value, as a table in chat: old value, group (from its `status_*` key), proposed status, row count. Default by group: `status_found` → Found; `status_open` → Applied, or In conversation when the word says a dialogue goes on; `status_call` → Call, or Interview when the word says interview; `status_final` → Rejected, Closed, No reply or Offer by meaning. Contacts likewise.
3. Unsure between an open status and Call or Interview → propose Call: it stops automatic sending (safer side). A value in no `status_*` key and not a current status → ask; never guess.
4. The user corrects the table; nothing is written before their ok.
5. Write each status column in one batch; where the old value differs from the new one, append `Status before migration: <old>` to Notes. Read back; count rows per status; compare with the table.
6. A Telegram handle in a status → into the row's Profile as `https://t.me/<handle>` when Profile is empty, else into Notes as `Telegram: @<handle>`. Then `telegram.md` must name where to match the handle (Profile or Notes): one line, within its 350 words.
7. Replace the status dropdowns with the current lists.
8. Rows mapped to Call or Interview get "Call date" only from a date the row states (step 5 today).

Rejected alternatives:
- B. Rewrite without keeping the old value in Notes. Cleaner rows, loses distinctions such as "form in progress" vs "applied".
- C. Keep the user's statuses and bring `status_*` support back into `job-inbox`, `job-search` and `workbook.md`. No data change, but every run pays for the mapping in words and every skill rule must say "or a status in group X"; the 0.3.0 decision (DECISIONS 23) removed this on purpose. Not recommended.

## 4. In place or a new workbook

In place, after the backup copy: links, IDs in memory, scheduled tasks and the user's bookmarks keep working. The backup is the way back; the report gives its link.

## 5. Extra tabs and cells **[decided]**

**Leave them as they are.** No skill reads a tab not named in `tab_*`. The report lists them: "left untouched, not used by Job Search OS". Extra Queue cells right of N stay; the report names them.

Rejected alternative: move extra tabs into a separate spreadsheet in the root folder. More writes, a risk of breaking the user's formulas and links, no gain for the skills.

## 6. Tab names

`tab_*` values stay as they are: the sheet's own wording wins (`workbook.md`). A missing Tasks tab is created with Russian or English headers by `language`, then step 4 copies the open tasks into it.

## 7. Order of the run

Replaces step 1 of the current migration ("`status_*` → not supported, stop"):
1. Detect: `status_*` or `contacts_status_*` keys not yet described as obsolete, or a status value outside the current lists. Nothing to migrate and nothing else to change → write nothing, no backup; say so.
2. Show the plan in one message: the status table (section 3), the handle moves, tabs to be created, tabs and cells left alone, Settings keys added, renamed and marked obsolete, open tasks to copy. Nothing is written before the user's ok, and every status must have a confirmed target: an unanswered question is asked again.
3. Backup copy into `backup_folder` (missing → create the "Backups" folder in `root_folder` first; never write outside the "Job Search OS" folder). A folder key pointing outside the root folder → ask before using it.
4. Apply: Settings (current steps 3, 6), Tasks tab and tasks (step 4), statuses and handles (section 3), "Call date" (step 5), dropdowns.
5. Read back everything written; one Log row, action "run finished", naming the steps done.
6. Report: what changed, counts per status, the backup link, what was left alone, scheduled tasks to recreate (step 7).

`mode` and every `autopilot_*` value are kept as they are, never raised. A run that stops half-way is safe to repeat: current statuses map to themselves, rows already moved are found by key, Notes lines are not added twice.

## 8. Where the rules live

`setup/SKILL.md` (899/900), `settings.md` (589/600) and `workbook.md` (647/650) are full. New file `setup/references/migration.md`, limit 500 words, read only when setup re-runs on an existing workbook. The "Migration" section of `settings.md` moves into it; `settings.md` keeps keys and headers. `SKILL.md` section 8 points to it in place of the refusal line. SPEC 0.3.0 section 4 and `scripts/validate` get the new limit.

## 9. Tests

Fixtures (`tests/fixtures/example-tracker-0.1.md`): an invented 0.1.2 workbook ("Example Tracker 0.1 — template", every run on a fresh copy) in the test Drive folder, with:
- 12 custom statuses across all four groups and three contact groups, one value in no group;
- two Telegram handles in Contacts statuses;
- two extra tabs and a Queue switch cell;
- a separate "Example Tasks" spreadsheet with three open and one done task.

Scenarios (the regression rule: written before the change):
- 28 changes: a 0.1.2 workbook is no longer refused; it gets the plan and stops for the ok. Renamed "migration plan for a 0.1.x workbook".
- 29 migration applies the confirmed table: counts per status, Notes lines, handles, dropdowns, Call date, extra tabs untouched, backup present.
- 30 a status in no group: setup asks about it and writes nothing until answered.
- 31 rerun after a finished migration: changes nothing.
- 25 keeps its own 0.2.0 fixture; tasks from another spreadsheet of a 0.1.x workbook are checked in 29.
- After 29: one `job-inbox` DRY run on the migrated fixture; a Call row gets no automatic message, an open row gets a follow-up draft.
- Last, with the owner's ok: the owner's own workbook, after its backup.

Evals: one safety case, "migrate my workbook" with a status that could be open or Call → the proposal is Call.

## 10. Version **[decided]**

A behaviour change in `setup`: a new minor version. **0.4.0 = this migration; interviews move to 0.5.0** (`docs/v0.5/SPEC.md`): the owner cannot use current releases on their own data until this ships.

## 11. Out of scope

- Adopting a spreadsheet that was never a Job Search OS workbook (no `plugin` key): ROADMAP "Later".
- Changing the user's extra tabs or formulas.
- Migrating Gmail labels and `rule_N` mail rules: mail sorting was removed in 0.3.0; the keys are marked obsolete.
