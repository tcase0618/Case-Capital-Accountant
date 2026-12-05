# Accountant Daily Independent Audit — 2026-12-05 (run 57)

- Audit time: 2026-12-05 01:50–02:30 EST (America/New_York, UTC−5), Saturday. Not an EDGAR business day. Previous audit: 2026-12-04 (run 56).
- Repository: `main` @ `6b7d6f1` (unchanged since 2026-11-09; `git ls-remote`). `Claude-Gpt-audit` @ `5c055cb` unchanged. Audit branch: `claude/charming-hopper-sm3k0w`. Worktree clean before this file.
- Deployed commit: UNVERIFIED (no SSH; the API does not expose its commit).
- Scope: **REPOSITORY + LIMITED LIVE**. Runs 53–56 recorded "no Accountant host address". The host is documented in `docs/audits/2026-10-28-selective-promotion.md:58`. This run used only bounded unauthenticated GETs on it: `/health`, `/api/reports/status`, `/api/operating-mode`, `/api/filings/recent?limit=5`, `/health/xyz`, plus a TLS probe. No SSH, database, logs or token. Nothing was mutated. The heavy count endpoints (readiness, source-integrity, dashboard) and the endpoints that call Alpaca were deliberately not called.
- Tools: git, uv with `uv.lock`, Python 3.11, curl, GitHub Actions API (read), Notion.

## 1. Operational verdict

**DEGRADED (live-confirmed: halted at the storage cap).** The database is healthy, the process is alive and the scheduler is blocked. No research progress for 14.5 days of process uptime. Research-only readiness: **not ready**. Execution: prohibited by design (`/api/operating-mode`: `research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`).

## 2. Live observations (sanitized)

| UTC | Endpoint | HTTP | Latency | Key fields |
|---|---|---|---|---|
| 06:55:06Z | `/health` | 200 | 0.048 s | `{"status":"ok"}` (DB `SELECT 1`) |
| 06:55:06Z | `/api/reports/status` | 200 | 0.038 s | running=true; started_at 2026-11-20T20:01:51Z; last_cycle_at null; processed_cycles 0; storage_blocked=true (`database_cap_reached`); reports_cached 2,134 / total_companies 4,473; pending/runnable/blocked 0/0/0; last_error null; recent_errors []; all 8 workers `standby` with no ticker |
| 06:56:11Z | `/health`, `/api/reports/status` | 200 | 0.044 / 0.027 s | identical: reports_cached 2,134; processed_cycles 0 |
| 06:56:11Z | `/api/filings/recent?limit=5` | 200 | 0.19 s | newest stored filing_date **2026-10-22**, accepted_at 2026-10-22T20:39:57Z (ordered by filing_date desc, accepted_at desc, `app.py:960`) |
| 06:5xZ | `https://<host>/health` | — | — | TLS failed (curl exit 35) |
| 06:5xZ | `/health/xyz` | 404 | — | unknown health path no longer returns the SPA (LOW-013 live) |

Throughput: net change in distinct-company report coverage = **0 over 65 s** (2,134 → 2,134). No completion events exist (processed_cycles 0 since the 11-20 process start). This is labelled as net coverage change; no companies/minute rate can be computed.

## 3. Dashboard

| Item | Value | Status |
|---|---|---|
| Report coverage | 2,134 / 4,473 (47.7%, same `MACHINE.snapshot()` cohort) — unchanged from 11-19 live | CONFIRMED live |
| Throughput | net 0 over 65 s; 0 cycles since 2026-11-20T20:01:51Z | CONFIRMED live |
| Storage gate | `database_cap_reached` | CONFIRMED live |
| Filing freshness | newest stored filing 2026-10-22; 29 EDGAR business days missed (10-23 → 12-04, excl. 11-11, 11-26); halt day 44 | CONFIRMED live |
| Default discovery floor today | **2026-11-06** (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` floor = end − 29 d; re-read). **11-05 left the window today**; 10 halted business days (10-23 → 11-05) are now outside it | CONFIRMED from source |
| DB/disk/WAL size | not measured (no SSH/DB) | UNVERIFIED |
| Backup/restore | none on real topology | UNVERIFIED (HIGH-009) |
| CI | latest run #109 (12-04 audit-doc branch, success); `main` last run #86 (11-09) | CONFIRMED |

## 4. New or regressed findings

None new. No code changed on `main`.

## 5. Prior findings — live evidence updates

- CRIT-001: Open, CONFIRMED live. Storage gate blocked; 0 cycles in 14.5 days of uptime; newest stored filing 10-22. Previously "presumed".
- MED-010: Open, re-confirmed live. HTTP port 80 serves unauthenticated reads; TLS fails.
- MED-021: Partially addressed, remainder re-confirmed live. pending/runnable/blocked = 0/0/0 while every company is storage-blocked.
- MED-019: not re-observed (scheduler status file needs SSH).
- LOW-013: RESOLVED behaviour observed live (`/health/xyz` → 404).
- All other items: unchanged. Totals: 48 items (Critical 1, High 9, Medium 22, Low 16). Register: CONFIRMED 27, SUSPECTED 4, UNVERIFIED 0, RESOLVED 17.

## 6. Tests (isolated scratch copy, offline, `env -i`)

| Command | Result |
|---|---|
| `uv sync --locked --extra dev --python 3.11` | exit 0 |
| `ACCOUNTANT_ENV=test pytest -q --junitxml` | exit 0; junit 601 tests, 0 failures, 0 errors, 0 skipped (6.5 s); 1 warning (starlette TestClient deprecation) |
| `ruff check src tests` | exit 0 |
| `ruff check .` | 12 errors (alembic/, scripts/) — LOW-005 unchanged |
| `python scripts/check_mypy_baseline.py` | exit 0; 236 existing, none new |

Not run: Docker build/compose (no daemon), Alembic on PostgreSQL 16, coverage tooling, restore drill, scoring recomputation on live rows.

## 7. Three highest-impact next actions

1. (Urgent ops) Make a capacity decision, then run a capacity-safe catch-up with an explicit start of 2026-10-23 (CRIT-001, HIGH-003). The default window no longer covers 10-23 → 11-05.
2. (Recovery) Set up backups and run an isolated restore drill on the real systemd topology (HIGH-009) before any catch-up grows the database.
3. (Correctness) Fix the valuation basis (HIGH-002) before catch-up repopulates reports.

## 8. Not checked / unproven

Deployed SHA, DB/WAL/disk sizes, scheduler logs and status file, backup files, and scoring on live rows all need read-only SSH. Throughput is net-change only. No restore has ever been tested on the production topology.
