# YC Work at a Startup (workatastartup.com)

The user's own signed-in session in the browser. No public API.

How it works: one candidate profile is shared with all YC companies, and founders read it themselves. Applying sends the profile plus a short note straight to a person at the company: that note is the outreach message.

## Profile (first run, then when targets change)
`workatastartup.com/application`. Check against `doc_positioning`: headline, "what I'm looking for", experience with results, skills, links, location and remote preference, work authorization, job type. State remote location and contract openness plainly. Show edits as before → after; apply after an ok; read back.

## Search
- `workatastartup.com/companies` with filters in the URL, for example:
  `?jobType=fulltime&jobType=contract&remote=only&role=eng&sortBy=created_desc&usVisaNotRequired=true&layout=list-compact`
  Adjust `role`, `jobType` and `remote` to the user's targets. [verify URL filters]
- "US visa not required" still leaves country-restricted remote jobs. Read each card's location: `Remote (US)`, `Remote (US; CA)` and similar exclude everyone outside those countries; plain `Remote` or a list that includes the user's country fits; unclear → open the job page.
- The list loads as you scroll; scroll to the end, then extract the job links (`a[href^="/jobs/"]`, skipping "View job" duplicates and footer links). Company names aren't reliable on the card: read them on the job page. [verify selector]
- Job page `workatastartup.com/jobs/<id>`: description, pay, equity, experience, visa, location, stack, batch, team size.
- The same role is often on LinkedIn too: merge by company + role and prefer applying here, because the note reaches a person directly.

## Decision-maker
`ycombinator.com/companies/<slug>` lists the founders with links. Launch posts are good material for a specific first line.

## Applying
- Click "Apply" on the job page (plain text, not a button role). A dialog opens: heading "Reach out to <Name> at <Company>", one text box (minimum 50 characters), Send. [verify dialog]
- Read the heading first: the recipient is chosen by the site and is often not the founder you expected. Draft the note without a name, then greet the name from the heading, or use "Hi <Company> team".
- Note: 3-5 sentences: something specific about their product → 2-3 matching facts → working setup (location, overlap hours, contract or full-time) → a short call.
- After the ok: paste, re-read, Send. Success: the dialog closes and the button turns into a grey "Applied". No thread appears until they reply.
- "Apply on our site" postings: apply here too if the user agrees, then `forms.md`.
