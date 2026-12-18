# Migration: re-running setup on an existing workbook

Keys, defaults and Russian headers: `settings.md`. Tabs and current statuses: `workbook.md`.

## What older workbooks have
- 0.2.0: removed keys `mail_scope`, `label_prefix`, `rule_N`, `tasks_spreadsheet_id` (tasks in another spreadsheet), `status_*`, `contacts_status_*`; `waas` keys and task keys renamed to `yc`; no "Call date".
- 0.1.x, besides: the user's own statuses, grouped by `status_found`, `_open`, `_call`, `_final` and `contacts_status_new`, `_open`, `_final` (`*` = any tail); a Telegram handle inside a status; tabs of their own; no Tasks tab.

## Steps
1. **Read, write nothing:** Settings, every `tab_*` tab, the `tasks_spreadsheet_id` spreadsheet. Nothing differs from the current version → say so, no backup, stop.
2. **Status table**, when a status is outside the current lists. Per status column: each distinct value, its group, row count, proposed status.
   - Applications: found → Found; open → Applied, or In conversation when a dialogue goes on; call → Call, or Interview when it says interview; final → Rejected, Closed, No reply or Offer by meaning. Contacts likewise.
   - Unsure between an open status and Call or Interview → Call.
   - A value in no group: no proposal; ask. Never guess.
   - "<status> (Telegram @name)": the status without the brackets; the handle moves to Profile as `https://t.me/name` if Profile is empty, else to Notes as `Telegram: @name`.
3. **One plan message:** the tables, handle moves, keys added, renamed and marked obsolete, tabs to create, open tasks to copy, what stays untouched (tabs not in `tab_*`, cells right of each tab's last column), and that a backup comes first. `mode` and `autopilot_*` stay as they are. Wait for the ok. Every value needs a confirmed status: ask again about any left open.
4. **Backup:** copy the workbook into `backup_folder` (missing → create `Backups` in `root_folder`). A folder key outside `root_folder` → ask first.
5. **Settings:** add missing keys with defaults; copy renamed keys' values to the new names; describe removed and renamed rows "obsolete since <version>"; never delete a row; leave unknown keys alone.
6. **Tasks:** no Tasks tab → create it (headers by `language`). Copy the open tasks of the `tasks_spreadsheet_id` spreadsheet, keys kept, look before adding; leave that spreadsheet untouched. Rewrite `waas:` keys to `yc:`.
7. **Statuses:** one batch per status column from the confirmed table. Where a value changed, append to Notes, once, `Status before migration: <old>` in the workbook's language (Russian: «Статус до миграции: <old>»). Move the handles. Replace the status dropdowns with the current lists.
8. **Call date:** append the column to Applications; in Call or Interview rows fill it only from a date the row states, else leave it empty.
9. Rewrite `plugin_version`. Read back everything written. One Log row, action "run finished", naming the steps done.
10. **Report:** counts per new status, the backup link, rows left without a call date, what stayed untouched, tasks moved. Older than 0.3.0: recreate scheduled tasks (their prompts name removed skills).

Safe to repeat: tasks are found by key; a Notes line or handle is never added twice.
