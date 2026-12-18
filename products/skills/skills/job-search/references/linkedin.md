# LinkedIn

The user's own LinkedIn session in the browser; there is no other way in.

## Search
- URL: `https://www.linkedin.com/jobs/search/?keywords=<q>&f_WT=2&f_TPR=r1209600&geoId=<id>` (`f_WT=2` remote; `r1209600` last 14 days; `geoId` is the country: pick the user's country once in the location filter and reuse the ID from the URL). [verify URL parameters]
- LinkedIn pins results to the user's country. "<Country> (Remote)" means the job is open to that location; a "Worldwide" location does not stick.
- Extract cards in bulk from the page's main text: for each line ending in `(Remote)` take the two lines above (title, company) and the "Posted" line.
- Details: click the card (find the element whose text starts with the title), wait about 3.5 s, read the main text from "About the job". `/jobs/view/<id>` pages often render without the description; use the search pane. [verify]
- Signals worth noting: "Your profile matches the required qualifications", applicant count, posting age, Easy Apply vs company site.

## Decision-maker
1. Job page: "People you can reach out to" / hiring team; the "Apply on company website" link often reveals the ATS.
2. Company page → People, About, website. If people are hidden, the website's legal page names the directors; match them on LinkedIn.
3. Agencies: `company/<slug>/people/?keywords=recruit`.
4. Warm paths: 1st-degree connections who work there or follow the page.

## Outreach
- 1st-degree: a free message, 3-4 sentences.
- Others: an invite; the personalised note is limited (about 200 characters and a few per month on free accounts; the dialog shows how many are left) [verify]. Say how many remain. If the note opens a paid upsell, send without a note. Never buy anything.
- Sending: fill the message box (if Send stays disabled, focus the box, press End, type a character and delete it); compare the box text with the approved text, a mismatch → don't send; then Send.
- After sending: the message is in the thread, or the invite shows Pending.

## Applying
- Easy Apply: fill step by step; personal fields from the docs; stop before Submit for the ok.
- Company site or ATS: `forms.md`.
