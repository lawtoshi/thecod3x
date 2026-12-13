# Candidate ledger — 2026-12-12 (Phase 2 Cycle 9)

Lookback: 14-day primary scoop (`2026-11-28`–`2026-12-12`) plus Phase 2 Federal Register & newsroom probes and held/queued items from `decision-2026-12-11.md`. Phase 2 scope active (PR #30 merged): SEC, CFTC, OFAC, Treasury family (incl. FinCEN), banking/consumer agencies (OCC, Fed, FDIC, NCUA, CFPB, FTC), DOJ/FBI, state backlog (#12–#19), and prune.

**Preconditions:**
- Synced `main` @ `320c21f` — **PR #31 (FinCEN MEXC)** and **PR #32 (CFTC Prediction Markets FR 2026-25000)** merged. Path clear for a new substantive treatise PR today.
- Confirmed **no** open `update/*-2026-12-12` PR (and no remote `update/*-2026-12-12` head) at scoop start.
- Open non-treatise state backlog PRs #12–#19 remain (Feb. 2026 drafts); none occupy the federal treatise review slot.
- Preferences (`preferences.md`): at most one substantive treatise PR per day for Gregory’s ~15 min review; human-all merges; **do not merge**.
- Federal Register publication count for calendar date `2026-12-12`: **0** at scoop time (America/New_York morning).

**Scoop sources:**
- `agents/treatise-daily` `scoopPhase1()`: returned **1** item — `SEC PR 2026-126` (Dec. 8) broker-dealer financial responsibility / crypto assets.
- Supplemental FR API probes: document lookups for `2026-21706`, `2026-20466`, `2026-19966`, `2026-19860`/`19899`, `2026-20371`, `2026-24887`; SEC FR window Dec 1–12 for `2026-126` proposing text (**count 0**).
- Agency pages: OCC Bulletin 2026-50 (HTTP 200); SEC press `2026-126` (WebFetch OK; curl 403); FR HTML/PDF for OCC GENIUS final (HTTP 200).
- Confirmed treatise gaps on `main`: `2026-21706` **ABSENT** from `fedreg/occ.md` (GENIUS section still ends at ANPRM / statutory outline); `2026-20466`/`IA-7023`, `2026-19966`, `2026-19860`/`19899`, `2026-20371`, SEC `2026-126` all **ABSENT** from `fedreg/`. CFTC `2026-25000` **PRESENT** post-#32; FinCEN MEXC `2026-22962` **PRESENT** post-#31; Index still lacks optional `2026-24887` / `91 FR 80109` FR cite.
- Cite-verify (winner + key competitors): OCC `2026-21706` FR API JSON 200 (`91 FR 67000`, eff. `2027-01-18`) + govinfo PDF HEAD 200 + OCC Bulletin 2026-50 GET 200 + NPRM `2026-04089` FR API 200 (`91 FR 10202`); SEC `2026-126` WebFetch OK — **FR proposing release still unpublished** (Dec 1–12 SEC crypto/broker-dealer FR count **0**); IA-7023 / SCRC / Fed GENIUS FR URLs 200.

## Candidates Ranked

### 1. [OCC / Treasury] Final Rule: Implementing the GENIUS Act for Payment Stablecoin Issuance (`FR 2026-21706`, `12 CFR Part 15`) — **DAY’S WINNER**

- Date: FR `2026-10-23` / effective `2027-01-18` (OCC Bulletin dated `2026-10-21`)
- Target page: `fedreg/occ.md` — existing **GENIUS Act Implementation** section covers statute + ANPRM only; final Part 15 rule **absent** from `main`.
- Primary URLs:
  - https://www.federalregister.gov/documents/2026/10/23/2026-21706/implementing-the-guiding-and-establishing-national-innovation-for-us-stablecoins-act-for-the
  - https://www.govinfo.gov/content/pkg/FR-2026-10-23/pdf/2026-21706.pdf
  - https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html
  - NPRM: https://www.federalregister.gov/documents/2026/03/02/2026-04089/implementing-the-guiding-and-establishing-national-innovation-for-us-stablecoins-act-for-the (`91 FR 10202`)
- Substance: Binding OCC final creating new 12 CFR Part 15 (activities, reserves, redemption, risk management, custody, licensing, capital/operational backstop) and conforming amendments to Parts 3, 6, 8, 19. BSA/AML/OFAC left to separate coordinated rulemaking. Fills the OCC banking/GENIUS gap held from Cycles 7–8.
- Tag: **AUTO-INCLUDE** (Final rule in Federal Register; fills an explicit treatise gap)
- Disposition: **SHIP** as `update/occ-genius-final-2026-12-12` (sole substantive treatise PR today).

### 2. [SEC] Proposed Broker-Dealer Financial Responsibility Framework for Crypto Assets (`SEC PR 2026-126`)

- Date: `2026-12-08` (SEC press / Release 34-107081 / File S7-2026-41); **FR still unpublished** as of 2026-12-12 scoop.
- Target page: `fedreg/sec.md`
- Primary URL: https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- Tag: **EVALUATE (High)** — major BD net-capital / customer-protection crypto proposal; comments run 60 days after FR publication.
- Disposition: **HOLD** — re-check next cycle for FR document number. Does not outrank a published OCC final with an open treatise gap.

### 3. [SEC] Proposed Rule: Adviser and Regulated Fund Custody Rules; Crypto Custody Rules (`IA-7023` / `FR 2026-20466`)

- Date: FR `2026-10-06`; comments closed `2026-12-07` (PASSED)
- Primary URL: https://www.federalregister.gov/documents/2026/10/06/2026-20466/adviser-and-regulated-fund-custody-rules-crypto-custody-rules
- Tag: **EVALUATE (High)** → **BACKLOG** behind OCC GENIUS final and fresher SEC `2026-126` (once FR lands).

### 4. [Treasury] Interim Final Rule: SCRC State Certification Forms/Procedures (`FR 2026-19966`)

- Date: `2026-09-30` (FR / effective); comments were due `2026-11-30`
- Primary URL: https://www.federalregister.gov/documents/2026/09/30/2026-19966/forms-and-procedures-for-review-of-state-certifications-by-the-stablecoin-certification-review
- Tag: **AUTO-INCLUDE** → **BACKLOG** after OCC GENIUS (procedural SCRC forms; secondary to OCC’s substantive PPSI Part 15 final).

### 5. [Fed] GENIUS Act Proposed Rules (`FR 2026-19860`, `FR 2026-19899`)

- Date: `2026-09-29`; comments closed `2026-11-30`
- Tag: **EVALUATE** → **BACKLOG** (proposals; OCC already has the first major GENIUS **final**).

### 6. [FinCEN] Proposed Rule: Special Measure Regarding A7 Network Sub-Agents (`FR 2026-20371`)

- Date: `2026-10-05`; comments closed `2026-11-04`
- Target page: `fedreg/fincen.md` (free post-#31)
- Tag: **EVALUATE / BACKLOG** — does not outrank OCC GENIUS final today.

### 7. [FinCEN] Optional Index polish — MEXC extension `FR 2026-24887` / `91 FR 80109`

- Status: Operative Jan 9, 2027 date already on `main` via #31; Index still lacks the FR document cite.
- Disposition: **BACKLOG / small additive** — not today’s winner; do not expand OCC PR into FinCEN Index chore.

### 8. [FinCEN] Prune queue (`.automation/prune/queue.md`)

- CVC Mixing Rule / Unhosted Wallet Rule / Leadership tense stale items.
- Disposition: **DEFER** — prune does not outrank net-new OCC GENIUS final law.

### 9. State backlog PRs #12–#19

- Wyoming, New York, Texas, Colorado, California, Montana, Arizona, Florida — open since Feb. 2026.
- Disposition: **HOLD** for coordinator yes/no; no state wins today’s federal treatise slot.

## Ranking rationale (Phase 2 honesty)

1. **Final FR rule + open treatise gap** beats proposals and Index polish.
2. Among undrafted finals, OCC `2026-21706` is the durable next GENIUS/banking AUTO-INCLUDE held since Cycle 7; CFTC `2026-25000` already shipped Dec 11.
3. SEC `2026-126` remains high EVALUATE but **FR text still missing** — cannot cite Fed. Reg. pages yet.
4. Tie-break order (SEC → CFTC → OFAC → Treasury family → banking) does **not** displace an OCC final when SEC’s freshest hit is still pre-FR.
5. Quiet FR day (0 pubs on Dec 12) → ship from durable backlog, not invent thin newsroom prose.

## Recommended action

**Create PR:** `update/occ-genius-final-2026-12-12` → `fedreg/occ.md` (GENIUS Final Rule subsection + Index + attribution). Leave open for Gregory yes/no. Do not merge.
