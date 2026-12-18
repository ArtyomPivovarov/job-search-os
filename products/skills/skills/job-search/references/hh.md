# hh.ru

The user's own hh.ru session in `browser.session`. Read page text.

## Account check (first run, then when targets change)
List the resumes: title, visibility, desired pay and currency, remote flag, city. A resume hidden from employers blocks applications: the visibility must include the employer. Propose resume edits only when they change fit, and apply them only after an ok on the exact change.

## Search
- Keywords in Russian and English from `doc_positioning`.
- Filters: remote, last 14 days, pay floor and region only when wanted. Search URL parameters are not confirmed: set filters through the page on the first run and tell the user the working URL so it can be saved to `doc_positioning`. [verify]
- Open each `hh.ru/vacancy/<id>` and read: requirements, work format, employment type, contract form (ТК / ГПХ / ИП / самозанятость), pay and currency (gross / net), remote from anywhere vs one country only, time zone or office days, contact person, whether a cover letter is required, employer questions, and whether the button is «Откликнуться» or «Откликнуться на сайте работодателя».
- «Вакансия в архиве» = closed. «Вы откликнулись» = already applied.
- The numeric vacancy ID is the dedupe key.

## Typical stop-factors to check against the docs
Remote only from one country or a contract form that needs tax residency there; office in a city the user won't move to; time-zone overlap; pay below the floor or in a currency the user rejected.

## Applying
- «Откликнуться» → choose the hh resume (the resume, not a PDF, goes with the application) → cover letter → every employer question (required ones block sending).
- Employer questions are plain text areas: find them by their label text, type, then re-read every field from the page and take one small screenshot of the form before the ok.
- After the ok: send; verify «Вы откликнулись» on the page and the vacancy in «Отклики».
- External form: `forms.md`; source in the tracker "hh.ru → company site".
- 3-6 applications per run at a human pace. A captcha, sign-in or rate-limit message: stop and tell the user; don't retry in a loop.
- Agency posting with the client hidden: dedupe by agency + role and flag that the real employer may already be in the tracker.
