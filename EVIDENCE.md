# Evidence — Embeddable Widget & Lead-Capture Platform

Every checkbox from Section 6 of the capstone brief, plus all 6 acceptance probes and shared requirements, mapped to **real command/test output** run on `2026-12-26`.

Full automated test run (`.venv\Scripts\python.exe -m pytest -v --basetemp=D:\pip_tmp\pytest_phase8`):

```text
platform win32 -- Python 3.13.14, pytest-8.4.2, pluggy-1.7.0 -- D:\flyrank-capstone-widget-platform\.venv\Scripts\python.exe
cachedir: .pytest_cache
rootdir: D:\flyrank-capstone-widget-platform
plugins: anyio-4.16.0
collecting ... collected 27 items
...
======================== 27 passed, 1 warning in 6.79s ========================
```

*(The single warning is `StarletteDeprecationWarning` about using `httpx` with `starlette.testclient`.)*

---

## Section 6 — Core Requirements Checklist

### Widget management

- [x] **Authenticated CRUD endpoints for widgets; requests without valid auth are rejected.**
  - Tests: `tests/test_auth_and_widgets.py::test_register_login_and_hashed_secrets PASSED`, `tests/test_auth_and_widgets.py::test_unauthenticated_and_invalid_auth_rejected PASSED`, `tests/test_auth_and_widgets.py::test_widget_crud_and_snippet_with_bearer_and_api_key PASSED`.
  - Covers `401` on missing/invalid Bearer token and `X-API-Key`, plus `POST`/`GET`/`PATCH`/`DELETE /widgets`.

