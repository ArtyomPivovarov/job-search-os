# Tailoring the CV

- Start from the user's latest CV for that role type (`doc_positioning`, "CV versions"), or the file they attach. Extract its text with `code.exec` (the adapter gives the commands).
- Tailor by reordering and reframing only: title line, summary, skill groups, order of bullets per job. Never add a skill, a result or a date that isn't in the source or `doc_profile`. Keep dates current; ask if a job has ended.
- Rebuild as HTML in the same visual style as the source (fonts, section headers, A4 or Letter), print to PDF in a headless browser and compress it (`code.exec`; commands in the adapter). Without `code.exec`, keep the source CV and list the suggested edits for the user.
- Render the pages to PNG and look at them before sending: no cut-off lines, no orphaned headings, one or two pages.
- One version per role type, named `<Name>-CV-<Role>.pdf`. Give the file to the user (`files.deliver`); after a yes, upload it to `cv_folder` (`drive.create`, PDF, no conversion) and record the version with its link in `doc_positioning`. Never upload CVs outside `cv_folder`.
- Language of the CV = language of the posting.
