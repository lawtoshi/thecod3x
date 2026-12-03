# Daily treatise cycle — Project cloud worker playbook

**Interim primary path (non-Enterprise):** the Project coordinator spawns one Cursor **cloud worker** per day. That worker runs this playbook against `main`. No laptop must stay open. No Cursor service account / managed Agent SDK deploy required.

Keep `agents/treatise-daily/` as the long-term Agent SDK project for when Gregory has a **team with agent hosting** (and, if required, Enterprise service accounts). Until then, **do not** depend on `agent-sdk deploy` from cloud workers.

## Coordinator trigger (once per calendar day)

1. Spawn a cloud worker on repo `lawtoshi/thecod3x` @ `main`.
2. Point it at this file + locked configs:
   - `.automation/daily-cloud-run.md` (this playbook)
   - `.automation/editorial-constitution.md`
   - `.automation/monitoring-config.md`
   - `.automation/weekly-crypto-monitor.md`
3. After the worker finishes, ask Gregory: **“Are you ready to merge today’s treatise PR?”** (or report a clean no-op).

Suggested spawn prompt:

```text
Run today’s thecod3x treatise cycle using .automation/daily-cloud-run.md.
Phase 2 scope (see "Phase 2 ranking scope" below).
Human-all: open at most one substantive PR, or report a clean no-op with reasons.
Do not merge. Do not deploy Agent SDK.
```

## Worker steps (serial)

1. **Checkout `main`** and confirm no open `update/*-YYYY-MM-DD` PR already exists for today (≤1 substantive treatise PR/day).
2. **Scoop** sources (the helper is still named `scoopPhase1`; it is a broad Federal Register + SEC/CFTC feed scoop — reuse deterministic helpers when possible):

   ```bash
   cd agents/treatise-daily
   npm ci
   node --import tsx -e 'import { scoopPhase1, formatCandidatesMarkdown } from "./bot/lib/scoop.ts";
   const s = await scoopPhase1();
   console.log(formatCandidatesMarkdown(s));'
   ```

   The helper tags every non-SEC/CFTC hit `[OFAC]`. Re-tag each item to its real owner page (e.g. FinCEN → `fedreg/fincen.md`) when ranking. For Phase 2 also check the agencies and state backlog listed below.

   Write the ledger to `.automation/reports/candidates-YYYY-MM-DD.md` (branch only if shipping a PR).
3. **Rank** with AUTO-INCLUDE / EVALUATE / SKIP from `weekly-crypto-monitor.md`. Apply the Phase 2 ranking scope below. Quiet days → **stop** with a short no-op note (no empty PR).
4. **Draft** only the day’s winner (~15 min review package). Match house style; primary sources only; attribution line:

   `This update created by bots on [DATE] and approved by a human on [DATE].`
5. **Cite-verify** every material URL (fetch must succeed). Drop unverified claims.
6. **Challenge + arbiter** (adversarial accuracy pass). On reject / blocking low-confidence → no-op or hold.
7. **Ship** at most one PR:
   - Branch: `update/<focus>-YYYY-MM-DD`
   - Body: What → Why highest priority → Primary sources → Challenge/arbiter → Risks/ambiguities
   - Include automation artifacts under `.automation/reports|decisions|proposals/` when useful
8. **Hand off** to coordinator with PR URL or clean no-op reasons. Never merge.

## Phase 2 ranking scope (active 2026-12-03)

Phase 1 (SEC → CFTC → OFAC rotation) is complete. One winner/day still; ranking now draws from all of:

- **SEC, CFTC, OFAC** — unchanged; remain the default tie-break order.
- **Treasury family** — `fedreg/treasury.md`, **FinCEN** (`fincen.md`), IRS, FSOC, FATF, plus OCC, Fed, FDIC, NCUA, CFPB, FTC, DOJ/FBI, Exec, Federal Statutes (all live on `main`), as ingest hits warrant (final rules rank highest).
- **State backlog** — surface merge-ready T1 drafts (open PRs #12–#19) for yes/no, and ≤1 new state draft/month from T2→T3 per the plan (no freeze); a state wins a day only if it is that day's top priority.
- **Prune** (`.automation/prune/queue.md`) competes for the day's slot; it wins only if it outranks net-new law, or ships as a small additive fix in that day's PR.
- **Loosen-gating prompt** — about every 4 weeks (or sooner if review lag exceeds the 72h SLA), the coordinator asks Gregory whether to loosen human-all, citing decision-log accuracy. The worker never loosens on its own.

**First Phase 2 candidate:** FinCEN final rule on MEXC (FR 2026-22962, effective Dec 10) — verify against the Federal Register before drafting.

Unchanged: human-all merges, ≤1 substantive PR/day, hard cap 3 serial drafts, 75% spend ceiling, experimental banner, Litigation Tracker never repatriated.

## Cost / pace

- Spend ceiling **75%** of applicable Cursor limits for this Project.
- Default **1** section draft/day (hard cap 3, serial).
- Prefer clean no-ops over thin updates.

## Out of scope

- Litigation Tracker
- Merging to `main`
- `agent-sdk deploy` / service-account setup
- Laptop `run-weekly-monitor.sh` (emergency only)

## Optional later: managed Agent SDK hosting

If Gregory later has a Cursor **team with agent hosting** (and can deploy), see `agents/treatise-daily/README.md` → “Personal / team deploy (non-cloud-worker)”. Until then, this playbook is the daily path.
