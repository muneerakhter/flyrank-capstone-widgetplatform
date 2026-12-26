# Design: Embeddable Widget and Lead Capture Platform

## Problem
Website owners need a simple way to collect leads. They create a widget, paste one script line into their site, and see submissions in one place. The public internet sends the input, so none of it is trusted.

## Stack
Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic (migrations), Docker Compose.

## Data model
| Table | Main fields | Indexes and rules |
|---|---|---|
| tenants | id, name, api_key_hash | unique api_key_hash |
| widgets | id, tenant_id, type, title, description, fields, button_text, options | index on tenant_id |
| submissions | id, tenant_id, widget_id, data, country, city, idempotency_key, created_at | unique (widget_id, idempotency_key); index on (tenant_id, widget_id, created_at) |
| jobs | id, submission_id, status, attempts, next_run_at, last_error | index on (status, next_run_at) |

## API
| Method and route | Access | Purpose |
|---|---|---|
| POST, GET /widgets | API key | create and list |
| GET, PATCH, DELETE /widgets/{id} | API key | manage one widget |
| GET /widgets/{id}/snippet | API key | get the script line |
| GET /widget.js?id={id} | public | small loader, short cache |
| GET /static/widget.v1.js | public | versioned script, long cache |
| GET /widgets/{id}/config | public | settings, cached 60 seconds |
| POST /submissions | public | receive a form |
| GET /dashboard/submissions | API key | list submissions |
| GET /dashboard/stats | API key | counts by day, widget and country |

## Submission flow
1. Reject bodies over 10 KB (413).
2. Apply rate limits per IP and per widget (429).
3. Validate fields against the widget settings (422). Unknown widget gets 404.
4. If the hidden honeypot field is filled, return a normal success but save nothing.
5. If the idempotency key already exists, return the first result.
6. Look up location: provider A, then provider B, with short timeouts. If both fail, continue without it.
7. Save the submission and an email job in one transaction.
8. Return 201.

## Background job
A worker reads the jobs table and sends the email. It retries 3 times with increasing delays, then marks the job failed and logs an alert. Email failure never affects the saved submission.

## Code layers
* `routes/` handles HTTP
* `services/` holds the rules
* `repositories/` talks to the database

Every owner query filters by tenant_id. Another tenant's widget returns 404.

## Security
* Public routes allow any origin, without cookies.
* API keys are stored as hashes.
* Secrets live in `.env` and are never committed or logged.

## Known limitation
Rate limits are kept in memory, so they reset on restart and work for one server only.

## Non goal
No drag and drop form builder.
