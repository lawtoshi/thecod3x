# Proposal — FinCEN Section 9714 Final Order: MEXC Global (2026-12-04)

## What

Add `## Special Measures (Section 311 and Section 9714)` → `### MEXC Global (Section 9714 Final Order, November 2026; Effective January 9, 2027)` to `fedreg/fincen.md`, update `Index of Sources` (reverse chronological) with the Federal Register Order (`91 Fed. Reg. 72420`, PDF), FinCEN's December 4, 2026 effective-date amendment (to January 9, 2027), FinCEN release, and Treasury `sb0685`, add the `2026-12-04` bot attribution line (plus `2026-12-07` amendment attribution), and record verified stale FinCEN items in `.automation/prune/queue.md`.

## Why highest priority today

1. **Binding Final Order:** Published `2026-11-10` (`91 Fed. Reg. 72420`); originally effective December 10, 2026, and on December 4, 2026 amended solely to extend the effective date by 30 days to **January 9, 2027**. Under `.automation/daily-cloud-run.md` (Phase 2 active), final rules rank highest.
2. **Held specifically for Phase 2:** Held across Phase 1 cycles (`2026-11-20`–`2026-12-03`) because FinCEN belongs to the Treasury family rather than OFAC.
3. **Outranks SEC `IA-7023` today:** While `IA-7023` (Crypto Custody Proposed Rule, comments due `2026-12-07`) is urgent, it is a *proposed* rule on `fedreg/sec.md` (which just shipped PR #29 yesterday), whereas MEXC is a *final, binding* prohibition on `fedreg/fincen.md` (unupdated since February 2026). `IA-7023` remains #1 in the SEC backlog.

## Primary sources

- https://www.federalregister.gov/documents/2026/11/10/2026-22962/imposition-of-special-measure-prohibiting-the-transmittal-of-funds-involving-mexc-global
- https://www.govinfo.gov/content/pkg/FR-2026-11-10/pdf/2026-22962.pdf
- https://www.fincen.gov/sites/default/files/100/MEXC-9714-Extension-of-Effective-Date.pdf
- https://www.fincen.gov/news/news-releases/fincen-extends-effective-date-order-prohibiting-certain-transmittals-funds-involving-mexc-global
- https://www.fincen.gov/news/news-releases/operation-economic-outcast-severs-mexc-globals-access-us-financial-system
- https://home.treasury.gov/news/press-releases/sb0685/

## Challenge / arbiter

See `challenge.md` — **ACCEPT** with U.S.-entity exclusion, inbound-CVC discretion, order-vs-rulemaking, and EO 14294 mens rea disclosures.

## Risks / ambiguities

- Issued by administrative order without pre-effective notice-and-comment (no cessation date; post-issuance submissions via `www.fincen.gov/contact`).
- Expressly excludes any U.S.-located MEXC branches, subsidiaries, or offices while sweeping in all non-U.S. affiliates and successors.
- Existing `fedreg/fincen.md` subsections on the 2020 Unhosted Wallet NPRM and 2023 CVC Mixing NPRM contain pre-October 2026 status text; queued cleanly in `.automation/prune/queue.md` rather than bundled into this PR.
