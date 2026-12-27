# Deadline Guardian

Paste any campus notice (Chinese, English, or mixed) and Deadline Guardian extracts every deadline, ranks urgency, builds an action checklist, and exports a calendar (.ics) file with a one-day-before reminder.

## ForgeHacks December 2026 addition: AI mode
Offline extraction works with no setup and nothing leaves the device. Optional AI mode sends the notice to an OpenAI-compatible LLM endpoint you choose, using your own API key (kept in the browser tab, never stored), to resolve relative dates ("next Friday"), title each event, assign priority, and write a concrete next action. Results return as strict JSON and merge into the ranked list. A clearly-labelled sample preview shows the output format without a key.

## Run
Open `index.html` in any browser. No dependencies, no build step.

## Built during the hackathon
Core extraction Dec 25, 2026; .ics export, Markdown checklist, deduplication and HTML escaping Dec 26; AI mode Dec 27. Earlier versions were entered in Slay Hacks and GenHacks; the AI layer is new for ForgeHacks.
