# Application forms (Ashby, Greenhouse, Lever, company sites) and email applications

## Forms
- Read the form's text and list its inputs with their labels before filling anything.
- Text fields: fill by reference. Radios and checkboxes: find the label by its text and click the control it points to. Location boxes: click, type the city, pick the suggestion.
- Answers come from `doc_answers` and `doc_profile`. Unknown personal fields → ask the user; never guess demographic or legal answers.
- File inputs: the browser's file-upload tool if this session has one; otherwise give the user the CV file and ask them to attach it. Never inject file content through scripts.
- If the browser loses the page, the form is lost: reopen and refill.
- Flag surprises before the ok: unpaid trials, work-authorization requirements, duties that don't match the title.
- Don't click Submit without the ok. Verify success from the page text.

## Email applications
- Create a Gmail draft from `job_mailbox` with the CV attached; include what the posting asks for (start date, pay expectation) from the docs.
- The user sends it, or says to send.
- Point out trade-offs the posting implies (low cash and equity at an early-stage company) instead of deciding for the user.
