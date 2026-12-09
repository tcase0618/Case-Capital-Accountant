# Accountant Daily Independent Audit — 2026-12-09 (run 61)

- Audit time: 2026-12-09 01:50–02:20 EST (America/New_York, UTC−5), Wednesday. EDGAR business day; the 12-08 index is complete. Previous audit: 2026-12-08 (run 60).
- Repository: `main` @ `6b7d6f1` (unchanged since 2026-11-09; `git ls-remote`). `Claude-Gpt-audit` @ `5c055cb` unchanged. Audit branch: `claude/charming-hopper-blrh1j`. Worktree clean before this file.
- Deployed commit: UNVERIFIED (no SSH; the API does not expose its commit).
- Scope: **REPOSITORY + LIMITED LIVE**. Bounded unauthenticated GETs only on the documented host: `/health`, `/api/reports/status` (3 samples over 164 s), `/api/operating-mode`, `/api/filings/recent?limit=3`, `/health/xyz`, plus a TLS probe. No SSH, DB, logs or token. Nothing was mutated. Heavy count endpoints and Alpaca-calling endpoints were not called.
- Tools: git, uv with `uv.lock`, Python 3.11, curl, GitHub Actions API (read), Notion.

## 1. Operational verdict

**DEGRADED (live-confirmed halt at the storage cap).** The DB-backed `/health` answers and the process is alive, but the scheduler is storage-blocked. There has been no research progress in 18.4 days of process uptime. Research-only readiness: **not ready**. Execution is prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`).

## 2. Live observations (sanitized)

| UTC | Endpoint | HTTP | Latency | Key fields |
|---|---|---|---|---|
| 06:51:20Z | `/health` | 200 | 0.079 s | `{"status":"ok"}` |
| 06:51:21Z | `/api/reports/status` | 200 | 0.065 s | running=true; started_at 2026-11-20T20:01:51Z; last_cycle_at null; processed_cycles 0; storage_blocked=true (`database_cap_reached`); reports_cached 2,134 / total_companies 4,473; pending/runnable/blocked 0/0/0; last_error null; recent_errors []; all 8 roles `standby` with no ticker |
| 06:52:53Z, 06:54:05Z | `/api/reports/status` | 200 | — | identical in every sampled field |
| 06:51:20Z | `/api/filings/recent?limit=3` | 200 | 0.200 s | newest stored filing_date **2026-10-22**, accepted_at 2026-10-22T20:39:57Z |
| 06:51:20Z | `/api/operating-mode` | 200 | 0.067 s | research_only, no handoff, no execution |
| 06:51:21Z | `/health/xyz` | 404 | 0.062 s | LOW-013 fix still observed live |
| 06:51Z | `https://<host>/health` | — | — | TLS failed (curl exit 35, connection reset) |

Throughput: the net change in distinct-company report coverage was **0 over 164 s** (2,134 → 2,134). There were no completion events (0 cycles since 11-20). This is a net coverage change, not a companies/minute rate.

## 3. Dashboard

| Item | Value | Status |
|---|---|---|
| Report coverage | 2,134 / 4,473 (47.7%, same snapshot), unchanged since 11-19 | CONFIRMED live |
| Throughput | net 0 over 164 s; 0 cycles since 2026-11-20T20:01:51Z | CONFIRMED live |
| Storage gate | `database_cap_reached` | CONFIRMED live |
| Filing freshness | newest stored filing 2026-10-22; **31 completed EDGAR business days missed** (10-23 → 12-08, excluding 11-11 and 11-26); halt day 48 | CONFIRMED live |
| Default discovery floor today | **2026-11-10** (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` floor = end − 29 d; re-read). **11-09 left the window today.** **12 halted business days (10-23 → 11-09)** are now outside the default window, and one more leaves each weekday | CONFIRMED from source |
| DB/disk/WAL size | not measured (no SSH/DB). Last operator-recorded baseline: 14.9 GB DB, 28.8 GB free (`docs/audits/2026-10-28-selective-promotion.md:58-63`, not comparable as a growth series) | UNVERIFIED |
| Backup/restore | none on the real topology | UNVERIFIED (HIGH-009) |
| CI | latest run #113 (12-08 audit-doc branch, success); `main` last run #86 (11-09, success) | CONFIRMED |

## 4. New or regressed findings

None. No code changed on `main`.

## 5. Prior findings — evidence updates

- CRIT-001: Open, CONFIRMED live, day 48. Gate blocked; 0 cycles in 18.4 days; newest filing 10-22; the default window floor moved to 11-10, so the 11-09 business day has now dropped out.
- MED-010: Open, re-confirmed live (HTTP only; TLS fails).
- MED-021: Partially addressed; the remaining issue was re-confirmed live (0/0/0 queue while storage-blocked).
- LOW-013: RESOLVED behaviour still observed live.
- Totals unchanged: 48 items (Critical 1, High 9, Medium 22, Low 16); CONFIRMED 26, SUSPECTED 4, UNVERIFIED 0, RESOLVED 18.

## 6. Tests (isolated venv, offline, `env -i`)

| Command | Result |
|---|---|
| `uv sync --locked --extra dev -p 3.11` | exit 0 |
| `pytest -q -p no:cacheprovider` | exit 0; 0 failures; 1 warning (starlette TestClient deprecation) |
| `ruff check src tests` | exit 0 |
| `ruff check .` | 12 errors in alembic/ and scripts/ (11 auto-fixable). LOW-005 unchanged |
| `python scripts/check_mypy_baseline.py` | exit 0; 236 existing, none new |

Not run: Docker build/compose (no daemon), Alembic on PostgreSQL 16, coverage tooling, restore drill, scoring recomputation on live rows.

## 7. Three highest-impact next actions

1. (Urgent ops) Make a capacity decision, then run a capacity-safe catch-up with an explicit start of 2026-10-23 (CRIT-001, HIGH-003). As of today, 12 halted business days are outside the default window.
2. (Recovery) Set up backups and an isolated restore drill on the real systemd topology (HIGH-009) before catch-up grows the database.
3. (Correctness) Fix the valuation basis (HIGH-002) before catch-up repopulates reports.

## 8. Not checked / unproven

The deployed SHA, DB/WAL/disk sizes, scheduler logs and status file, backup files, and scoring on live rows all need read-only SSH. Throughput is a net change only. No restore has been tested on the production topology.
