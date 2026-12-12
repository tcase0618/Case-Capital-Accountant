# Accountant Daily Independent Audit — 2026-12-12 (run 64)

- Audit time: 2026-12-12 01:50–02:30 EST (America/New_York, UTC−5), Saturday. The 12-11 EDGAR index is complete. EDGAR does not publish on weekends. Previous audit: 2026-12-11 (run 63).
- Repository: `main` @ `6b7d6f1`, unchanged since 2026-11-09 (`git fetch`; the audit branch was identical to `origin/main` before this file was added). `Claude-Gpt-audit` @ `5c055cb` is unchanged.
- Deployed commit: UNVERIFIED (no SSH, and the API does not expose its commit).
- Scope: REPOSITORY + LIMITED LIVE. Only bounded unauthenticated GETs against the documented Accountant host: `/health`, `/api/reports/status` ×3, `/api/operating-mode`, `/api/filings/recent?limit=3`, `/health/xyz`, plus an HTTPS probe. No SSH, database, logs or token. Nothing was mutated.

## Verdict

**DEGRADED (live-confirmed halt, day 51).** Research-only readiness: **not ready**. Execution is prohibited by design (`research_only=true`, `execution_allowed=false`, `terminal_handoff_allowed=false`).

## Dashboard

| Item | Prior (12-11) | Current (12-12) |
|---|---|---|
| Reports / universe | 2,134 / 4,473 | 2,134 / 4,473; `running=true`; `recent_errors=[]` (samples 06:52:52Z, 06:53:17Z, 06:54:28Z; 96 s span) |
| Net coverage change | 0 over 131 s | 0 over 96 s. No completion events, so no companies/minute rate |
| Scheduler | `processed_cycles=0`, `last_cycle_at=null` since 2026-11-20T20:01:51Z | unchanged |
| Storage gate | `storage_blocked=true`, `database_cap_reached` | unchanged (`last_action`: "storage gate blocked: database_cap_reached"; `last_error=null`) |
| Pending / runnable / blocked | 0 / 0 / 0 (MED-021) | 0 / 0 / 0 |
| Newest stored filing | 2026-10-22 (accepted 20:39:57Z) | 2026-10-22 (BAC 424B2, accession 0001918704-26-032386) |
| EDGAR business days missed | 33 | **34** (10-23 → 12-11, excluding 11-11 and 11-26) |
| Default discovery floor | 11-12 | **11-13** (`src/accountant/sec/discovery_state.py:16` `HISTORY_DAYS = 30`; `:109` `end − 29 days`). **11-12 left the window today**, so **14 halted business days (10-23 → 11-12)** are now outside it. Catch-up still needs an explicit start date of 2026-10-23. |
| DB / disk / WAL | not measured | not measured (no SSH) |
| HTTPS | fails (curl exit 35) | fails (curl exit 28, timeout) |
| `/health/xyz` | 404 | 404 `application/json` |
| Backup / restore evidence | none on the real topology | none |

## Tests (isolated, offline)

- `uv sync --locked --extra dev --system-certs` into a scratch venv (Python 3.13): exit 0.
- `env -i … pytest -q -p no:cacheprovider`: exit 0. 601 passed (counted from progress output), 0 failed, 1 warning (Starlette TestClient deprecation).
- `ruff check src tests`: clean. (`ruff check .` was 12 errors in the prior run; LOW-005, not re-run.)
- `scripts/check_mypy_baseline.py`: exit 0, with 236 existing errors and none new.
- CI: the latest run is #116 (12-11 audit branch, success). `main` last ran in #86 (11-09).
- Not run: Docker, Alembic on PostgreSQL 16, coverage tooling, restore.

## Findings

- New: none. Status changes: none. Totals are unchanged: 48 items (Critical 1, High 9, Medium 22, Low 16); CONFIRMED 26, SUSPECTED 4, UNVERIFIED 0, RESOLVED 18.
- Evidence refreshed: ACC-CRIT-001 (day 51; 34 business days missed; floor 11-13; 14 halted days now outside the default window), ACC-MED-010 (HTTP only; HTTPS timeout), ACC-MED-021 (0/0/0 queue while storage-blocked), ACC-LOW-013 (404 is still served).
- All other items are unchanged at the same commit. The full inventory is in the Notion task "Case Capital Accountant — Upgrade Backlog".

## Top actions

1. Operations: make a capacity decision for ACC-CRIT-001 (grow the volume, or archive only after a verified off-host backup and restore). Then run a capacity-safe catch-up with an explicit start date of 2026-10-23. Each further day moves one more business day out of the default window.
2. Recovery (ACC-HIGH-009/HIGH-008): add repository-managed backup and restore for the real systemd topology, before any archival.
3. Correctness: fix the ACC-HIGH-002 valuation basis before catch-up regenerates about 2,300 reports.

## Not verified

Deployed SHA, DB/WAL/disk sizes, logs, backup files, restore, the Docker build, migrations on PostgreSQL 16, and authenticated mutation behaviour in production.
