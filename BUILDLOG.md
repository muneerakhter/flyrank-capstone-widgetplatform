# Build Log (AI Usage)

This log records where AI helped, where it was wrong or needed correction, and what changed. Honesty is graded, perfection is not.

## Phase 1 — Setup and health route

**Date:** 2026-12-26

**Where AI helped:**
- Checked drive space (`C:` had 2.84 GB free, `D:` had 62.74 GB free), installed tools (Python 3.13.14, Git 2.52.0 on `D:`), and found `D:\DESIGN.md` and `D:\flyrank-capstone-widget-platform`.
- Copied `D:\DESIGN.md` into the repo and updated it for the actual stack: SQLite instead of PostgreSQL, no Docker Compose, and console email logging.
- Also noticed `D:\DESIGN.md` described API-key auth only, while Phase 3 asks for login; updated `DESIGN.md` to include `POST /auth/login` and tenant `email`/`password_hash` fields.
- Created the layered skeleton (`app/routes/`, `app/services/`, `app/repositories/`), `app/config.py`, `app/main.py`, `GET /health`, `tests/test_health.py`, `.gitignore` (ignoring `.env`, `.venv/`, `data/`, `*.db`, `*.pdf`), `.env.example`, `requirements.txt`, and `LICENSE`.
- Created the virtual environment on `D:` (`D:\flyrank-capstone-widget-platform\.venv`) and set `PIP_CACHE_DIR`, `TEMP`, and `TMP` to folders on `D:` (`D:\pip_cache`, `D:\pip_tmp`) before running `pip install`.

**Mistakes / issues found:**
- `D:\flyrank-capstone-widget-platform` was not yet a git repository and contained an unrelated Node.js file (`setup.js.js`). Left `setup.js.js` untouched and did not run or commit it so the user can decide whether to remove it.
- No Docker files existed in the repo, so none needed editing.
- `C:\Users\Asus\AppData\Local\Temp` was still the default `TEMP`/`TMP` in Windows, so we explicitly redirected `PIP_CACHE_DIR`, `TEMP`, and `TMP` to `D:` for installing packages.

**What changed after review:**
- Verified `pip cache dir` printed `d:\pip_cache` during install.
- Ran `pytest -v`: `1 passed, 1 warning in 1.05s` (`tests/test_health.py::test_health_check_returns_ok`). The warning is `StarletteDeprecationWarning` about using `httpx` with `starlette.testclient`.
- Pending user review of Phase 1 before starting Phase 2.

## Phase 2 — Database models and migrations

**Date:** 2026-12-26

**Where AI helped:**
- Added `app/db.py` with SQLAlchemy 2.x engine/session setup, automatic creation of the SQLite parent directory, and a connect listener enabling `PRAGMA foreign_keys=ON` (SQLite leaves foreign key checks off by default).
- Added `app/models.py` defining `Tenant`, `Widget`, `Submission`, and `Job` with UUID string IDs, JSON fields, required indexes (`ix_tenants_email`, `ix_widgets_tenant_id`, `ix_submissions_tenant_widget_created`, `ix_jobs_status_next_run`, `ix_jobs_submission_id`), and unique constraints (`email`, `api_key_hash`, `(widget_id, idempotency_key)`).
- Configured Alembic (`alembic.ini`, `alembic/env.py`, `alembic/script.py.mako`) with `render_as_batch=True` for SQLite compatibility and created migration `alembic/versions/0001_initial_schema.py`.
- Added `tests/test_migrations.py` to test upgrade/downgrade round-trip, index presence, unique constraints (including multiple `NULL` idempotency keys), and SQLite foreign key enforcement.

**Mistakes / issues found:**
- First `alembic.ini` omitted `path_separator = os`, which triggered 3 Alembic deprecation warnings during the first test run (`3 passed, 4 warnings`).
- Fixed by adding `path_separator = os` in `alembic.ini` and re-running pytest (`3 passed, 1 warning`, leaving only the existing Starlette `httpx` warning).

