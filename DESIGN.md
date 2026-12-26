# Design: Embeddable Widget and Lead Capture Platform

## Problem
Website owners need a simple way to collect leads. They create a widget, paste one script line into their site, and see submissions in one place. The public internet sends the input, so none of it is trusted.

## Stack
Python 3.13, FastAPI, SQLite, SQLAlchemy, Alembic (migrations). No Docker and no paid services. Confirmation emails are logged to the console during local development.

## Data model
| Table | Main fields | Indexes and rules |
|---|---|---|
| tenants | id, name, api_key_hash, email, password_hash | unique api_key_hash, unique email |
| widgets | id, tenant_id, type, title, description, fields, button_text, options | index on tenant_id |
| submissions | id, tenant_id, widget_id, data, country, city, idempotency_key, created_at | unique (widget_id, idempotency_key); index on (tenant_id, widget_id, created_at) |
| jobs | id, submission_id, status, attempts, next_run_at, last_error | index on (status, next_run_at) |

## API
| Method and route | Access | Purpose |
|---|---|---|
| GET /health | public | health check |
| POST /auth/register | public | create a tenant account, return API key once + token |
| POST /auth/login | public | verify credentials and return a token |
| POST, GET /widgets | auth | create and list |
| GET, PATCH, DELETE /widgets/{id} | auth | manage one widget |
| GET /widgets/{id}/snippet | auth | get the script line |
| GET /widget.js?id={id} | public | small loader, short cache |
| GET /static/widget.v1.js | public | versioned script, long cache |
| GET /widgets/{id}/config | public | settings, cached 60 seconds |
| POST /submissions | public | receive a form |
| GET /dashboard/submissions | auth | list submissions |
| GET /dashboard/stats | auth | counts by day, widget and country |

## Submission flow
1. Reject bodies over 10 KB (413).
2. Apply rate limits per IP and per widget (429).
3. Validate fields against the widget settings (422). Unknown widget gets 404.
4. If the hidden honeypot field is filled, return a normal success but save nothing.
5. If the idempotency key already exists, return the first result.
6. Look up location: provider A (`ip-api.com`), then provider B (`ipapi.co`), with short timeouts. If both fail, continue without it. Tests use mock providers for deterministic fallback checks.
7. Save the submission and an email job in one transaction.
8. Return 201.

## Background job
A worker reads the `jobs` table and logs the confirmation email to the console. It retries 3 times with increasing delays, then marks the job failed and logs an alert. Email failure never affects the saved submission.

## Code layers
* `app/routes/` handles HTTP
* `app/services/` holds the rules
* `app/repositories/` talks to the database

Every owner query filters by `tenant_id`. Another tenant's widget returns 404.

## Security
* Public routes allow any origin, without cookies.
* Passwords and API keys are stored as hashes.
* Secrets live in `.env` and are never committed or logged.

## Known limitation
* Rate limits are kept in memory, so they reset on restart and work for one server only.
* SQLite is used for local single-process runs instead of PostgreSQL.
* Emails are logged to the console instead of sent over real SMTP.

## Non goal
No drag and drop form builder.
