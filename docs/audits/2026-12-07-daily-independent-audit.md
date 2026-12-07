# Accountant Daily Independent Audit — 2026-12-07 (run 59)

- Audit time: 2026-12-07 01:51–02:30 EST (America/New_York, UTC−5), Monday. EDGAR business day (index for 12-07 not yet published at audit time). Previous audit: 2026-12-06 (run 58).
- Repository: `main` @ `6b7d6f1` (unchanged since 2026-11-09; `git ls-remote`). `Claude-Gpt-audit` @ `5c055cb` unchanged. Audit branch: `claude/charming-hopper-37n373`. Worktree clean before this file.
- Deployed commit: UNVERIFIED (no SSH; the API does not expose its commit).
- Scope: **REPOSITORY + LIMITED LIVE**. Bounded unauthenticated GETs only, on the host documented in `docs/audits/2026-10-28-selective-promotion.md:58`: `/health`, `/api/reports/status` (three samples over 167 s), `/api/operating-mode`, `/api/filings/recent?limit=3`, `/health/xyz`, plus a TLS probe. No SSH, database, logs or token. Nothing was mutated. Heavy count endpoints and Alpaca-calling endpoints were deliberately not called.
- Tools: git, uv with `uv.lock`, Python 3.11, curl, GitHub Actions API (read), Notion.

## 1. Operational verdict

**DEGRADED (live-confirmed: halted at the storage cap).** DB-backed `/health` answers, the process is alive, the scheduler is storage-blocked. No research progress in 16.5 days of process uptime. Research-only readiness: **not ready**. Execution: prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`).

## 2. Live observations (sanitized)

| UTC | Endpoint | HTTP | Latency | Key fields |
|---|---|---|---|---|
| 06:51:59Z | `/health` | 200 | 0.082 s | `{"status":"ok"}` |
| 06:51:59Z | `/api/reports/status` | 200 | 0.061 s | running=true; started_at 2026-11-20T20:01:51Z; last_cycle_at null; processed_cycles 0; storage_blocked=true (`database_cap_reached`); reports_cached 2,134 / 4,473; pending/runnable/blocked 0/0/0; last_error null; all 8 worker roles `standby` |
| 06:54:02Z, 06:54:46Z | `/api/reports/status` | 200 | — | byte-identical to the first sample (excluding clock) |
| 06:52Z | `/api/filings/recent?limit=3` | 200 | 0.222 s | newest stored filing_date **2026-10-22**, accepted_at 2026-10-22T20:39:57Z |
| 06:52Z | `/api/operating-mode` | 200 | 0.065 s | research_only, no handoff, no execution |
| 06:52Z | `/health/xyz` | 404 | 0.063 s | LOW-013 fix still observed live |
| 06:52Z | `https://<host>/health` | — | — | TLS failed (curl exit 35) |

Throughput: net change in distinct-company report coverage = **0 over 167 s** (2,134 → 2,134). No completion events (0 cycles since the 11-20 process start). This is net coverage change, not a companies/minute rate.

## 3. Dashboard

| Item | Value | Status |
|---|---|---|
| Report coverage | 2,134 / 4,473 (47.7%, same snapshot), unchanged since 11-19 | CONFIRMED live |
| Throughput | net 0 over 167 s; 0 cycles since 2026-11-20T20:01:51Z | CONFIRMED live |
| Storage gate | `database_cap_reached` | CONFIRMED live |
| Filing freshness | newest stored filing 2026-10-22; 29 completed EDGAR business days missed (10-23 → 12-04, excl. 11-11, 11-26); 12-07 becomes the 30th once published; halt day 46 | CONFIRMED live |
| Default discovery floor today | **2026-11-08** (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` floor = end − 29 d; re-read). Sunday floor, so no new loss today; **11 halted business days (10-23 → 11-06)** remain outside the window; 11-09 leaves on the 12-09 run | CONFIRMED from source |
| DB/disk/WAL size | not measured (no SSH/DB) | UNVERIFIED |
| Backup/restore | none on the real topology | UNVERIFIED (HIGH-009) |
| CI | latest run #111 (12-06 audit-doc branch, success); `main` last run #86 (11-09, success) | CONFIRMED |

## 4. New or regressed findings

None. No code changed on `main`.

## 5. Prior findings — evidence updates

- CRIT-001: Open, CONFIRMED live, day 46. Gate blocked; 0 cycles in 16.5 days; newest filing 10-22; default window floor 11-08.
- MED-010: Open, re-confirmed live (HTTP only; TLS fails).
- MED-021: Partially addressed; remainder re-confirmed live (0/0/0 queue while storage-blocked).
- LOW-013: RESOLVED behaviour still observed live.
- All other items unchanged. Totals: 48 items (Critical 1, High 9, Medium 22, Low 16). Register: CONFIRMED 27, SUSPECTED 4, UNVERIFIED 0, RESOLVED 17.

## 6. Tests (isolated venv, offline, `env -i`)

| Command | Result |
|---|---|
| `uv sync --locked --extra dev -p 3.11` | exit 0 |
| `pytest -q --junitxml` | exit 0; junit 601 tests, 0 failures, 0 errors, 0 skipped (11.5 s); 1 warning (starlette TestClient deprecation) |
| `ruff check src tests` | exit 0 |
| `ruff check .` | 12 errors (alembic/, scripts/) — LOW-005 unchanged |
| `python scripts/check_mypy_baseline.py` | exit 0; 236 existing, none new |

Not run: Docker build/compose (no daemon), Alembic on PostgreSQL 16, coverage tooling, restore drill, scoring recomputation on live rows.

## 7. Three highest-impact next actions

1. (Urgent ops) Capacity decision, then capacity-safe catch-up with an explicit start of 2026-10-23 (CRIT-001, HIGH-003). Each weekday another halted business day leaves the default window.
2. (Recovery) Backups and an isolated restore drill on the real systemd topology (HIGH-009) before catch-up grows the database.
3. (Correctness) Fix the valuation basis (HIGH-002) before catch-up repopulates reports.

## 8. Not checked / unproven

Deployed SHA, DB/WAL/disk sizes, scheduler logs and status file, backup files and scoring on live rows all need read-only SSH. Throughput is net change only. No restore has ever been tested on the production topology.
