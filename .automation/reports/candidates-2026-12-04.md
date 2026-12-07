# Candidate ledger — 2026-12-04 (Phase 2 Cycle 1)

Lookback: 14-day primary scoop (`2026-11-20`–`2026-12-04`) plus Phase 2 cross-agency Federal Register & newsroom probes (`2026-09-01`–`2026-12-04`) and previously held/queued items from `2026-12-03`. Phase 2 scope active (PR #30 merged): SEC, CFTC, OFAC, Treasury family (incl. FinCEN, IRS, FSOC, FATF), banking/consumer agencies (OCC, Fed, FDIC, NCUA, CFPB, FTC), DOJ/FBI, state backlog, and prune.

**Preconditions:** `main` @ `1f2b879` (PR #29 SEC Molecule AG NAL and PR #30 Phase 2 activation merged). No open `update/*-2026-12-04` PR. Open GitHub PRs are older state drafts only (#12–#19).

**Scoop sources:**
- `agents/treatise-daily` `scoopPhase1()`: returned **1** item (`SEC PR 2026-118`, IAC Dec. 3 Virtual Meeting — previously evaluated and skipped on `2026-12-03`).
- Supplemental Federal Register API probes (`2026-12-01`–`2026-12-04` across all Phase 2 agencies; `2026-10-01`–`2026-12-04` FinCEN; `2026-09-01`–`2026-12-04` crypto/stablecoin/GENIUS Act terms).
- Agency feeds/pages: FinCEN newsroom, Treasury press releases, SEC press/speeches RSS (`sec.gov` Fair Access UA), `Crypto@SEC`, CFTC press room + staff letters (`26-34`–`26-40` = 404), OFAC `recent-actions`, Fed RSS, DOJ RSS, FDIC/OCC FR notices.

## Candidates Ranked

### 1. [FinCEN / Treasury Family] Final Order: Imposition of Special Measure Prohibiting the Transmittal of Funds Involving MEXC Global (`FR 2026-22962`, `91 FR 72420`)

- Date: `2026-11-06` (FinCEN/Treasury announcements) / `2026-11-10` (FR publication) / originally `2026-12-10` effective / **amended `2026-12-04` → effective `2027-01-09`**
- Target page: `fedreg/fincen.md`
- Primary URLs:
  - https://www.federalregister.gov/documents/2026/11/10/2026-22962/imposition-of-special-measure-prohibiting-the-transmittal-of-funds-involving-mexc-global
  - https://www.govinfo.gov/content/pkg/FR-2026-11-10/pdf/2026-22962.pdf
  - https://www.fincen.gov/sites/default/files/100/MEXC-9714-Extension-of-Effective-Date.pdf
  - https://www.fincen.gov/news/news-releases/fincen-extends-effective-date-order-prohibiting-certain-transmittals-funds-involving-mexc-global
  - https://www.fincen.gov/news/news-releases/operation-economic-outcast-severs-mexc-globals-access-us-financial-system
  - https://home.treasury.gov/news/press-releases/sb0685/
- Substance: Binding final order under Section 9714(a) of the Combating Russian Money Laundering Act (Pub. L. 116-283, amended by Pub. L. 117-81, `31 U.S.C. § 5318A note`) prohibiting covered U.S. financial institutions from engaging in any transmittal of funds (explicitly including CVC and Bitcoin) involving offshore MEXC Global entities, based on $16.7B in assessed illicit activity (Russian sanctions evasion via Garantex/Grinex/A7 Network/A7A5 stablecoin, Iran/IRGC/Al-Qassam Brigades, DPRK, and $1.99B cybercrime/ransomware). Expressly excludes U.S. MEXC affiliates/branches/offices and grants inbound CVC compliance discretion. Dec. 4, 2026 amendment extends only the effective date (to Jan. 9, 2027); all other provisions unchanged.
- Tag: **AUTO-INCLUDE** (Final rule/order in Federal Register; Phase 2 gives final rules highest priority; held from Phase 1 on Nov. 20–Dec. 3 specifically for Phase 2; effective date now Jan. 9, 2027).
- Disposition: **DAY'S WINNER — Ship (`fedreg/fincen.md`).** Pre-merge amend `2026-12-07` for effective-date extension.

### 2. [SEC] Proposed Rule: Adviser and Regulated Fund Custody Rules; Crypto Custody Rules (`FR 2026-20466`, `91 FR 63870`, Release Nos. `IA-7023`, `IC-36353`, `S7-2026-35`)

- Date: `2026-10-01` (SEC release) / `2026-10-06` (FR publication) / **`2026-12-07` (comments close — 3 days away)**
- Target page: `fedreg/sec.md`
- Primary URL: https://www.federalregister.gov/documents/2026/10/06/2026-20466/adviser-and-regulated-fund-custody-rules-crypto-custody-rules
- Substance: Economically significant (`RIN 3235-AN46`) proposed rulemaking creating new Investment Company Act custody rules and amending Advisers Act custody/recordkeeping rules and Form ADV / Form N-CEN for crypto assets and tokenized funds.
- Tag: **EVALUATE (High-priority queued item) → HOLD for next SEC cycle.**
- Why ranked #2 behind FinCEN MEXC: MEXC is a **binding Final Order** (originally effective Dec. 10; amended Dec. 4 to effective Jan. 9, 2027), whereas `IA-7023` is a **Proposed Rule** (Phase 2 playbook: final rules rank highest). Additionally, `fedreg/sec.md` received yesterday's PR (#29), while `fedreg/fincen.md` has not been updated since February 2026. Keep `IA-7023` #1 in the SEC queue for the next cycle (around comment close Dec. 7).

### 3. [FinCEN] Proposed Rule: Special Measure Regarding United Bank Limited UAE (`FR 2026-24633`, `91 FR 79594`)

- Date: `2026-12-02` (press release) / `2026-12-04` (FR publication)
- Primary URLs:
  - https://www.federalregister.gov/documents/2026/12/04/2026-24633/proposal-of-special-measure-regarding-united-bank-limited-uae-as-a-financial-institution-operating
  - https://www.fincen.gov/news/news-releases/operation-economic-outcast-targets-uae-branches-pakistan-based-bank/
- Substance: Section 311 NPRM targeting UAE branches of a Pakistani bank for correspondent banking restrictions. Mentions `FIN-2026-Alert002` (May 11, 2026 IRGC digital asset alert) only in background footnotes; not a crypto rulemaking.
- Tag: **SKIP** (non-crypto correspondent-banking NPRM; note `FIN-2026-Alert002` in FinCEN backlog).

### 4. [FinCEN] Other Recent FinCEN Actions (Oct.–Nov. 2026) — Backlog & Prune

- `FR 2026-20429` (`91 FR 63513`, `2026-10-06`): Withdrawal of Oct. 2023 CVC Mixing Section 311 NPRM (`SKIP` as standalone day winner; logged in `.automation/prune/queue.md` to update stale Feb. 2026 "not formally withdrawn" text in `fedreg/fincen.md`).
- `FR 2026-20430` (`91 FR 63514`, `2026-10-06`): Formal FR withdrawal of Dec. 2020 Unhosted Wallet NPRM (logged in `.automation/prune/queue.md` alongside erroneous `2024-16461` Semiannual Agenda citation).
- `FR 2026-22809` (`91 FR 70824`, `2026-11-09`): Withdrawal of Oct. 2020 joint Fed/FinCEN $250 Travel Rule / CVC NPRM (logged in `.automation/prune/queue.md`).
- `FR 2026-20371` (`91 FR 63208`, `2026-10-05`): Proposed Section 9714 special measure regarding A7 Network's sub-agents (cites A7A5 ruble-backed stablecoin; queued in FinCEN backlog for finalization or dedicated proposed-rule cycle).

### 5. [CFTC] PR 9333-26 — Proposed Rule on Retail Market Participant Protections (`2026-12-03`)

- URL: https://www.cftc.gov/PressRoom/PressReleases/9333-26
- Substance: NPRM proposing Part 39 non-intermediated DCO clearing protections, DCM/DCO marketing rules, and incentive-program standards for retail derivatives ("minis"). No standalone crypto doctrine in release text.
- Tag: **EVALUATE → SKIP** (general retail derivatives/DCO NPRM; watch Federal Register publication for any crypto/prediction-market specifics).

### 6. [SEC] Dec. 3–4 Speeches & Press Releases (`2026-12-03`–`2026-12-04`)

- `PR 2026-122` (Nasdaq microcap IPO listing rule enforcement, `2026-12-04`) & `PR 2026-121` (Freedom Holding Corp. fraud, `2026-12-04`): zero crypto substance (`SKIP`).
- Commissioner Uyeda Dec. 3 IAC Remarks & Chairman Atkins Dec. 3 NYBA Remarks: passing reference to Sept. 17 Innovation Exemption in Uyeda's remarks; no new policy (`SKIP`).

### 7. [Banking / Fed / FDIC / OCC / DOJ / OFAC] Dec. 1–4 Releases & FR Notices

- `OFAC FR 2026-24611` (`2026-12-04`, Cuba determination) & `FR 2026-24511` (`2026-12-03`, non-crypto sanctions): **SKIP**.
- `Fed FR 2026-24595` (`2026-12-04`, Reg J checks/Fedwire/FedNow): zero crypto content (`SKIP`).
- `FDIC FR 2026-24372` (`2026-12-01`, RFI on IT Exams): incidental mention of post-quantum cryptography / blockchain recordkeeping among IT exam topics (`SKIP`).
- `OCC FR 2026-24423` (`2026-12-02`, FDTA Redesignation): technical CFR renumbering referencing OCC's Oct. 23, 2026 GENIUS Act final rule (`FR 2026-21706`, `12 CFR Part 15`) — queue Oct. 23 OCC GENIUS Act final rule, Sept. 30 Treasury SCRC final rule (`FR 2026-19966`), and Sept. 29 Fed GENIUS Act proposals (`FR 2026-19860`, `19899`) in Phase 2 banking/Treasury backlog!
- `DOJ` & `Fed` RSS feeds: zero crypto hits (`SKIP`).

### 8. [State Backlog & Prune Queue]

- State PRs #12–#19 remain open for coordinator yes/no disposition; no breaking state law/AG action today outranks FinCEN MEXC.
- `.automation/prune/queue.md` updated today with verified stale `fedreg/fincen.md` items rather than bundling them into today's MEXC PR.
