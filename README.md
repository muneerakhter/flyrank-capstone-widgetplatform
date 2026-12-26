# Embeddable Widget & Lead-Capture Platform

A backend platform that lets customers create embeddable widgets (signup forms, contact forms, CTA popovers), embed them on any external website with a single `<script>` tag, and safely collect, validate, rate-limit, spam-filter, geo-enrich, and dashboard visitor submissions.

Built with **Python 3.13, FastAPI, SQLAlchemy, Alembic, and SQLite** — $0 stack, no Docker required, no paid services. Confirmation emails are logged to the console.

## Architecture

```text
Widget Owner (authenticated: Bearer token or X-API-Key)
  -> Widget Management API (/widgets) -> SQLite DB (tenant_id isolated)
  -> Embed snippet: <script src="http://127.0.0.1:8000/widget.js?id=<id>"></script>

Customer Website (different origin, e.g. http://127.0.0.1:5500)
  -> GET /widget.js?id=<id>            (public, Cache-Control: max-age=300)
     -> GET /static/widget.v1.js       (public, versioned, max-age=31536000, immutable)
        -> GET /widgets/<id>/config    (public, CORS, Cache-Control: max-age=60, ETag)
           -> renders minimal form + hidden honeypot input

Website Visitor (public cross-origin submit)
  -> POST /submissions (CORS + OPTIONS preflight)
     1. Bounded body read (max 10 KB -> 413)
     2. Per-IP token bucket rate limit (429 + Retry-After)
     3. Safe JSON parse (malformed -> 400, never 500)
     4. Envelope + per-widget rate limit (422 / 429)
     5. Field validation against widget.fields (422; unknown widget -> 404)
     6. Honeypot check (website filled -> 201 fake success, nothing saved)
     7. Idempotency check (same widget_id + key -> returns first row, 200)
     8. Geo fallback chain (ip-api.com -> ipapi.co -> degrade to None)
     9. Atomic save: Submission + email Job in one transaction
     10. FastAPI BackgroundTasks logs email off the request path
         (retries 3x with 5s/20s/60s backoff; ALERT log on permanent failure)

Widget Owner (authenticated)
  -> GET /dashboard/submissions (tenant-isolated, paginated)
  -> GET /dashboard/stats       (counts by day, widget, country)
```

Code layers:
- `app/routes/` — HTTP handlers, status codes, headers
- `app/services/` — business rules, validation, rate limiting, geo fallback, email retries
- `app/repositories/` — SQLAlchemy database queries (tenant-filtered on every owner path)

## Quick Start (Windows PowerShell, no Docker)

If your `C:` drive is low on space, set pip cache and temp folders to `D:` before installing:

```powershell
$env:PIP_CACHE_DIR = "D:\pip_cache"
$env:TEMP = "D:\pip_tmp"
$env:TMP = "D:\pip_tmp"

python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env   # then set a real AUTH_SECRET locally; never commit .env
```

Migrate the database and seed demo data (idempotent — safe to run more than once):

```powershell
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\python.exe -m app.seed
```

Run the API server (one command):

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Run the second-origin "customer website" in a second terminal:

```powershell
python -m http.server 5500 --directory test_site
```

Open the demo widget on the second origin:

```text
http://127.0.0.1:5500/?id=11111111-1111-1111-1111-111111111101
```

Demo accounts created by `app.seed` (local dev only):
- `alice@demo.local` / `demo-password-local`
- `bob@demo.local` / `demo-password-local`

Optional background retry worker (processes due retries from the `jobs` table):

```powershell
.\.venv\Scripts\python.exe -m app.worker --once
```

## Run Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Tests run against fresh, isolated temporary SQLite databases migrated via Alembic and use deterministic mock geo providers and an injectable rate-limiter clock.

## API Reference

| Method & Route | Access | Purpose |
|---|---|---|
| `GET /health` | Public | Basic service status |
| `POST /auth/register` | Public | Create tenant; returns `api_key` once + bearer token |
| `POST /auth/login` | Public | Verify email/password; returns bearer token |
| `POST /widgets` | Auth | Create a widget (`signup_form`, `contact_form`, `cta_popover`) |
| `GET /widgets` | Auth | List the current tenant's widgets |
| `GET /widgets/{id}` | Auth | Get one widget (`404` if missing or owned by another tenant) |
| `PATCH /widgets/{id}` | Auth | Update one widget (`404` across tenants) |
| `DELETE /widgets/{id}` | Auth | Delete one widget (`204`, `404` across tenants) |
| `GET /widgets/{id}/snippet` | Auth | Return `<script src=".../widget.js?id=..."></script>` |
| `GET /widgets/{id}/config` | Public | Minimal widget config (`Cache-Control: max-age=60`, `ETag`, CORS) |
| `GET /widget.js?id={id}` | Public | Small loader script (`Cache-Control: max-age=300`) |
| `GET /static/widget.v1.js` | Public | Versioned bundle (`Cache-Control: max-age=31536000, immutable`) |
| `POST /submissions` | Public | Cross-origin submission with CORS, limits, honeypot, idempotency, geo, background email |
| `GET /dashboard/submissions` | Auth | Tenant-isolated paginated submissions (`?widget_id=&limit=&offset=`) |
| `GET /dashboard/stats` | Auth | Tenant-isolated counts by day, widget, and country |

Authentication accepts either:
- `Authorization: Bearer <access_token>`
- `X-API-Key: <api_key>`

## Honest Limitations

- **Rate limiting is in memory:** buckets reset on server restart and apply to a single server process only.
- **SQLite is single-process:** suitable for local development and evaluation; a multi-instance production deployment should switch `DATABASE_URL` to PostgreSQL.
- **Console email logging:** confirmation emails are logged to stdout rather than sent via SMTP. Failure handling and retry backoff are real; delivery uses `EMAIL_MODE=console` (or `fail_test` to simulate failure).
- **Loopback IP geo lookups:** `live` mode skips private/loopback IPs (`127.0.0.1`, `::1`). Use `GEO_PROVIDER_A_MODE=down` and `GEO_PROVIDER_B_MODE=mock` (or both `down`) to test fallback deterministically on localhost.
- **Retry worker is manual/separate:** initial email runs via FastAPI `BackgroundTasks`; failed jobs wait in the `jobs` table until `python -m app.worker` (or `--once`) runs.
- **Sequential burst timing:** with default `RATE_LIMIT_IP_REFILL_PER_SEC=2.0`, a slow single-threaded loop taking >0.5s per request won't trip `429`; a fast/concurrent burst immediately returns `429`.
- **Non-goal:** no drag-and-drop form builder and no real CDN/domain hosting.

## Required Submission Files

- `README.md` (this file)
- `capstone.yaml` (machine-readable evaluator manifest)
- `EVIDENCE.md` (real pasted proof for every PDF requirement and acceptance probe)
- `BUILDLOG.md` (honest log of AI help, mistakes caught, and fixes)
- `.env.example` (all env variables with safe placeholders; `.env` is git-ignored)
- `DESIGN.md` (one-page architecture design doc)
- `LICENSE` (MIT)
