# Deadline Guardian

Paste any student notice — in English, Chinese, or both — and Deadline Guardian
extracts every deadline, ranks urgency, builds an action checklist, and exports
a calendar (.ics) file with a reminder one day before each deadline.

Everything runs locally in your browser. No notice text is uploaded anywhere.

## Run it

Open `index.html` in any browser. Sample notices are pre-loaded.
Click **Extract deadlines**, then **Export .ics calendar** or **Copy checklist**.

## How it works

- Pattern-based date extraction for `2026-12-27`, `Dec 26, 2026`,
  `2027年1月7日`, and short forms like `12月31日`
- Duplicate suppression: a full Chinese date is not double-counted as its short form
- HTML escaping, so pasted text can never inject markup into the page
- Urgency bands: ≤2 days / ≤14 days / later, each with a
  confirm-source → prepare-materials → submit-early checklist
- Client-side .ics generation with a one-day-before alarm per deadline

## Built with

HTML, CSS, JavaScript — no dependencies, one file.
