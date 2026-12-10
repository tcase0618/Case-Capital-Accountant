# Accountant Daily Independent Audit — 2026-12-10 (run 62)

- Audit time: 2026-12-10 01:50–02:30 EST (America/New_York, UTC−5), Thursday. EDGAR business day; the 12-09 index is complete. Previous audit: 2026-12-09 (run 61).
- Repository: `main` @ `6b7d6f1`, unchanged since 2026-11-09 (`git ls-remote`). `Claude-Gpt-audit` @ `5c055cb` is also unchanged. Audit branch: `claude/charming-hopper-vkyszf`. The worktree was clean before this file was added.
- Deployed commit: UNVERIFIED. There is no SSH access, and the API does not expose its commit.
- Scope: **REPOSITORY + LIMITED LIVE**. Only bounded, unauthenticated GETs were made against the documented host: `/health`, `/api/reports/status` (3 samples over 85 s), `/api/operating-mode`, `/api/filings/recent?limit=3` and `/health/xyz`, plus a TLS probe. There was no SSH, DB, log or token access, and nothing was mutated.

## 1. Operational verdict

**DEGRADED (live-confirmed halt at the storage cap, day 49).** The DB-backed `/health` answers and the process is alive. However, the scheduler is storage-blocked, and there has been no research progress in the 19.4 days since the process started. Research-only readiness: **not ready**. Execution is prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`).

## 2. Live observations (sanitized)

| UTC | Endpoint | HTTP | Latency | Key fields |
|---|---|---|---|---|
| 06:51:25Z | `/health` | 200 | 0.086 s | `{"status":"ok"}` |
| 06:51:26Z | `/api/reports/status` | 200 | 0.066 s | running=true; started_at 2026-11-20T20:01:51Z; last_cycle_at null; processed_cycles 0; storage_blocked=true (`database_cap_reached`); reports_cached 2,134 / total_companies 4,473; pending/runnable/blocked 0/0/0; last_error null; all 8 roles standby |
| 06:52:06Z, 06:52:51Z | `/api/reports/status` | 200 | — | identical key fields |
| 06:51:26Z | `/api/filings/recent?limit=3` | 200 | 0.186 s | newest stored filing_date **2026-10-22** (accepted_at 2026-10-22T20:39:57Z) |
| 06:51:26Z | `/api/operating-mode` | 200 | 0.063 s | research_only, no handoff, no execution |
| 06:51:26Z | `/health/xyz` | 404 | 0.065 s | the LOW-013 fix is still in effect |
| 06:51Z | HTTPS `/health` | — | — | TLS failed (curl exit 35) |

Throughput: the net change in distinct-company report coverage was **0 over 85 s** (2,134 → 2,134), and there were 0 cycles since 11-20. This is a net coverage change, not a companies/minute rate.

## 3. Dashboard

| Item | Value | Status |
|---|---|---|
| Report coverage | 2,134 / 4,473 (47.7%, same snapshot), unchanged since 11-19 | CONFIRMED live |
| Filing freshness | Newest stored filing is 2026-10-22. **32 completed EDGAR business days have been missed** (10-23 → 12-09, excluding 11-11 and 11-26). | CONFIRMED live |
| Default discovery floor | **2026-11-11** (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` floor = end − 29 d; re-read). **11-10 left the window today**, so **13 halted business days (10-23 → 11-10)** are now outside it. 11-11 was an EDGAR holiday, so the next business day to drop out is 11-12, on 12-11. | CONFIRMED from source |
| DB/disk/WAL | not measured (no SSH) | UNVERIFIED |
| Backup/restore | none on the real topology | UNVERIFIED (HIGH-009) |
| CI | latest run #114 (12-09 audit branch, success); `main` last ran in #86 (11-09, success) | CONFIRMED |

## 4. New or regressed findings

None, because no code changed on `main`.

## 5. Prior findings — evidence updates

- CRIT-001: Open and CONFIRMED live, day 49. The default floor is now 11-11, and the 11-10 business day has dropped out.
- MED-010: re-confirmed live (served over HTTP only; TLS fails).
- MED-021: the remaining part was re-confirmed live (the queue shows 0/0/0 while storage-blocked).
- LOW-013: the fix is still observed live.
- Totals are unchanged: 48 items (Critical 1, High 9, Medium 22, Low 16). CONFIRMED 26, SUSPECTED 4, UNVERIFIED 0, RESOLVED 18.

## 6. Tests (isolated venv, offline; pytest run with `env -i`)

| Command | Result |
|---|---|
| `uv sync --locked --extra dev -p 3.11 --system-certs` | exit 0. The first attempt under `env -i` failed TLS through the sandbox proxy; this is an environment issue, not a repository failure. |
| `pytest -q -p no:cacheprovider` | exit 0; 0 failures; 1 warning (starlette TestClient deprecation) |
| `ruff check src tests` | exit 0 |
| `ruff check .` | 12 errors in alembic/ and scripts/ (11 auto-fixable); LOW-005 is unchanged |
| `python scripts/check_mypy_baseline.py` | exit 0; 236 existing errors, none new |

Not run: Docker build/compose (no daemon), Alembic on PostgreSQL 16, coverage tooling, a restore drill, and scoring recomputation on live rows.

## 7. Three highest-impact next actions

1. (Urgent ops) Decide on capacity, then run a capacity-safe catch-up with an explicit start date of 2026-10-23 (CRIT-001, HIGH-003). Thirteen halted business days are now outside the default window.
2. (Recovery) Set up backups and an isolated restore drill on the real systemd topology (HIGH-009) before the catch-up grows the database.
3. (Correctness) Fix the valuation basis (HIGH-002) before the catch-up repopulates reports.

## 8. Not checked / unproven

The deployed SHA, DB/WAL/disk sizes, scheduler logs, backup files and scoring on live rows all remain unverified because they need read-only SSH. Throughput is reported only as a net coverage change, and no restore has been tested on the production topology.
