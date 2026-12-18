# Known limitations (0.3.1)

What has not been verified yet, and what you will notice if it fails. The skills are written to hold either way: when a step cannot be done, it is skipped, logged and reported, and nothing is sent in its place.

## Not verified yet

| What | If it fails, you notice |
|---|---|
| Installing the plugin in the Claude apps from this GitHub marketplace. The docs describe it for claude.ai (Customize → Plugins → Add → Add marketplace); the step for the desktop app is not described; neither was tried. Claude Code commands are the checked path. | The marketplace or the plugin does not appear in the app; the skills do not load from a phrase like «что с откликами». |
| Updating: `claude plugin marketplace update job-search-os`, then reinstall. Not run. | After a release the skills keep the old behaviour, and `setup` reports an older `plugin_version`. |
| A skill reading a file in another skill's folder (`setup/references/workbook.md` from `job-inbox` and `job-search`) in every Claude app, not only Claude Code. | The run says it cannot open `workbook.md` and stops before touching the tracker. |
| Whether a scheduled cloud run sees the plugin's skills and the Gmail, Sheets and Calendar connectors. | The mail task posts one line that a tool cannot be reached and stops; no "run finished" row appears in the Log. |
| Whether a scheduled device run can use the desktop app's browser. | The channels task stops with one line; the mail run's health-check line says the channels run hasn't worked since a date. |
| Browser file upload. | Instead of attaching the CV, the run gives you the file and asks you to attach it, and adds a task if you are not there. |
| What the notification emails of LinkedIn, hh.ru and YC contain. | Tasks "reply on <channel>" come without a draft, and the reply is drafted only when the device or chat run reads the thread. |
| Attaching a CV to a Gmail draft (applying by email). | The draft is made without the CV; you are asked to attach it, and a task is added. |

## `[verify]` marks in the reference files

Facts about sites that can change. Each run that uses one checks it and tells you what it found.

| File | What is unverified | If it fails, you notice |
|---|---|---|
| `skills/job-inbox/references/gmail.md` | Which LinkedIn notification emails carry the message text | LinkedIn tasks without a draft reply |
| `skills/job-inbox/references/gmail.md` | Which hh.ru notification emails carry the message text | hh.ru tasks without a draft reply |
| `skills/job-inbox/references/gmail.md` | Whether YC notification emails include the founder's text | YC tasks without a draft reply |
| `skills/job-inbox/references/hh.md` | The employer chat list URL and how unread chats are marked | The device run reports it could not find new hh.ru chats; replies show up only through notification emails |
| `skills/job-inbox/references/yc.md` | The conversations page URL | The device run reports the YC inbox could not be opened |
| `skills/job-inbox/references/yc.md` | The "Applied" marker and closed-job look on a job page | Statuses of YC applications are not updated to Closed |
| `skills/job-inbox/references/linkedin.md` | The applied-jobs URL and its status lines | "Viewed" and "Closed" statuses from LinkedIn are not picked up |
| `skills/job-inbox/references/telegram.md` | Opening a chat by `#@<handle>` in the URL | The run falls back to the search box; slower, same result |
| `skills/job-search/references/linkedin.md` | Job search URL parameters (`f_WT`, `f_TPR`, `geoId`) | The search shows unfiltered jobs; the run asks you to set filters on the page and reuses that URL |
| `skills/job-search/references/linkedin.md` | Job descriptions missing on `/jobs/view/<id>` pages | Descriptions are read from the search pane instead; slower, same result |
| `skills/job-search/references/linkedin.md` | Length and monthly count of invite notes on free accounts | An invite goes without a note, and the run says so |
| `skills/job-search/references/yc.md` | Company list URL filters | The list ignores some filters; more off-target jobs are read and dropped |
| `skills/job-search/references/yc.md` | The job-link selector on the company list | The run finds no jobs on the list and says so |
| `skills/job-search/references/yc.md` | The Apply dialog (heading, 50-character box, Send) | Nothing is sent; the run stops before applying and adds a task to apply by hand |
| `skills/job-search/references/hh.md` | hh.ru search URL parameters | The first search asks you to set filters on the page and save the working URL |
| `skills/job-search/references/email.md` | Sender addresses of job-alert emails | Some alert emails are missed by the search; fewer jobs from email |
| `skills/job-search/references/email.md` | Attaching a file to a Gmail draft | As in the table above: you attach the CV yourself |
| `skills/job-search/references/apollo.md` | Which Apollo tools and filters a free plan allows | A refused tool is not retried; the run falls back to funding news from web search and says so |

## Other limits
- Every channel ships as `draft`: nothing is sent automatically until the owner runs its scenarios and marks it tested.
- A spreadsheet that was never a Job Search OS workbook cannot be adopted; `setup` creates a new one. Workbooks from 0.1.x and later are migrated in place after a backup (`setup/references/migration.md`).
- Telegram job channels are kept but not developed or tested in 0.3.0.
- Scheduled browser runs need the computer on and the Claude desktop app open.
