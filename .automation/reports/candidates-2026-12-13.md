# Candidate ledger — 2026-12-13 (Phase 2 Cycle 10)

Lookback: 14-day primary scoop (`2026-11-29`–`2026-12-13`) plus Phase 2 Federal Register & held/queued items from `decision-2026-12-12.md`. Phase 2 scope active (PR #30 merged): SEC, CFTC, OFAC, Treasury family (incl. FinCEN), banking/consumer agencies (OCC, Fed, FDIC, NCUA, CFPB, FTC), DOJ/FBI, state backlog (#12–#19), and prune.

**Preconditions:**
- Synced `main` @ `3012799` — **PR #31 (FinCEN MEXC)**, **PR #32 (CFTC Prediction Markets)**, and **PR #33 (OCC GENIUS Final FR 2026-21706)** all merged. Path clear for a new substantive treatise PR today.
- Confirmed **no** open `update/*-2026-12-13` PR (and no remote `update/*-2026-12-13` head) at scoop start. Open PRs are state backlog #12–#19 only.
- Preferences (`preferences.md`): at most one substantive treatise PR per day for Gregory’s ~15 min review; human-all merges; **do not merge**.
- Federal Register publication count for calendar date `2026-12-13`: **0** at scoop time (America/New_York morning). Upcoming Dec 14 FR previews noted but **not** eligible for today’s cite-verify as published text.

**Scoop sources:**
- `agents/treatise-daily` `scoopPhase1()`: returned **1** item — `SEC PR 2026-126` (Dec. 8) broker-dealer financial responsibility / crypto assets.
- Supplemental FR API probes: document lookups for `2026-20466`, `2026-19966`, `2026-19860`/`19899`, `2026-20371`, `2026-24887`, `2026-21706`; SEC FR window Dec 1–13 for `2026-126` proposing text (`S7-2026-41` / `34-107081` term search **count 0**).
- Preview (not today’s winner): FR `2026-25361` (FDIC GENIUS approval requirements) and `2026-25395` (off-channel communications safe harbor) show `publication_date=2026-12-14` — hold for next cycle after publication.
- Confirmed treatise gaps on `main`: `2026-20466` / IA-7023 **ABSENT** from `fedreg/sec.md` (Proposed Rules still ends at withdrawn safeguarding + “Regulation Crypto remains to be seen”); `2026-19966` SCRC IFR **ABSENT** from `fedreg/treasury.md` (GENIUS section still ANPRM-level on SCRC forms); Fed `2026-19860`/`19899` **ABSENT** from `fedreg/thefed.md`; FinCEN A7 `2026-20371` **ABSENT**; Index still lacks optional `2026-24887`. OCC `2026-21706` **PRESENT** post-#33.
- Cite-verify (winner): IA-7023 FR HTML HEAD 200; govinfo PDF HEAD 200; FR API JSON 200 (`91 FR 63870`, comments `2026-12-07`, dockets IA-7023 / IC-36353 / S7-2026-35, RIN 3235-AN46).

## Candidates Ranked

### 1. [SEC] Proposed Rule: Adviser and Regulated Fund Custody Rules; Crypto Custody Rules (`IA-7023` / `FR 2026-20466`) — **DAY’S WINNER**

- Date: FR `2026-10-06`; comments closed `2026-12-07` (PASSED)
- Target page: `fedreg/sec.md` — Proposed Rules section still treats Atkins-era crypto custody as unfinished after safeguarding withdrawal; IA-7023 **absent**.
- Primary URLs:
  - https://www.federalregister.gov/documents/2026/10/06/2026-20466/adviser-and-regulated-fund-custody-rules-crypto-custody-rules
  - https://www.govinfo.gov/content/pkg/FR-2026-10-06/pdf/2026-20466.pdf
- Substance: Major SEC proposed package creating adviser/fund crypto self-custody pathways (conditions: quarterly no-permitted-custodian finding; safeguarding/cyber; internal control reports; account statements; financial-asset election), adding state trust companies as permitted crypto custodians under conditions, proposing new IC Act rules 17f-8/17f-9, and redesignating Advisers Act custody rule 206(4)-2 as rule 223-1, with Form ADV/N-CEN modernization including tokenized-fund questions.
- Tag: **EVALUATE (High)** — significant proposed rule filling an explicit treatise gap left by withdrawn safeguarding proposal; SEC tie-break priority over Treasury-family AUTO-INCLUDEs when SEC hit has publishable FR text.
- Disposition: **SHIP** as `update/sec-ia-7023-2026-12-13` (sole substantive treatise PR today).

### 2. [SEC] Proposed Broker-Dealer Financial Responsibility Framework for Crypto Assets (`SEC PR 2026-126`)

- Date: `2026-12-08` (SEC press / Release 34-107081 / File S7-2026-41); **FR still unpublished** as of 2026-12-13 scoop.
- Target page: `fedreg/sec.md`
- Primary URL: https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- Tag: **EVALUATE (High)**
- Disposition: **HOLD** — cannot cite Fed. Reg. pages yet (Dec 1–13 `S7-2026-41` / `34-107081` FR count **0**). Does not outrank IA-7023, which already has full FR text and a closed comment period.

### 3. [Treasury] Interim Final Rule: SCRC State Certification Forms/Procedures (`FR 2026-19966`)

- Date: `2026-09-30` (FR / effective); comments were due `2026-11-30`
- Primary URL: https://www.federalregister.gov/documents/2026/09/30/2026-19966/forms-and-procedures-for-review-of-state-certifications-by-the-stablecoin-certification-review
- Tag: **AUTO-INCLUDE** → **BACKLOG** behind SEC IA-7023 (procedural SCRC forms; SEC tie-break + named next backlog after Dec 12).

### 4. [Fed] GENIUS Act Proposed Rules (`FR 2026-19860`, `FR 2026-19899`)

- Date: `2026-09-29`; comments closed `2026-11-30`
- Tag: **EVALUATE** → **BACKLOG** (proposals; OCC Part 15 final already shipped Dec 12).

### 5. [FinCEN] Proposed Rule: Special Measure Regarding A7 Network Sub-Agents (`FR 2026-20371`)

- Date: `2026-10-05`; comments closed `2026-11-04`
- Target page: `fedreg/fincen.md`
- Tag: **EVALUATE / BACKLOG** — does not outrank SEC IA-7023 today.

### 6. [FinCEN] Optional Index polish — MEXC extension `FR 2026-24887` / `91 FR 80109`

- Status: Operative Jan 9, 2027 date already on `main` via #31; Index still lacks the FR document cite.
- Disposition: **BACKLOG / small additive** — not today’s winner; do not expand SEC PR into FinCEN Index chore.

### 7. [FinCEN] Prune queue (`.automation/prune/queue.md`)

- CVC Mixing Rule / Unhosted Wallet Rule / Leadership tense stale items.
- Disposition: **DEFER** — prune does not outrank net-new SEC IA-7023 custody proposal.

### 8. [FDIC / SEC] Dec 14 FR previews (`2026-25361`, `2026-25395`)

- Publication date on API: `2026-12-14` (not yet today’s published FR day).
- Disposition: **HOLD for 2026-12-14 cycle** — do not draft pre-publication.

### 9. State backlog PRs #12–#19

- Wyoming, New York, Texas, Colorado, California, Montana, Arizona, Florida — open since Feb. 2026.
- Disposition: **HOLD** for coordinator yes/no; no state wins today’s federal treatise slot.

## Ranking rationale (Phase 2 honesty)

1. **SEC `2026-126` still lacks FR text** → cannot be today’s winner despite fresher press date.
2. Among undrafted items with citeable primary FR text, **IA-7023** is the named next backlog after Dec 12, sits in SEC tie-break lane, and fills the explicit safeguarding-successor gap on `sec.md`.
3. Treasury SCRC IFR remains AUTO-INCLUDE but is procedural GENIUS forms; Phase 2 tie-break (SEC → … → Treasury) keeps it behind a High EVALUATE SEC custody rewrite with closed comments.
4. Quiet FR day (0 pubs on Dec 13) → ship durable backlog with full FR text, not invent thin newsroom prose or draft Dec 14 previews.
5. Prune / Index polish / states do not outrank IA-7023 for the daily slot.

## Recommended action

**Create PR:** `update/sec-ia-7023-2026-12-13` → `fedreg/sec.md` (IA-7023 subsection + Index + attribution). Leave open for Gregory yes/no. Do not merge.
