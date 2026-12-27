# Deadline Guardian

Paste any campus notice (Chinese, English, or mixed) and Deadline Guardian extracts every deadline, ranks urgency, builds an action checklist and a backwards **study sprint** for each date (diagnose weak topics → targeted practice → timed mock → review mistakes), and exports it all to a calendar (.ics) file.

## Why a study sprint
Knowing a date is not the same as being ready for it. Students cram the night before because the notice only ever told them *when*, never *how to prepare*. Deadline Guardian works backwards from each deadline and schedules spaced checkpoints — diagnosis 14 days out, targeted practice at 7, a timed mock at 3, mistake review at 1 — skipping any checkpoint already past, and compressing to a same-day diagnose-and-review when time is short. Checkpoints appear on each card, in the copied checklist, and as their own calendar events.

## Optional AI mode
Offline extraction works with no setup and nothing leaves the device. Optional AI mode sends the notice to an OpenAI-compatible LLM endpoint you choose, using your own API key (kept in the browser tab, never stored), to resolve relative dates ("next Friday"), title each event, assign priority, and write a concrete next action. Results return as strict JSON and merge into the ranked list. A clearly-labelled sample preview shows the output format without a key.

## Run
Open `index.html` in any browser. No dependencies, no build step. A sample notice (a calculus final, two competition deadlines) is pre-loaded.

## History
Core extraction Dec 25, 2026; .ics export, Markdown checklist, deduplication and HTML escaping Dec 26; AI mode Dec 27 (entered in ForgeHacks); study sprint Dec 27 for ConstructEd 2026. Earlier versions were entered in Slay Hacks, GenHacks and ForgeHacks; the study sprint is new work for ConstructEd. Built with AI coding assistants, as ConstructEd permits and encourages disclosing.
