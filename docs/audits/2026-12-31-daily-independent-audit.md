# Case Capital Accountant — Daily Independent Audit 2026-12-31 (run 83)

- **Audit time:** 2026-12-31 01:50–02:20 EST (America/New_York, UTC−5), Thursday. EDGAR business day. Tomorrow (2027-01-01) is an EDGAR and NYSE holiday (`edgar_calendar._filing_day(2027-01-01)` = False; `nyse_calendar.py:16` lists 01-01 for 2027). Previous audit: 12-30 (run 82).
- **Repository:** `main` @ `6b7d6f1`, unchanged since 11-09 (`git ls-remote`). `Claude-Gpt-audit` @ `5c055cb`, unchanged. Worktree clean. Audit branch `claude/charming-hopper-6gd5tv`.
- **Deployed commit:** UNVERIFIED. There is no SSH access and the API does not expose its commit.
- **Scope:** REPOSITORY-ONLY (tenth day running). No Accountant production base URL is recorded for this routine. On the Trading Terminal host, `/accountant/health` again returns that host's SPA HTML (200, text/html, 06:53Z), not Accountant JSON. One bounded SEC request today succeeded: `daily-index/2026/QTR4/master.20261230.idx` returned HTTP 200 (348,724 B) at 06:54:57Z, so the 12-30 index is published. Nothing was mutated.

## Verdict: DEGRADED (presumed; live UNVERIFIED for a tenth day)

The last live confirmation was 12-21 06:55Z: storage-blocked (`database_cap_reached`), processed_cycles=0, reports 2,134/4,473, newest filing 2026-10-22. No commit touches the cap. Research-only readiness: **not ready**. Execution is prohibited by design.

## Dashboard

| Metric | Value |
|---|---|
| Report coverage | 2,134 / 4,473 (last live 12-21; not re-observed) |
| Throughput | not measurable (no live samples) |
| Halt | presumed day 70 |
| Published EDGAR business days presumed missed | 46 (10-23 → 12-30; 12-30 index confirmed published 06:54:57Z), counted with `discovery_state._filing_day` |
| Default catch-up floor | 2026-12-02 (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` floor) |
| Halted business days outside the window | 26 (10-23 → 12-01). Wed 12-02 leaves the window on 2027-01-01, a holiday, so the count stays 26 until Wed 12-02 drops out on 01-01 and Thu 12-03 on 01-02 (calendar-day window). Catch-up needs an explicit start of 2026-10-23. |
| DB/disk/WAL | UNVERIFIED (no access) |
| Backup/restore evidence | none on the systemd deployment (HIGH-008/009, MED-005) |
| CI | latest run #136 (12-30 audit branch, 7c590e5) success; `main` last ran 11-09 |

## Findings

- **New:** none. **Status changed:** none.
- **Evidence updated:** ACC-CRIT-001 (floor 12-02; 46 business days presumed missed; 26 outside the default window; SEC 12-30 index confirmed published).
- **Holiday check:** `nyse_calendar.py` and `edgar_calendar.py` cover 2027, so there is no year-rollover gap (checked because tomorrow is 01-01).
- **Not re-observed live (tenth day):** CRIT-001, MED-010, MED-021, LOW-013.
- **Totals:** 48 items (Critical 1, High 9, Medium 22, Low 16). CONFIRMED 27, SUSPECTED 4, UNVERIFIED 0, RESOLVED 17.

## Tests (main 6b7d6f1)

- `uv sync --locked --extra dev`, then `env -i PATH=… HOME=… .venv/bin/pytest -p no:cacheprovider`: exit 0, **601 passed**, 0 failed, 0 skipped, 1 warning (Starlette TestClient httpx deprecation).
- `ruff check src tests`: all checks passed.
- Not run: Docker compose and image validation (Docker unavailable here), restore drill, live storage-gate concurrency.

## Top actions

1. Operator: raise or relieve the storage cap through an authorized path, then run catch-up with an explicit start of 2026-10-23. The default 30-day window no longer covers 26 halted days.
2. Fix HIGH-002 (valuation/EPS period mixing) before the bulk catch-up, so new reports do not inherit it.
3. Record a read-only monitoring path (base URL plus SSH or metrics) so live status can be verified again. Add a systemd backup unit with an isolated restore test (HIGH-008/009).
