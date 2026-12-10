# Challenge / arbiter — 2026-12-04 FinCEN Section 9714 Order: MEXC Global

## Claim under review

Add a new Special Measures section and MEXC Global subsection to `fedreg/fincen.md` covering FinCEN's final order (`FR Doc. 2026-22962`, `91 Fed. Reg. 72420`, published `2026-11-10`, originally effective `2026-12-10`, amended `2026-12-04` to effective `2027-01-09`) under Section 9714(a) of the Combating Russian Money Laundering Act prohibiting covered U.S. financial institutions from engaging in transmittals of funds (including CVC and Bitcoin) involving offshore MEXC Global entities.

## Cite-verify

| Source | Result |
|--------|--------|
| `https://www.federalregister.gov/api/v1/documents/2026-22962.json` & `body_html_url` | HTTP 200; full 59,875-char Order text extracted; `91 FR 72420`, originally effective `2026-12-10`, signed by Deputy Director Jimmy L. Kirby verified |
| `https://www.govinfo.gov/content/pkg/FR-2026-11-10/pdf/2026-22962.pdf` | HTTP 200 verified |
| `https://www.fincen.gov/sites/default/files/100/MEXC-9714-Extension-of-Effective-Date.pdf` | HTTP 200; Dec. 4, 2026 amended order extends effective date to `2027-01-09`; signed by Acting Director Jenna H. Casanova; all other Nov. 6, 2026 Order provisions unchanged |
| `https://www.fincen.gov/news/news-releases/fincen-extends-effective-date-order-prohibiting-certain-transmittals-funds-involving-mexc-global` | HTTP 200; Dec. 4, 2026 release confirming 30-day extension to January 9, 2027 |
| `https://www.fincen.gov/news/news-releases/operation-economic-outcast-severs-mexc-globals-access-us-financial-system` | HTTP 200; Nov. 6, 2026 release verified |
| `https://home.treasury.gov/news/press-releases/sb0685/` | HTTP 200; Nov. 6, 2026 Treasury release verified |
| `https://www.law.cornell.edu/uscode/text/31/5318A`, `5321`, `5322` | HTTP 200 verified |
| Canonical FR / eCFR web URLs (`federalregister.gov/documents/...`, `ecfr.gov/...`) | Bot-shield redirect in headless fetch; canonical FR URL confirmed via FR API `html_url` and cross-checked against `govinfo.gov` PDF |

## Adversarial checks

1. **Section 9714 vs. Section 311 conflation:** Unlike Huione Group (Section 311 / `31 U.S.C. § 5318A`), MEXC Global was issued under Section 9714(a)(2) of the Combating Russian Money Laundering Act (`Pub. L. 116-283`, amended by `Pub. L. 117-81`, `31 U.S.C. § 5318A note`), which adds a sixth special measure prohibiting transmittals of funds. Draft explains why FinCEN rejected measures (1)–(5) — **PASS.**
2. **U.S. affiliate carve-out:** Order Sections III.A and VI.A.1 expressly exclude any branches, subsidiaries, or offices of MEXC Global located in the United States. Draft discloses prominently — **PASS.**
3. **Custom BSA definitions & inbound CVC impossibility:** Draft accurately notes that the Order overrides `31 C.F.R. § 1010.100(ddd)` to include CVC in "transmittals of funds," includes Bitcoin despite foreign legal tender status, and grants case-by-case discretion where incoming blockchain transfers cannot technically be blocked pre-receipt (`91 Fed. Reg. at 72425 & n.50`) — **PASS.**
4. **Data precision ($16.7B vs "$16B", June vs Sept 2026):** Press releases round to "at least $16 billion" and say "as of September 2026"; FR Order text specifies "$16.7 billion" and "as of June 2026." Draft follows the binding Federal Register Order text precisely — **PASS.**
5. **Scope discipline & stale FinCEN subsections:** Rather than sweeping Oct./Nov. 2026 NPRM withdrawals (`2026-20429`, `2026-20430`, `2026-22809`) or `A7 Network` (`2026-20371`) into a multi-topic FinCEN rewrite, today's PR ships only the binding MEXC Final Order and logs stale Feb. 2026 sentences in `.automation/prune/queue.md` — **PASS.**

## Arbiter disposition

**ACCEPT** for today's single PR. Confidence: high (full Federal Register order text, govinfo PDF, FinCEN release, Treasury `sb0685`, and Dec. 4, 2026 effective-date amendment PDF + news release verified). Pre-merge follow-up (`2026-12-07`): treatise text and index updated so the operative effective date is **January 9, 2027**.
