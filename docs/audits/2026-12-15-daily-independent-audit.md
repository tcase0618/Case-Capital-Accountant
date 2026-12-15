# Accountant Daily Independent Audit — 2026-12-15 (run 67)

- Audit time: 2026-12-15 01:50–02:30 EST (America/New_York, UTC−5), Tuesday. The 12-14 (Monday) EDGAR daily index is now the last complete business-day index. Previous audit: 2026-12-14 (run 66, repository + limited live).
- Repository: `main` @ `6b7d6f1`, unchanged since 2026-11-09 (`git fetch`). Audit branch `claude/charming-hopper-l0yzcs` = `origin/main` before this file.
- Deployed commit: UNVERIFIED (no SSH; the API does not expose its commit).
- Scope: **REPOSITORY + LIMITED LIVE.** Bounded unauthenticated GETs only: `/health`, `/api/reports/status` ×3, `/api/operating-mode`, `/api/filings/recent?limit=3`, `/health/xyz`, HTTPS probe. No SSH, database, logs or token. Nothing was mutated.

## Verdict

**DEGRADED (live-confirmed halt, day 54).** Research-only readiness: **not ready**. Execution prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`, policy `ACCOUNTANT_OPERATING_MODE_V1`, observed 06:53:04Z).

## Dashboard

| Item | Prior (12-14 live) | Current (12-15 live) |
|---|---|---|
| `/health` | 200 | 200 (`{"status":"ok"}`, 06:51:29Z) — liveness only |
| Reports / universe | 2,134 / 4,473 | **2,134 / 4,473** (06:51:29Z, 06:52:14Z, 06:52:59Z; responses byte-identical) |
| Net coverage change | 0 over 95 s | **0 over 90 s**; no completion events → no companies/min rate |
| Scheduler | `processed_cycles=0`, `last_cycle_at=null` since 2026-11-20T20:01:51Z | unchanged; `last_action="storage gate blocked: database_cap_reached"` |
| Storage gate | `storage_blocked=true` (`database_cap_reached`) | unchanged |
| Queue pending/runnable/blocked | 0/0/0 | 0/0/0 (masked by storage block — MED-021) |
| Workers | 8/8 standby | 8/8 standby, `last_error=null` |
| Newest stored filing | 2026-10-22 (accepted 20:39:57Z) | **unchanged** |
| EDGAR business days missed | 34 | **35** (12-14 index now complete) |
| Default discovery floor | 11-15 | **11-16** (`discovery_state.py:16` `HISTORY_DAYS = 30`, `:109` `end − 29 d`). 15 halted business days (10-23 → 11-13) remain outside the default window; explicit start 2026-10-23 still required. |
| DB / disk / WAL | not measured | not measured (no SSH). Last host measurement 10-28: DB 14.91 GB vs 14 GiB cap. |
| HTTPS | exit 35 | exit 35 |
| `/health/xyz` | 404 | 404 |
| Backup / restore | none on the real topology | none evidenced |

## Tests (isolated, offline)

- `uv sync --locked --extra dev --system-certs` (Python 3.13): exit 0.
- `env -i … python -m pytest -q -p no:cacheprovider -rA`: exit 0, **601 passed**, 0 failed, 0 skipped, 1 warning (Starlette TestClient deprecation).
- `ruff check src tests`: clean.
- CI: latest run #119 (12-14 audit branch, success). `main` last ran in #86 (11-09).
- Not run: mypy baseline (code unchanged), `ruff check .`, Docker build, Alembic on PostgreSQL 16, coverage, restore.

## Findings

- New: none. Status changes: none.
- Evidence refreshed (live): ACC-CRIT-001 (day 54; reports frozen at 2,134; 35 business days missed; floor 11-16), ACC-MED-010 (HTTP only; HTTPS exit 35), ACC-MED-021 (0/0/0 queue while storage-blocked), ACC-LOW-013 (404).
- Totals unchanged: 48 items (Critical 1, High 9, Medium 22, Low 16); CONFIRMED 26, SUSPECTED 4, UNVERIFIED 0, RESOLVED 18.
- Full inventory: Notion task "Case Capital Accountant — Upgrade Backlog".

## Top actions

1. Operations (ACC-CRIT-001): capacity decision, then capacity-safe catch-up with an explicit start date of 2026-10-23.
2. Recovery (ACC-HIGH-009): repository-managed backup + isolated restore test on the real systemd topology before any archival.
3. Correctness (ACC-HIGH-002): fix the valuation basis before catch-up regenerates reports.

## Not verified

Deployed SHA, DB/WAL/disk sizes, logs, backup files, restore, Docker build, PG16 migrations, authenticated mutation behaviour in production.
