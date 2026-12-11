---
cursor:
  subagentId: "bc-a155a68a-156c-5947-a3f6-e2a011b2f3ff"
---
# Candidate ledger — 2026-12-11 (Phase 2 Cycle 8)

Lookback: 14-day primary scoop (`2026-11-27`–`2026-12-11`) plus Phase 2 Federal Register & newsroom probes and held/queued items from `decision-2026-12-10.md`. Phase 2 scope active (PR #30 merged): SEC, CFTC, OFAC, Treasury family (incl. FinCEN), banking/consumer agencies (OCC, Fed, FDIC, NCUA, CFPB, FTC), DOJ/FBI, state backlog (#12–#19), and prune.

**Preconditions:**
- Synced `main` @ `ec590b8` — **PR #31 merged** (FinCEN MEXC → `fedreg/fincen.md`; merge commit `ec590b8`). Path clear for a new substantive treatise PR today.
- Confirmed **no** open `update/*-2026-12-11` PR (and no remote `update/*-2026-12-11` head) at scoop start.
- Open non-treatise state backlog PRs #12–#19 remain (Feb. 2026 drafts); none occupy the federal treatise review slot.
- Preferences (`preferences.md`): at most one substantive treatise PR per day for Gregory’s ~15 min review; human-all merges; **do not merge**.
- Federal Register publication count for calendar date `2026-12-11`: **115** at scoop time (~07:00 America/Phoenix).

**Scoop sources:**
- `agents/treatise-daily` `scoopPhase1()`: returned **1** item — `SEC PR 2026-126` (Dec. 8) broker-dealer financial responsibility / crypto assets.
- Supplemental FR API probes (Dec 11 all pubs; Dec 1–11 agency windows for SEC/CFTC/FinCEN/OCC/Treasury/Fed; term searches Nov 27–Dec 11 for cryptocurrency / digital asset / stablecoin / prediction market / virtual currency / bitcoin / crypto).
- Dec 11 crypto/digital-asset term noise: aviation special conditions, FCC spectrum, DOL ERISA fiduciary safe harbor (`FR 2026-25049` — alternative assets / crypto incidental only), FFIEC UFIRS notice (`FR 2026-24969`), FDIC sunshine (`FR 2026-25188`) — **SKIP** as treatise crypto doctrine.
- Agency pages: CFTC press Release **9334-26** (HTTP 200) confirming Dec 4 approval of event-contracts final; SEC press `2026-126` (WebFetch OK); FR API metadata for ranked backlog.
- Confirmed treatise gaps on `main`: `2026-25000`, `2026-21706`, `2026-20466`/`IA-7023`, `2026-19966`, `2026-19860`/`19899`, `2026-20371`, `2026-24896`, `2026-20888`, SEC `2026-126` all **ABSENT** from `fedreg/`. MEXC `2026-22962` **PRESENT** on `fedreg/fincen.md` post-#31; Index still lacks optional `2026-24887` / `91 FR 80109` FR cite (operative date already correct).
- Cite-verify (winner + key competitors): CFTC `2026-25000` govinfo PDF HEAD 200 + FR API JSON 200 (`91 FR 80646`, eff. `2027-02-08`); CFTC press 9334-26 GET 200; OCC GENIUS FR API 200; IA-7023 FR API 200; SEC `2026-126` WebFetch OK — **FR proposing release still unpublished** (SEC proposed-rule window Dec 8–20 count **0**).

## Candidates Ranked

### 1. [CFTC] Final Rule: Prediction Markets; Public Interest Determinations (`FR 2026-25000`, `91 FR 80646`) — **DAY’S WINNER**

- Date: Commission approval `2026-12-04` (Release 9334-26) / FR `2026-12-09` / effective `2027-02-08`
- Target page: `fedreg/cftc.md` — existing **Event Contracts and Prediction Markets** + withdrawn 2024 proposal sections already frame Selig’s direction to advance **new** prediction-markets standards; final `2026-25000` was the awaited successor and was **absent** from `main` at scoop.
- Primary URLs:
  - https://www.federalregister.gov/documents/2026/12/09/2026-25000/prediction-markets-public-interest-determinations
  - https://www.govinfo.gov/content/pkg/FR-2026-12-09/pdf/2026-25000.pdf
  - https://www.cftc.gov/PressRoom/PressReleases/9334-26
- Substance: Binding CFTC final revising 17 C.F.R. § 40.11 and adding Appendix F — contract-by-contract public-interest determinations for event contracts involving enumerated Special Rule activities; defines “gaming” and “involve”; timed 90-day review process. Not a categorical ban of the 2024 proposal type. Treatise-relevant as crypto-adjacent blockchain prediction-market doctrine.
- Tag: **AUTO-INCLUDE** (Final rule in Federal Register; fills an explicit treatise gap)
- Disposition: **SHIP** as `update/cftc-prediction-markets-2026-12-11` (sole substantive treatise PR today).

### 2. [OCC / Treasury] Final Rule: Implementing the GENIUS Act for Payment Stablecoin Issuance (`FR 2026-21706`, `12 CFR Part 15`)

- Date: `2026-10-23` (FR) / effective `2027-01-18`
- Target page: `fedreg/occ.md`
- Primary URL: https://www.federalregister.gov/documents/2026/10/23/2026-21706/implementing-the-guiding-and-establishing-national-innovation-for-us-stablecoins-act-for-the
- Tag: **AUTO-INCLUDE** — durable **#1 undrafted GENIUS/banking** final; yields today’s slot to CFTC `2026-25000` (fresher same-week final + explicit `cftc.md` gap).
- Disposition: **BACKLOG / next shipping day** unless Gregory prioritizes banking/GENIUS.

### 3. [SEC] Proposed Broker-Dealer Financial Responsibility Framework for Crypto Assets (`SEC PR 2026-126`)

- Date: `2026-12-08` (SEC press); **FR still unpublished** as of 2026-12-11 scoop.
- Target page: `fedreg/sec.md`
- Primary URL: https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- Tag: **EVALUATE (High)** — major BD net-capital / customer-protection crypto proposal; wait for FR text.
- Disposition: **HOLD** — re-check next cycle for FR document number.

### 4. [SEC] Proposed Rule: Adviser and Regulated Fund Custody Rules; Crypto Custody Rules (`IA-7023` / `FR 2026-20466`)

- Date: FR `2026-10-06`; comments closed `2026-12-07` (PASSED)
- Primary URL: https://www.federalregister.gov/documents/2026/10/06/2026-20466/adviser-and-regulated-fund-custody-rules-crypto-custody-rules
- Tag: **EVALUATE (High)** → **BACKLOG** behind CFTC final, OCC GENIUS final, and fresher SEC `2026-126`.

### 5. [Treasury] Final Rule: SCRC State Certification Forms/Procedures (`FR 2026-19966`)

- Date: `2026-09-30` (FR / effective)
- Primary URL: https://www.federalregister.gov/documents/2026/09/30/2026-19966/forms-and-procedures-for-review-of-state-certifications-by-the-stablecoin-certification-review
- Tag: **AUTO-INCLUDE** → **BACKLOG** after OCC GENIUS (and after today’s CFTC ship).

### 6. [Fed] GENIUS Act Proposed Rules (`FR 2026-19860`, `FR 2026-19899`)

- Date: `2026-09-29`; comments closed `2026-11-30`
- Tag: **EVALUATE** → **BACKLOG**.

### 7. [FinCEN] Proposed Rule: Special Measure Regarding A7 Network Sub-Agents (`FR 2026-20371`)

- Date: `2026-10-05`; comments closed `2026-11-04`
- Target page: `fedreg/fincen.md` (now free post-#31)
- Tag: **EVALUATE / BACKLOG** — does not outrank CFTC final or OCC GENIUS today.

### 8. [FinCEN] Optional Index polish — MEXC extension `FR 2026-24887` / `91 FR 80109`

- Status: Operative Jan 9, 2027 date already on `main` via #31; Index still lacks the FR document cite.
- Disposition: **BACKLOG / small additive** — not today’s winner; do not expand CFTC PR into FinCEN Index chore.

### 9. [CFTC] Regulation Customer Protection & Identification (`FR 2026-24896`) + Regulation Crypto (`FR 2026-20888`)

- `FR 2026-24896` (2026-12-08; comments due 2027-02-08): **EVALUATE** — proposed; below Prediction Markets **final**.
- `FR 2026-20888` (comments close **2026-12-14**): **EVALUATE / BACKLOG** — still below today’s final + OCC GENIUS + major SEC proposals.

### 10. [Prune] FinCEN CVC Mixing / Unhosted Wallet / Leadership tense (`.automation/prune/queue.md`)

- Confirmed still stale on `main` (`CVC Mixing Rule` still says not formally withdrawn; Unhosted Wallet still cites Apr 2024 agenda notice as formal withdrawal; Leadership “As of February 2026”).
- Tag: **PRUNE** — competes but does **not** outrank net-new CFTC final for today’s slot; deferred (could pair later with FinCEN A7 or Index `24887`).

### 11. [State backlog #12–#19]

- Available for coordinator yes/no; none outranks CFTC `2026-25000` for a federal AUTO-INCLUDE day.

### 12. SKIP / noise

- DOL EBSA `FR 2026-25049` (ERISA DIA fiduciary / alternative assets): crypto-incidental — **SKIP** for this treatise.
- FFIEC UFIRS `FR 2026-24969`; FDIC sunshine `FR 2026-25188`; Dec 11 SEC SRO/info-collection noise; OFAC sanctions notices without new crypto doctrine; FinCEN UBL UAE `FR 2026-24633`; OCC FDTA redesignation `FR 2026-24423` — **SKIP**.

## Ship gate

**Ship one substantive PR:** CFTC Prediction Markets final → `fedreg/cftc.md`. Preferences + playbook satisfied (≤1/day; #31 no longer blocking). Human-all: leave PR open for Gregory yes/no; **do not merge**.