- [x] **Multi-tenant isolation proven: tenant A cannot read or modify tenant B's widgets or submissions.**
  - Tests: `tests/test_auth_and_widgets.py::test_tenant_isolation_blocks_cross_tenant_access PASSED` (Tenant B gets `[]` on list and `404` on `GET`/`PATCH`/`DELETE`/`GET /snippet` for Tenant A's widget).
  - Tests: `tests/test_dashboard.py::test_dashboard_submissions_stats_and_tenant_isolation PASSED` (Tenant B gets `{"total": 0, "items": []}` even when passing Tenant A's `widget_id`, and stats only count Tenant B's own rows).

- [x] **Embed snippet generated per widget.**
  - Test: `tests/test_auth_and_widgets.py::test_widget_crud_and_snippet_with_bearer_and_api_key PASSED`.
  - Seed output (`python -m app.seed`):
    ```text
    Demo widget embed snippet:
      <script src="http://127.0.0.1:8000/widget.js?id=11111111-1111-1111-1111-111111111101"></script>
    ```

### Widget delivery

- [x] **Public config endpoint serves a small payload with correct HTTP cache headers.**
  - Test: `tests/test_delivery.py::test_public_config_payload_cors_and_cache_headers PASSED` (verifies `tenant_id` is omitted, `Cache-Control: public, max-age=60`, `ETag`, `304 Not Modified`, CORS `*`).
  - Live probe against `http://127.0.0.1:8000`:
    ```text
    CONFIG: 200 ACAO= * CC= public, max-age=60 ETAG= "33597570260f4573"
    ```

- [x] **Widget JavaScript is served as a versioned bundle (new version = new URL or cache-bust).**
  - Test: `tests/test_delivery.py::test_loader_script_and_versioned_bundle_cache_headers PASSED` + `node --check app\static\widget.v1.js` (`widget.v1.js syntax OK`).
  - Live probe:
    ```text
    LOADER: 200 CC= public, max-age=300
    BUNDLE: 200 CC= public, max-age=31536000, immutable
    ```

- [x] **The widget renders on a page served from a different origin than your API.**
  - Served API on `http://127.0.0.1:8000` and `test_site/` on `http://127.0.0.1:5500`.
  - Opened `http://127.0.0.1:5500/?id=11111111-1111-1111-1111-111111111101` in a real browser: widget card (`Join the Product Waitlist`, `Email`, `Name`, `Join Waitlist`) rendered inside `#widget-mount` with zero console errors.
  - Submitting `browser-proof@example.com` / `Browser Tester` displayed: `Thanks! Your submission was received.`
  - Confirmed stored via dashboard API (`GEO_PROVIDER_A_MODE=down`, `GEO_PROVIDER_B_MODE=mock`):
    ```text
    TOTAL: 4
    LATEST: {'email': 'browser-proof@example.com', 'name': 'Browser Tester'} GEO: ('Pakistan', 'Karachi')
    ```

### Public submission API

- [x] **Cross-origin submissions work: CORS headers correct, preflight (`OPTIONS`) handled.**
  - Test: `tests/test_submissions.py::test_cors_preflight_and_cross_origin_submission PASSED`.
  - Live probe (`Origin: http://127.0.0.1:5500`):
    ```text
    PREFLIGHT: 200 ACAO= *
    PROBE1_POST: 201 ACAO= * SAVED_GEO= ('Pakistan', 'Karachi')
    ```

- [x] **All incoming input validated; malformed and oversized payloads rejected with appropriate 4xx codes and JSON errors.**
  - Tests: `tests/test_submissions.py::test_oversized_and_malformed_payloads_return_4xx_json PASSED`, `tests/test_submissions.py::test_field_validation_and_unknown_widget PASSED`.
  - Live probe:
    ```text
    PROBE2_BAD_JSON: 400 {'detail': 'Invalid JSON body.'} BIG: 413 {'detail': 'Payload too large (max 10240 bytes).'}
    ```

- [x] **Valid submissions stored safely, linked to the right widget and tenant.**
  - Test: `tests/test_submissions.py::test_cors_preflight_and_cross_origin_submission PASSED` (checks `row.tenant_id == tenant_id` and `row.widget_id == widget_id`).

### Abuse protection

- [x] **Rate limiting per IP and/or per widget returns 429 under a burst — and the API keeps serving legitimate traffic.**
  - Deterministic test: `tests/test_submissions.py::test_rate_limit_burst_returns_429_then_recovers PASSED`.
  - Live concurrent probe (`ThreadPoolExecutor`, 15 concurrent requests, then wait 1.0s):
    ```text
    PROBE3_CONCURRENT_15: [201, 201, 201, 201, 201, 201, 201, 201, 201, 201, 429, 429, 429, 429, 429] COUNT_201= 10 COUNT_429= 5
    PROBE3_AFTER_1S: 201
    ```

- [x] **At least one spam-prevention technique (honeypot field, token, or heuristic) demonstrably blocks a spam submission.**
  - Test: `tests/test_submissions.py::test_honeypot_returns_success_without_saving PASSED` (`0` DB rows saved).
  - Live probe (honeypot `"website": "http://spam"` sent right after 1 valid submission; count rose from 3 to 4, not 5):
    ```text
    PROBE6_HONEYPOT: 201 COUNT_BEFORE= 3 AFTER_P1_AND_HP= 4
    ```

### Enrichment & safe side effects

- [x] **IP->geo enrichment uses a provider fallback chain: provider A down -> provider B answers -> submission enriched.**
  - Test: `tests/test_geo_and_jobs.py::test_geo_fallback_a_down_b_answers PASSED`.
  - Live probe (`GEO_PROVIDER_A_MODE=down`, `GEO_PROVIDER_B_MODE=mock`):
    ```text
    Geo provider A failed: Geo provider A is disabled/down.
    PROBE1_POST: 201 ACAO= * SAVED_GEO= ('Pakistan', 'Karachi')
    ```

- [x] **All providers down -> submission still succeeds (without geo). Degrade, never fail.**
  - Test: `tests/test_geo_and_jobs.py::test_geo_both_down_degrades_gracefully PASSED`.
  - Live probe (`GEO_PROVIDER_A_MODE=down`, `GEO_PROVIDER_B_MODE=down`):
    ```text
    Geo provider A failed: Geo provider A is disabled/down.
    Geo provider B failed: Geo provider B is disabled/down.
    All geo providers failed; continuing without location data.
    PROBE4_BOTH_DOWN_AND_PROBE5_EMAIL_FAIL: 201 STORED_EMAIL= resilient@example.com GEO= (None, None)
    ```

- [x] **A failing confirmation email / webhook does not prevent the submission from being stored.**
  - Test: `tests/test_geo_and_jobs.py::test_failing_email_does_not_break_submission_and_retries_with_alert PASSED` (verifies `201`, row saved, 3 retries with `5s/20s/60s` backoff, `status="failed"` after attempt 4, and `ALERT:` log line).
  - Live probe (`EMAIL_MODE=fail_test`):
    ```text
    Email job_id=30f84dd0-1bc1-47f3-8083-ea3143ddbb38 failed (attempt 1/4); retrying in 5s: Simulated email failure (EMAIL_MODE=fail_test).
    PROBE4_BOTH_DOWN_AND_PROBE5_EMAIL_FAIL: 201 STORED_EMAIL= resilient@example.com GEO= (None, None)
    ```

### Documentation

- [x] **README with architecture diagram, setup instructions, and API documentation; the required files from Section 11 present.**
  - Files present: `README.md`, `capstone.yaml`, `EVIDENCE.md`, `BUILDLOG.md`, `.env.example` (plus `DESIGN.md` and `LICENSE`).

---

## Section 13 — Shared Requirements Check

| # | Requirement | Status & Proof |
|---|---|---|
| 1 | Layered architecture (data / logic / HTTP) | `app/repositories/`, `app/services/`, `app/routes/` |
| 2 | Validation at the boundary -> clean 4xx, never 500 | `app/schemas.py`, `app/routes/submissions.py` (`400`/`413`/`422`/`404`) |
| 3 | >=1 background job off request path, retries + failure alert | `app/services/email_service.py`, `app/worker.py`, `BackgroundTasks`; tested with `ALERT:` log |
| 4 | Real persistence (migrations, indexes, isolated tenants) | `alembic/versions/0001_initial_schema.py`, `tests/test_migrations.py`, `tests/test_dashboard.py` |
| 5 | Idempotency where it matters | Unique `(widget_id, idempotency_key)` + `Idempotency-Key` header/body; `tests/test_submissions.py::test_idempotency_returns_first_submission_without_duplicating`, `tests/test_seed.py::test_seed_is_idempotent` |
| 6 | Secrets clean (env only, hashed, never logged) | `.env` in `.gitignore`, `.env.example` placeholders only, scrypt password hashes, SHA-256 API key hashes |
| 7 | Cost tracked, if AI is used | N/A — no paid APIs or LLM calls used ($0 stack) |