**What changed after review:**
- Ran `alembic upgrade head` and `alembic current`: local DB at `data/widget_platform.db` is at `0001_initial_schema (head)`.
- Re-ran `pytest -v --basetemp=D:\pip_tmp\pytest_phase2`: `3 passed, 1 warning in 2.34s`.
- Pending user review of Phase 2 before starting Phase 3.

## Phase 3 — Login, widget CRUD and tenant isolation

**Date:** 2026-12-26

**Where AI helped:**
- Added `app/security.py` using only Python stdlib (`hashlib.scrypt` with random salt for passwords, SHA-256 hex digest for API keys, HMAC-SHA256 signed bearer tokens with expiry, and `hmac.compare_digest` for constant-time comparison). No extra packages were installed.
- Added `app/schemas.py` with Pydantic v2 validation for register, login, widget create/update, and snippet responses. Used a simple regex validator for email instead of installing `pydantic[email]`.
- Added `app/repositories/tenant_repo.py` and `app/repositories/widget_repo.py` where every owner query filters by `tenant_id`.
- Added `app/services/auth_service.py`, `app/services/widget_service.py`, `app/deps.py`, `app/routes/auth.py` (`POST /auth/register`, `POST /auth/login`), and `app/routes/widgets.py` (authenticated CRUD + `GET /widgets/{id}/snippet`), accepting either `Authorization: Bearer <token>` or `X-API-Key`.
- Added `tests/conftest.py` (per-test Alembic-migrated temp SQLite DB on `D:`) and `tests/test_auth_and_widgets.py` verifying hashing, auth rejection, CRUD, snippet generation, validation, and cross-tenant isolation (`404` on another tenant's widget).

**Mistakes / issues found:**
- None during the Phase 3 run (`8 passed, 1 warning in 1.63s`). Note: the `auth_secret` default in `app/config.py` is only for local development — real deployments must set `AUTH_SECRET` in `.env`.
- `POST /auth/register` was added alongside `POST /auth/login` so tenants can be created cleanly before login (this should be noted in `DESIGN.md`/`README.md` during Phase 8).

**What changed after review:**
- Ran `pytest -v --basetemp=D:\pip_tmp\pytest_phase3`: `8 passed, 1 warning in 1.63s`.
- Pending user review of Phase 3 before starting Phase 4.

## Phase 4 — Public submissions (CORS, validation, size limit, rate limit, honeypot, idempotency)

**Date:** 2026-12-26

**Where AI helped:**
- Added `CORSMiddleware` in `app/main.py` allowing any origin without cookies (`allow_origins=["*"]`, `allow_credentials=False`, `allow_methods=["GET", "POST", "OPTIONS"]`, `allow_headers=["Content-Type", "Idempotency-Key"]`) so public cross-origin calls and `OPTIONS` preflights work cleanly (including CORS headers on `4xx` error responses).
- Added `app/services/rate_limiter.py` implementing a thread-safe in-memory token bucket limiter per IP and per widget, with an injectable clock for deterministic tests (no flaky `sleep` calls).
- Added `app/repositories/submission_repo.py` and `app/services/submission_service.py` to validate fields strictly against `widget.fields` (rejecting missing required fields, bad emails, booleans as numbers, and unexpected extra fields with `422`), drop honeypot hits silently (returning a normal `201` without saving), and deduplicate retries using `(widget_id, idempotency_key)`.
- Added `app/routes/submissions.py` (`POST /submissions`) reading the body with a bounded stream limit of 10 KB (`413` before buffering oversized payloads) and returning clean `400` JSON errors on malformed JSON/UTF-8 or non-object bodies (never `500`).
- Added `tests/test_submissions.py` testing CORS preflight, valid save, `413` oversized body, `400` malformed JSON/UTF-8, `404` unknown widget, `422` field validation, honeypot drop, header/body idempotency, and `429` burst + recovery.

**Mistakes / issues found:**
- None during the Phase 4 test run (`14 passed, 1 warning in 3.49s`).
- Design note worth remembering: `rate_limit_ip_capacity` / `rate_limit_widget_capacity` are kept in memory, so they reset on server restart and apply to one process only (already documented in `DESIGN.md`).

**What changed after review:**
- Ran `pytest -v --basetemp=D:\pip_tmp\pytest_phase4`: `14 passed, 1 warning in 3.49s`.
- Pending user review of Phase 4 before starting Phase 5.

## Phase 5 — Geo lookup fallback and background email job

**Date:** 2026-12-26

**Where AI helped:**
- Added `app/services/geo_service.py` implementing a fallback chain (`ip-api.com` → `ipapi.co` → degrade to `None, None`) with configurable modes (`live`, `mock`, `down`) and short timeouts. Live mode skips loopback/private IPs cleanly using stdlib `ipaddress`.
- Added `app/repositories/job_repo.py` and updated `app/repositories/submission_repo.py` (`create_with_email_job`) so each valid submission and its confirmation email `Job` commit atomically in one database transaction.
- Added `app/services/email_service.py` (console email logger, `fail_test` mode, 1 initial attempt + 3 retries with delays of 5s/20s/60s, and `ALERT:` error logging when exhausted) and `app/worker.py` (`python -m app.worker --once`) to process due retries.
- Wired `geo_service` (called *before* DB writes so slow networks don't hold SQLite locks) and FastAPI `BackgroundTasks` (opening its own DB session) into `app/routes/submissions.py` and `app/main.py`.
- Added `tests/test_geo_and_jobs.py` testing provider A, fallback A down → B answers, both down, live loopback skip, background success, email failure leaving submission saved (`201`) + full retry cycle ending in `ALERT:`, and verifying honeypot/idempotency create no extra jobs.

**Mistakes / issues found:**
- First Phase 5 test run failed 2 tests (`test_email_job_succeeds_in_background` and `test_failing_email_does_not_break_submission_and_retries_with_alert`): every database assertion passed, but `caplog.text` was empty.
- Root cause: `fileConfig(config.config_file_name)` in `alembic/env.py` defaulted to `disable_existing_loggers=True`, which silently silenced `app.services.email_service` and `app.services.geo_service` loggers whenever Alembic ran in-process.
- Fixed by passing `disable_existing_loggers=False` in `alembic/env.py`, then re-ran pytest.

**What changed after review:**
- Ran `pytest -v --basetemp=D:\pip_tmp\pytest_phase5`: `21 passed, 1 warning in 5.72s`.
- Pending user review of Phase 5 before starting Phase 6.

## Phase 6 — Embed script, cached config and second-origin test page

**Date:** 2026-12-26

**Where AI helped:**
- Added `widget_bundle_version = "v1"` in `app/config.py` so bumping the version produces a new cache-busted bundle URL (`/static/widget.v2.js`).
- Added `app/routes/delivery.py` serving:
  - `GET /widgets/{id}/config` — minimal public config (no `tenant_id`), `Cache-Control: public, max-age=60`, `ETag` with `304 Not Modified` support, and CORS headers.
  - `GET /widget.js?id={id}` — tiny loader with `Cache-Control: public, max-age=300` and `json.dumps` escaping for widget ID and API base URL.
  - `GET /static/widget.{version}.js` — versioned JS bundle with `Cache-Control: public, max-age=31536000, immutable` and strict alphanumeric version validation to block path traversal.
- Added `app/static/widget.v1.js` (plain JS, no framework, builds DOM safely with `createElement`/`textContent` to avoid XSS, includes hidden `website` honeypot field, sends `Idempotency-Key` header on submit).
- Added `test_site/index.html` to be served from a second origin (`python -m http.server 5500 --directory test_site`).
- Added `tests/test_delivery.py` and verified JS syntax with `node --check`.

**Mistakes / issues found:**
- First version of the escaping test in `tests/test_delivery.py` used a loose `or` assertion; tightened it to check the exact JSON-escaped literal. First tightened attempt over-escaped `'` as `\'` inside double quotes and failed; corrected to match actual `json.dumps` output (`"test\"';alert(1)//"`).

**What changed after review:**
- Ran full suite `pytest -v --basetemp=D:\pip_tmp\pytest_phase6`: `24 passed, 1 warning in 5.76s` (then re-ran `tests/test_delivery.py` after tightening the escape test: `3 passed, 1 warning in 0.52s`).
- Verified `node --check app\static\widget.v1.js`: syntax OK.
- Pending user review of Phase 6 before starting Phase 7.

## Phase 7 — Dashboard stats

**Date:** 2026-12-26

**Where AI helped:**
- Added dashboard response schemas in `app/schemas.py` (`DashboardSubmissionsResponse`, `DashboardStatsResponse`, `DailyCount`, `WidgetCount`, `CountryCount`).
- Added `app/repositories/dashboard_repo.py` with every query scoped to `tenant_id`, including:
  - paginated submission list with optional `widget_id` filter
  - total count, daily count (`func.date`), per-widget count (`outerjoin` so widgets with 0 submissions still show up), and per-country count (`coalesce(country, "Unknown")`).
- Added `app/services/dashboard_service.py` and `app/routes/dashboard.py` (`GET /dashboard/submissions`, `GET /dashboard/stats`), both protected by `get_current_tenant`.
- Added `tests/test_dashboard.py` verifying `401` without auth, accurate stats/pagination/filtering, zero-submission widgets, `Unknown` country grouping, and cross-tenant isolation (Tenant B cannot view Tenant A's submissions even by passing Tenant A's `widget_id`).

**Mistakes / issues found:**
- None during the Phase 7 run (`26 passed, 1 warning in 6.38s`).

**What changed after review:**
- Ran `pytest -v --basetemp=D:\pip_tmp\pytest_phase7`: `26 passed, 1 warning in 6.38s`.
- Pending user review of Phase 7 before starting Phase 8.

## Phase 8 — Tests, seed script, README, capstone.yaml, EVIDENCE.md, and final checks

**Date:** 2026-12-26

**Where AI helped:**
- Added `app/seed.py` (idempotent demo seed with 2 tenants, 3 widgets, 4 sample submissions, and 4 completed jobs) and `tests/test_seed.py`.
- Updated `DESIGN.md` (added `POST /auth/register` to the route table to match Phase 3 code) and `.env.example` (listed every setting from `app/config.py`).
- Added `capstone.yaml`, `README.md` (ASCII architecture diagram, Windows setup without Docker, API reference, honest limitations), and `EVIDENCE.md` (real pasted output for every PDF Section 6 checkbox, Probes 1-6, and shared requirements).
- Ran `alembic upgrade head`, ran `python -m app.seed` twice (`4` added, then `0` added), and ran the full pytest suite (`27 passed, 1 warning in 6.79s`).
- Verified live HTTP delivery and all acceptance probes against `uvicorn` on port `8000` and `http.server` on port `5500` using temporary copies of the seeded DB on `D:`.
- Opened `http://127.0.0.1:5500/?id=11111111-1111-1111-1111-111111111101` in a real browser, submitted `browser-proof@example.com`, confirmed the green success message with no console errors, and verified the row landed in `GET /dashboard/submissions` with geo fallback `('Pakistan', 'Karachi')`.

**Mistakes / issues found:**
- First live Probe 3 script sent 10 sequential `httpx.post(...)` requests without a keep-alive client; each took >0.5s, so `RATE_LIMIT_IP_REFILL_PER_SEC=2.0` refilled 1 token between calls and all 10 returned `201`. Documented this honestly in `README.md` Limitations and re-ran Probe 3 with 15 concurrent requests, which cleanly returned 10 x `201` and 5 x `429`, followed by `201` after 1.0s.
- Earlier phase note still applies: `setup.js.js` was pre-existing and left untouched/uncommitted; the capstone brief PDF was never copied into the repo and `*.pdf` is in `.gitignore`.

**What changed after review:**
- Stopped both temporary verification servers after confirming the browser submission and screenshot.
- All 27 automated tests pass (`27 passed, 1 warning in 6.79s`).
- All PDF Section 6 checkboxes, Section 11 required files, Probes 1-6, and Section 13 shared requirements verified with real output.
