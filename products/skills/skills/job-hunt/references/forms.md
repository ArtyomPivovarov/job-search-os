# Application forms (Ashby, Greenhouse, Lever, company sites) and email applications

## Forms
- Read the form's text and list its inputs with their labels before filling anything.
- Text fields: fill by reference. Radios and checkboxes: find the label by its text and click the control it points to. Location boxes: click, type the city, pick the suggestion.
- Answers come from `doc_answers` and `doc_profile`. Unknown personal fields → ask the user; never guess demographic or legal answers.
- File inputs need `browser.upload`. Where the adapter says it isn't available, give the CV to the user (`files.deliver`) and ask them to attach it; don't inject file content through scripts.
- If the browser loses the page, the form is lost: reopen and refill (the adapter names known causes).
- Flag surprises before the ok: unpaid trials, work-authorization requirements, duties that don't match the title.
- Don't click Submit without the ok. Verify success from the page text.

## Email applications
- Create a draft (`mail.draft`) from `job_mailbox` with the CV attached; include what the posting asks for (start date, pay expectation) from the docs.
- The user sends it, or says to send.
- Point out trade-offs the posting implies (low cash and equity at an early-stage company) instead of deciding for the user.
