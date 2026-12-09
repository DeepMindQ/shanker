# UAE Market Entry — Expansion Prospects

Shared prospect database and outreach workbench for a UAE market-entry consulting practice
(RAKEZ freelance permit). Maintained by **Shanker** (on-ground, UAE) and the research partner (data & research).

## What is in this repo

| File | Purpose |
|---|---|
| `index.html` | Single-page application: filters, signals, pipeline status, outreach-email generator, add-company helper |
| `data/companies.json` | The live dataset (same data as the Excel workbook, in app-ready form) |
| `Mission Dubai — Executive Employment Master Database.xlsx` | Master Excel workbook — sheet `Expansion Prospects` is the working sheet |

## Quick start

1. Open the site: https://deepmindq.github.io/shanker/
2. **Filters**: country, size band, GCC footprint (verified-none / not-checked / disqualified), vertical, signals.
3. **Email**: open any company → *Generate outreach email* → edit → **Copy** → paste into Gmail. Set your sender details once in *Email settings* (stored locally in your browser).
4. **Pipeline**: set Status per company (New → Contacted → Replied → Pilot → Client). Saved locally; use *Export status changes* to merge into the data file.
5. **Add companies daily**: *+ Add company* → generate the JSON record → paste it into `data/companies.json` via GitHub's web editor (pencil icon) → commit. The research partner picks up new records, deep-fills research, and keeps the Excel workbook in sync.

## Working rules

- **One client per suggested vertical** — the `Suggested Verticals` column exists so two retained clients never compete in the same vertical.
- **GCC office found ⇒ disqualified** — clients must have **no** office in UAE, Saudi Arabia, Qatar, Bahrain, Oman or Kuwait. Such rows stay in the data flagged `Disqualified` for reference.
- **No fabrication** — contact names come from public sources (company sites, LinkedIn snippets, press). Where a leader is not verifiable, the row says so; verify on LinkedIn before outreach.
- `Middle East presence` column states exactly how the GCC check was done: *checked site pages*, *web search only*, or *Not checked*.

## Data sync

The Excel workbook and `data/companies.json` are generated from the same curated dataset. After any change, the research partner regenerates both and pushes in one commit, so the two never drift apart.
