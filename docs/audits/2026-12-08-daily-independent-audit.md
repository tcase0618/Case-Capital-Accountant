# Accountant Daily Independent Audit — 2026-12-08 (run 60)

- Audit time: 2026-12-08 01:50–02:30 EST (America/New_York, UTC−5), Tuesday. EDGAR business day; the 12-07 index is complete. Previous audit: 2026-12-07 (run 59).
- Repository: `main` @ `6b7d6f1` (unchanged since 2026-11-09; `git ls-remote`). `Claude-Gpt-audit` @ `5c055cb` unchanged. Audit branch: `claude/charming-hopper-d72l1w`. Worktree clean before this file.
- Deployed commit: UNVERIFIED (no SSH; the API does not expose its commit).
- Scope: **REPOSITORY + LIMITED LIVE**. Bounded unauthenticated GETs only on the host documented in `docs/audits/2026-10-28-selective-promotion.md:58`: `/health`, `/api/reports/status` (three samples over 116 s), `/api/operating-mode`, `/api/filings/recent?limit=3`, `/health/xyz`, plus a TLS probe. No SSH, database, logs or token. Nothing was mutated. Heavy count endpoints and Alpaca-calling endpoints were not called.
- Tools: git, uv with `uv.lock`, Python 3.11, curl, GitHub Actions API (read), Notion.

## 1. Operational verdict

**DEGRADED (live-confirmed: halted at the storage cap).** DB-backed `/health` answers, the process is alive, and the scheduler is storage-blocked. There has been no research progress in 17.4 days of process uptime. Research-only readiness: **not ready**. Execution is prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`).

## 2. Live observations (sanitized)

| UTC | Endpoint | HTTP | Latency | Key fields |
|---|---|---|---|---|
| 06:51:12Z | `/health` | 200 | 0.049 s | `{"status":"ok"}` |
| 06:51:12Z | `/api/reports/status` | 200 | 0.033 s | running=true; started_at 2026-11-20T20:01:51Z; last_cycle_at null; processed_cycles 0; storage_blocked=true (`database_cap_reached`); reports_cached 2,134 / total_companies 4,473; pending/runnable/blocked 0/0/0; last_error null; recent_errors []; all 8 worker roles `standby` with no ticker |
| 06:52:02Z, 06:53:08Z | `/api/reports/status` | 200 | 0.030 s | identical in every field to the first sample |
| 06:51:12Z | `/api/filings/recent?limit=3` | 200 | 0.049 s | newest stored filing_date **2026-10-22**, accepted_at 2026-10-22T20:39:57Z |
| 06:51:12Z | `/api/operating-mode` | 200 | 0.033 s | research_only, no handoff, no execution |
| 06:51:12Z | `/health/xyz` | 404 | 0.029 s | LOW-013 fix still observed live |
| 06:51Z | `https://<host>/health` | — | — | TLS failed (curl exit 35) |

Throughput: net change in distinct-company report coverage = **0 over 116 s** (2,134 → 2,134). There were no completion events (0 cycles since the process started on 11-20). This is a net coverage change, not a companies/minute rate.

## 3. Dashboard

| Item | Value | Status |
|---|---|---|
| Report coverage | 2,134 / 4,473 (47.7%, same snapshot), unchanged since 11-19 | CONFIRMED live |
| Throughput | net 0 over 116 s; 0 cycles since 2026-11-20T20:01:51Z | CONFIRMED live |
| Storage gate | `database_cap_reached` | CONFIRMED live |
| Filing freshness | newest stored filing 2026-10-22; **30 completed EDGAR business days missed** (10-23 → 12-07, excluding 11-11 and 11-26); halt day 47 | CONFIRMED live |
| Default discovery floor today | **2026-11-09** (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` floor = end − 29 d; re-read). 11-09 is still inside today; it leaves on the 12-09 run, then one halted business day per weekday. **11 halted business days (10-23 → 11-06)** are already outside the window | CONFIRMED from source |
| DB/disk/WAL size | not measured (no SSH/DB) | UNVERIFIED |
| Backup/restore | none on the real topology | UNVERIFIED (HIGH-009) |
| CI | latest run #112 (12-07 audit-doc branch, success); `main` last run #86 (11-09, success) | CONFIRMED |

## 4. New or regressed findings

None. No code changed on `main`.

## 5. Prior findings — evidence updates

- CRIT-001: Open, CONFIRMED live, day 47. Gate blocked; 0 cycles in 17.4 days; newest filing 10-22; default window floor 11-09.
- MED-010: Open, re-confirmed live (HTTP only; TLS fails).
- MED-021: Partially addressed; remainder re-confirmed live (0/0/0 queue while storage-blocked).
- LOW-013: RESOLVED behaviour still observed live.
- **Register reconciliation (carried discrepancy closed):** item-level evidence shows 18 RESOLVED items, not 17: HIGH-001, HIGH-007, HIGH-008, MED-008, MED-009, MED-012, MED-017, MED-018, MED-019, LOW-001, LOW-003, LOW-006, LOW-009, LOW-010, LOW-011, LOW-012, LOW-013, LOW-016. HIGH-001 and MED-019 are RESOLVED at the repository level only; their deployment is UNVERIFIED and their header lines still read CONFIRMED/Open. Corrected totals: 48 items (Critical 1, High 9, Medium 22, Low 16); CONFIRMED 26, SUSPECTED 4, UNVERIFIED 0, RESOLVED 18. No finding's substance changed. This is a counting correction only.

## 6. Tests (isolated venv, offline, `env -i`)

| Command | Result |
|---|---|
| `uv sync --locked --extra dev -p 3.11` | exit 0 |
| `pytest -q -p no:cacheprovider` | exit 0; 0 failures; 1 warning (starlette TestClient deprecation) |
| `ruff check src tests` | exit 0 |
| `ruff check .` | errors in alembic/ and scripts/ (11 auto-fixable) — LOW-005 unchanged |
| `python scripts/check_mypy_baseline.py` | exit 0; 236 existing, none new |

Not run: Docker build/compose (no daemon), Alembic on PostgreSQL 16, coverage tooling, restore drill, and scoring recomputation on live rows.

## 7. Three highest-impact next actions

1. (Urgent ops) Make a capacity decision, then run a capacity-safe catch-up with an explicit start of 2026-10-23 (CRIT-001, HIGH-003). From tomorrow, another halted business day leaves the default window each weekday.
2. (Recovery) Set up backups and an isolated restore drill on the real systemd topology (HIGH-009) before catch-up grows the database.
3. (Correctness) Fix the valuation basis (HIGH-002) before catch-up repopulates reports.

## 8. Not checked / unproven

The deployed SHA, DB/WAL/disk sizes, scheduler logs and status file, backup files and scoring on live rows all need read-only SSH. Throughput is net change only. No restore has ever been tested on the production topology.
