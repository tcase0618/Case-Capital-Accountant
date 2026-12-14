# Accountant Daily Independent Audit — 2026-12-14 (run 66)

- Audit time: 2026-12-14 01:50–02:20 EST (America/New_York, UTC−5), Monday. The 12-14 EDGAR index is not yet published; the 12-11 index (Friday) is the last complete business-day index. Previous audit: 2026-12-13 (run 65, repository-only).
- Repository: `main` @ `6b7d6f1`, unchanged since 2026-11-09 (`git fetch`). Audit branch `claude/charming-hopper-4spxxp` = `origin/main` before this file.
- Deployed commit: UNVERIFIED (no SSH; the API does not expose its commit).
- Scope: **REPOSITORY + LIMITED LIVE.** Live access restored: the production host is documented in prior audit records (`docs/audits/2026-10-28-selective-promotion.md` on audit branches; not on `main`). Bounded unauthenticated GETs only: `/health`, `/api/reports/status` ×3, `/api/operating-mode`, `/api/filings/recent?limit=3`, `/health/xyz`, HTTPS probe. No SSH, database, logs or token. Nothing was mutated.

## Verdict

**DEGRADED (live-confirmed halt, day 53).** Research-only readiness: **not ready**. Execution prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`, policy `ACCOUNTANT_OPERATING_MODE_V1`, observed 06:51:28Z).

## Dashboard

| Item | Prior (12-12 live / 12-13 repo-only) | Current (12-14 live) |
|---|---|---|
| `/health` | 200 | 200 (`{"status":"ok"}`, 87 ms) — liveness only |
| Reports / universe | 2,134 / 4,473 | **2,134 / 4,473** (06:51:28Z, 06:52:09Z, 06:53:03Z) |
| Net coverage change | 0 over 96 s | **0 over 95 s**; no completion events → no companies/min rate |
| Scheduler | `processed_cycles=0`, `last_cycle_at=null` since 2026-11-20T20:01:51Z | unchanged |
| Storage gate | `storage_blocked=true` (`database_cap_reached`) | unchanged |
| Queue pending/runnable/blocked | 0/0/0 | 0/0/0 (masked by storage block — MED-021) |
| Workers | 8/8 standby | 8/8 standby, `last_error=null`, `recent_errors=[]` |
| Newest stored filing | 2026-10-22 (accepted 20:39:57Z) | **unchanged** |
| EDGAR business days missed | 34 | **34** complete (12-14 index not yet published) |
| Default discovery floor | 11-14 | **11-15** (`discovery_state.py:15` `HISTORY_DAYS = 30`, `:109` `end − 29 d`). 15 halted business days (10-23 → 11-13) remain outside the default window. |
| DB / disk / WAL | not measured | not measured (no SSH). Last host measurement 10-28: DB 14.91 GB vs 14 GiB cap. |
| HTTPS | exit 28 (12-12) | **exit 35** (TLS handshake failure) |
| `/health/xyz` | 404 | 404 |
| Backup / restore | none on the real topology | none |

## Tests (isolated, offline)

- `uv sync --locked --extra dev --system-certs` (Python 3.13): exit 0.
- `env -i … python -m pytest -q -p no:cacheprovider`: exit 0, **601 passed**, 0 failed, 0 skipped (counted from progress output), 1 warning (Starlette TestClient deprecation).
- `ruff check src tests`: clean.
- CI: latest run #118 (12-13 audit branch, success). `main` last ran in #86 (11-09).
- Not run: mypy baseline (code unchanged since run 65, exit 0 with 236 existing errors), `ruff check .`, Docker build, Alembic on PostgreSQL 16, coverage, restore.

## Findings

- New: none. Status changes: none.
- Evidence refreshed (live): ACC-CRIT-001 (day 53; reports frozen at 2,134; floor 11-15), ACC-MED-010 (HTTP only; HTTPS now exit 35), ACC-MED-021 (0/0/0 queue while storage-blocked), ACC-LOW-013 (404).
- Totals unchanged: 48 items (Critical 1, High 9, Medium 22, Low 16); CONFIRMED 26, SUSPECTED 4, UNVERIFIED 0, RESOLVED 18.
- Full inventory: Notion task "Case Capital Accountant — Upgrade Backlog".

## Top actions

1. Operations (ACC-CRIT-001): capacity decision, then capacity-safe catch-up with an explicit start date of 2026-10-23.
2. Recovery (ACC-HIGH-009): repository-managed backup + isolated restore test on the real systemd topology before any archival.
3. Correctness (ACC-HIGH-002): fix the valuation basis before catch-up regenerates reports.

## Not verified

Deployed SHA, DB/WAL/disk sizes, logs, backup files, restore, Docker build, PG16 migrations, authenticated mutation behaviour in production. Recording the production host on `main` (or in the routine) would stop the live/repo-only alternation seen on 12-13.
