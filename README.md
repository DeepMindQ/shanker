# Dubai Expansion Desk — Expansion Prospects

Shared prospect database and outreach workbench for a UAE market-entry consulting practice
(RAKEZ freelance permit). Maintained by **Shanker** (on-ground, Dubai) and the research partner (data & research).

## What is in this repo

| File | Purpose |
|---|---|
| `index.html` | Workbench app: table / pipeline / dashboard / compare views, saved views, notes & activity log, 3-template outreach-email generator |
| `data/companies.json` | The live dataset (same data as the Excel workbook, app-ready form) |
| `Mission Dubai — Executive Employment Master Database.xlsx` | Master workbook — sheet `Expansion Prospects` (21 columns) |

## Quick start

1. Open the site: https://deepmindq.github.io/shanker/
2. **Views**: `Table` (dense CRM grid) · `Pipeline` (drag-and-drop kanban) · `Dashboard` (coverage, funnel, market mix, vertical-exclusivity map) · `Compare` (pin up to 5 companies side-by-side).
3. **Filters**: market, vertical, status, size band (verified / 100–200 / 201–500), GCC check, plus chips for News / Certified / DM-email / LinkedIn / Deep-300. Save any combination as a **saved view**.
4. **Email**: open any company → *✉ Draft email* → pick First touch / Follow-up #2 / Vertical-specific → **Copy** (auto-logged) or *Open in mail*. Set your signature once in *Email sender settings* (stored locally).
5. **Pipeline discipline**: statuses are saved locally per browser; use *Export* / *Import* to move them between machines.
6. **Add companies daily**: *+ Add company* → generate the JSON row → paste it into `data/companies.json` via GitHub's web editor → commit. The research partner picks it up, deep-fills research, and regenerates the workbook.

## Column map (workbook, `Expansion Prospects`)

| # | Column |
|---|---|
| A–H | Company ID, Company, Website, Headcount Band, Services, Source URL, Headcount Source, Middle East presence |
| I | How to approach the company |
| J–Q | CEO, CEO LinkedIn, CXO-2, CXO-2 LinkedIn, CXO-3, CXO-3 LinkedIn |
| R | Suggested Verticals |
| S | Certifications & Partnerships |
| T | Named Clients / Case Studies |
| U | Recent Signals |

## Working rules

- **One client per suggested vertical** — check the Dashboard's vertical-exclusivity map before pitching a vertical.
- **GCC office found ⇒ disqualified** — clients must have **no** office in UAE, Saudi Arabia, Qatar, Bahrain, Oman or Kuwait. Such rows stay flagged `Disqualified` for reference.
- **No fabrication** — contact names come from public sources (company sites, event directories, press). Where a leader is not verifiable the row says `CEO/Founder — confirm via LinkedIn`.
- **Size bands** — "100–500" is the target range. Bands marked *not verified* need a confirm call before serious outreach.
- `Middle East presence` states exactly how the GCC check was done: *checked site pages (date)* or *Not checked*.
- **Deep rows** (the 300 best-fit companies) carry certifications, named clients, recent signals and an analyst-written *What's happening now* brief. Light rows carry the core fields and are marked accordingly.

## Data sources & method

- Seed rows: GITEX Global 2025/2026 exhibitor directories, UK/Gulf and EU trade delegations (techUK, RisingSud, Polish government, Serbian IT delegation).
- Wave-2 rows: official GITEX Global 2026 + Expand North Star 2026 exhibitor directories (target sourcing markets only), then per-company website verification.
- Every row: website check, GCC-footprint scan (office/address/phone evidence), leadership extraction from team pages, vertical mapping. Deep rows add clients/certifications/news pages + Google News signals + GLM-written narrative.
- Excel workbook and `data/companies.json` are generated from the same curated dataset in one commit, so they never drift.
