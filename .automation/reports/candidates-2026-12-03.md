# Candidate ledger — 2026-12-03 (Catch-up Cycle)

Lookback: ~10+ days since `2026-11-25` (catch-up window covering `2026-11-24`–`2026-12-03`; `scoopPhase1()` run with 14-day window). Phase 1 sections only: SEC → CFTC → OFAC.

Scoop: `agents/treatise-daily` `scoopPhase1()` — **1** item (`2026-118`, SEC IAC Dec. 3 Virtual Meeting). Supplemental paced probes: `sec.gov/featured-topics/crypto-task-force/cryptosec`, CorpFin/TM/IM no-action letters pages, SEC press + speeches/statements RSS, SEC litigation releases, Federal Register API (`2026-11-23`–`2026-12-03`), CFTC press room + staff letters (`26-30`..`26-36`), and OFAC `recent-actions` (`20261123`–`20261203`).

**Preconditions:** `main` @ `eb749bc` (includes merged PR #25 / SEC LR-26690, PR #26 / CFTC Backpack-TLD, PR #27 / CFTC Staff Letter 26-31, and PR #28 / fedreg nav). No open `update/*-2026-12-03` PR. Open GitHub PRs are older state/federal drafts only (#12–#19).

## Scoop items

### 1. [SEC] SEC Investor Advisory Committee to Host Dec. 3 Virtual Meeting (`PR 2026-118` / `iac-120326`)

- Date: 2026-11-25 (notice) / 2026-12-03 (meeting)
- Source: `sec.gov/press` (`2026-118`), FR Sunshine Act Notice `2026-24202` (2026-11-27), agenda `https://www.sec.gov/about/advisory-committees/investor-advisory-committee/iac120326-agenda`
- URL: https://www.sec.gov/newsroom/press-releases/2026-118-sec-investor-advisory-committee-host-dec-3-virtual-meeting
- Substance: Morning panel *"Tokenizing U.S. Public Company Shares: The SEC's Innovation Exemption"* discussing the Sept. 17, 2026 Innovation Exemption (`34-106402`, TSVs 0.25%/2.5% ADTV caps, issuer opt-outs). Advisory committee panel; no binding Commission rulemaking or enforcement action.
- Orchestrator tag: **EVALUATE → SKIP** (advisory meeting; note underlying Sept. 17 Innovation Exemption `34-106402` in backlog for a dedicated future cycle).

## Supplemental probes

### 2. [SEC] Division of Corporation Finance No-Action Letter — Molecule AG (`2026-11-24`)

- Response URL: https://www.sec.gov/rules-regulations/no-action-interpretive-exemptive-letters/division-corporation-finance-no-action/molecule-ag-112426 (HTTP 200; signed by Deputy Chief Counsel Jonathan A. Ingram)
- Incoming Letter URL: https://www.sec.gov/files/corpfin/no-action/molecule-ag-nal-111926.pdf (HTTP 200; dated 2026-11-19, Cahill Gordon & Reindel LLP)
- Discovery source: `https://www.sec.gov/featured-topics/crypto-task-force/cryptosec` (top row, last updated `2026-11-24`; omitted from SEC press RSS, so missed by the Nov. 25 cycle)
- Scope: Staff will not recommend enforcement action if, in reliance on counsel's opinion, Molecule's Delaware subsidiary LabsCo offers and sells DeSci "Project Tokens" under the Coin-to-Company (`C2C`) model with a Wyoming UNA DAO (`Wyo. Stat. Ann. § 17-22-101 et seq.`) without Securities Act § 5 or Exchange Act § 12(g) registration. Applies the `"digital tool"` taxonomy of Commission Interpretive Release No. `33-11412` (`2026.03.17`) and _Forman_, addresses non-transferable 1:1 `Locked Token Receipts`, and analyzes why a separate discretionary future equity offering (with post-issuance 1:1 token-locking identity credentials) is neither an investment contract nor an `"option"` / `"right to subscribe"`.
- Tag: **AUTO-INCLUDE** (precedent-setting CorpFin no-action letter under `monitoring-config.md`).
- Disposition: **DAY'S WINNER — Ship.**

### 3. [SEC] Chairman Paul S. Atkins — Opening Remarks at the Investor Advisory Committee Meeting (`2026-12-03`)

- URL: https://www.sec.gov/newsroom/speeches-statements/atkins-opening-remarks-investor-advisory-committee-meeting-120326 (HTTP 200)
- Substance: Welcomes IAC panel on tokenized NMS stock under the Sept. 17 Innovation Exemption (`34-106402`), describes the exemption as a near-term step ahead of future notice-and-comment rulemaking, and carries standard individual-views disclaimer.
- Tag: **EVALUATE → SKIP** — reiterates existing policy direction without new binding action or distinct doctrine; supports queuing `34-106402` for a future cycle.

### 4. [SEC] Commissioner Mark T. Uyeda — Remarks at 2026 FIA Asia Derivatives Conference (`2026-12-02`)

- URL: https://www.sec.gov/newsroom/speeches-statements/uyeda-remarks-2026-fia-asia-derivatives-conference-120226 (HTTP 200)
- Substance: Part III ("Tokenization") summarizes the Sept. 17 Innovation Exemption as an iterative regulatory experiment; individual views disclaimer.
- Tag: **SKIP** — high-level overview of existing September order; no new legal rule or framework.

### 5. [SEC] Non-Crypto SEC Releases & Staff Letters (`2026-12-01`–`2026-12-02`)

- `CVR Trust` CorpFin No-Action Letter (`2026-12-02`): liquidating trust contingent value rights in M&A — **SKIP** (non-crypto).
- `PR 2026-119` (`2026-12-01`): Morgan Stanley security-based swap reporting violations — **SKIP** (non-crypto).
- `PR 2026-120` / `IA-7041` (`2026-12-02`): Investment adviser proxy voting guidance — **SKIP** (non-crypto).

### 6. [CFTC] Final Rule: Data Reporting Requirements for Certain Event Contracts (`FR 2026-24209`, 91 FR 77290, `2026-11-30`; `PR 9330-26`, `2026-11-23`)

- URL: https://www.federalregister.gov/documents/2026/11/30/2026-24209/data-reporting-requirements-for-certain-event-contracts (effective `2027-01-29`)
- Substance: Adopts Part 16 reporting framework for "Covered Event Contracts." Notes in preamble (citing CFTC Letter No. 26-01) that whether binary/bounded swaps referencing digital assets are Covered Event Contracts depends on meeting the `§ 16.03(a)` definition.
- Tag: **EVALUATE → SKIP** — continuity with `2026-11-25` decision skipping `PR 9330-26`; prediction-market reporting rule without standalone crypto-asset doctrine (may revisit in a future prediction-markets cycle).

### 7. [CFTC] PR 9332-26 — 24/7 Trading Roundtable Participants (`2026-12-01`)

- URL: https://www.cftc.gov/PressRoom/PressReleases/9332-26
- Tag: **SKIP** — administrative participant announcement for Dec. 15 roundtable (companion to skipped `9327-26` agenda).

### 8. [OFAC] Recent Actions & FR Notices (`2026-11-24`–`2026-12-03`)

- `2026-12-02` Iran-related Designation (`BUTT, Omer Farooq`): https://ofac.treasury.gov/recent-actions/20261202 — zero crypto addresses (`SKIP`).
- `FR 2026-24511` (`2026-12-03`) and `FR 2026-23961` (`2026-11-25`): OFAC sanctions notices — zero digital-currency terms (`SKIP`).
- `FR 2026-23908` (`2026-11-24`): Federal Register publication of Nov. 19 Counter-Narcotics designations including 1x TRX address (`VARELA VILLAR, Alexandre`) — already evaluated and skipped in `decision-2026-11-23.md` (`SKIP`).

### 9. [Out-of-Phase-1 / Hold] FinCEN MEXC `FR 2026-22962` (`2026-11-10`, effective `2026-12-10`)

- Tag: **HOLD** — FinCEN / Treasury-family action (`fedreg/fincen.md`), not OFAC / Phase 1; Phase 1 winner (`Molecule AG`) present.

## Backlog Candidates Noted for Future Cycles (Do Not Bundle Today)

Observed on `Crypto@SEC` and SEC rulemaking logs from before the Nov. 24–Dec. 3 catch-up window (not yet in `fedreg/sec.md` and reserved for dedicated future PRs):
1. **SEC Interpretive Release No. `33-11412` (`2026.03.17`)** (*Application of the Federal Securities Laws to Certain Types of Crypto Assets*, `S7-2026-09`) + CorpFin FAQs (`2026.09.25`, `2026.11.02`) — referenced briefly today as context for Molecule AG, merits full treatment of the five-category taxonomy.
2. **SEC Innovation Exemption (`2026.09.17`, Release No. `34-106402`)** + Trading & Markets FAQs (`2026.10.20`) + Dec. 3 IAC panel context (tokenized NMS stocks on TSVs).
3. **SEC Proposed Rule: Regulation Crypto Assets (`2026.08.18`)** ($5M / $75M offering exemptions + safe harbor).
4. **SEC Proposed Rule: Investment Adviser and Regulated Fund Custody Rules; Crypto Custody Rules (`2026.10.01`, `IA-7023`)** (comments due `2026-12-07` — timely for an upcoming cycle).
5. **SEC CorpFin No-Action Letter — Canton Coin (`2026.11.03`)** (`digital commodity` / programmatic minting under `33-11412`) and IM/TM letters (*Franklin Templeton* `2026.08.12`, *HQLAx* `2026.05.04`, *DTC* `2025.12.11`).

## Ranking Outcome

| Item | Tag | Disposition |
|------|-----|-------------|
| SEC CorpFin NAL — Molecule AG (`2026-11-24`) | AUTO-INCLUDE | **Ship** — day's winner (`fedreg/sec.md`) |
| SEC IAC Dec. 3 Meeting + Atkins Dec. 3 Remarks | EVALUATE → SKIP | Advisory panel; queue underlying `34-106402` for future cycle |
| SEC Uyeda Dec. 2 FIA Asia Remarks | SKIP | High-level summary of existing Sept. order |
| SEC CVR Trust NAL / PR 2026-119 / PR 2026-120 | SKIP | Non-crypto |
| CFTC Final Rule FR 2026-24209 (Event Contracts) | EVALUATE → SKIP | Prediction-market reporting; continuity with 11-25 skip |
| CFTC PR 9332-26 (24/7 Roundtable Participants) | SKIP | Administrative |
| OFAC 2026-12-02 / FR 2026-24511 / 23961 / 23908 | SKIP | No new crypto doctrine (23908 = already-skipped Nov. 19 1x TRX) |
| FinCEN MEXC FR 2026-22962 | HOLD | Not OFAC / Phase 1 |
