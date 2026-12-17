# Tailoring the CV

- Start from the user's latest CV for that role type (`doc_positioning`, "CV versions"), or the file they attach. Extract text with `pdftotext -layout`.
- Tailor by reordering and reframing only: title line, summary, skill groups, order of bullets per job. Never add a skill, a result or a date that isn't in the source or `doc_profile`. Keep dates current; ask if a job has ended.
- Rebuild as HTML in the same visual style as the source (fonts, section headers, A4 or Letter), print to PDF with headless Chrome (`--headless=new --no-pdf-header-footer --print-to-pdf=…`), and shrink with `qpdf --object-streams=generate --recompress-flate`.
- Render the pages to PNG and look at them before sending: no cut-off lines, no orphaned headings, one or two pages.
- One version per role type, named `<Name>-CV-<Role>.pdf`. Send the file to the user; after a yes, upload it to `cv_folder` (Drive `create_file`, PDF, no conversion) and record the version with its link in `doc_positioning`. Never upload CVs outside `cv_folder`.
- Language of the CV = language of the posting.
