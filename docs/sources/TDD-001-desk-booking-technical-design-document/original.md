# Desk Booking — Technical Design Document

| Field | Value |
|---|---|
| Document ID | TDD-DEMO-002 |
| Version | 1.0 |
| Date | 2026-12-01 |
| Status | Draft for planning |
| Implements | BRD-DEMO-002 Desk Booking v1.1 |
| Owner | Tech Lead, Workplace team |

## 1. Purpose

This document describes how the Desk Booking app is built: its architecture, data model, API, background jobs and
the technical rules that enforce the business requirements in BRD-DEMO-002. It does not change the business scope.

## 2. Architecture overview

```
Browser (React SPA) ──HTTPS──> API service (Node.js, TypeScript) ──> PostgreSQL 16
        │                            │
        └── company SSO (OIDC) <─────┤
                                     ├──> outbox table ──> mail worker ──> company SMTP relay
                                     └── scheduler (reminders, outbox dispatch)
```

| Component | Technology | Responsibility |
|---|---|---|
| Web app | React 19, TypeScript, Vite | Floor view, reservation screens, admin screens. Responsive from 360 px wide. |
| API service | Node.js 22, Fastify, TypeScript, Drizzle ORM | REST API, authorisation, all business rules, writes to the audit log and outbox. |
| Database | PostgreSQL 16 | System of record. Constraints enforce the one-desk and one-person-per-day rules. |
| Scheduler and mail worker | Same codebase as the API, run as a separate process | Sends queued emails and the 17:00 reminders. |
| Identity | Company SSO over OpenID Connect | Sign-in; supplies name, email and the `office-admin` group claim. |

One deployable container image runs as two processes (`api` and `worker`). There is no message broker; the outbox
table is the queue.

## 3. Identity and authorisation

- The SPA signs in with OIDC authorisation code + PKCE. The API validates the ID token and issues an HTTP-only,
  `SameSite=Lax` session cookie (8 h).
- On each sign-in the API upserts a `person` row from the token claims (`sub`, name, email). `is_admin` is true when
  the token carries the `office-admin` group.
- Two roles: employee (everyone) and admin. Admin-only endpoints return `403 forbidden` to employees.
- Every query for reservations is scoped to the signed-in person unless the caller is an admin endpoint.
- State-changing requests require the `X-CSRF-Token` header matching the session.

## 4. Time

- The office time zone is stored in `office.time_zone` (IANA name, for example `Asia/Kolkata`).
- A reservation's day is a `date` in office time. "Today", the 14-day window, the 09:00 release cut-off and the 17:00
  reminder are all computed in office time on the server, never in the browser.
- The server clock is UTC. All timestamps are stored as `timestamptz`.

## 5. Data model

```
office(id, name, time_zone)
floor(id, office_id, name, position, removed_at)
desk(id, floor_id, label, has_monitor, is_standing, is_window, removed_at)
  unique (floor_id, label) where removed_at is null
desk_outage(id, desk_id, starts_on date, ends_on date, reason, created_by, created_at)
  check (ends_on >= starts_on)
closed_day(office_id, day date, name)            primary key (office_id, day)
person(id, sso_subject unique, name, email, is_admin, last_seen_at)
reservation(id, desk_id, person_id, day date, status, created_at, released_at, released_by)
  status in ('active', 'released', 'cancelled_by_outage')
  unique (desk_id, day)   where status = 'active'
  unique (person_id, day) where status = 'active'
  index (day, status)
audit_event(id, at, actor_id, action, entity, entity_id, details jsonb)
outbox(id, kind, payload jsonb, due_at, sent_at, attempts, last_error)
  index (sent_at, due_at)
```

- Floors and desks are soft-deleted (`removed_at`) so past reservations and audit events keep their references.
- The two partial unique indexes on `reservation` are the concurrency guarantee: of two simultaneous attempts for the
  same desk or the same person on the same day, the database accepts exactly one.
- Migrations are managed with Drizzle Kit; each migration is forward-only and tested on a copy of production data
  before release.

## 6. API

All endpoints are under `/api/v1`, JSON in and out. Errors use `{ "code": string, "message": string }`.

### 6.1 Reading the office

| Method and path | Who | Description |
|---|---|---|
| `GET /me` | any | The signed-in person and whether they are an admin. |
| `GET /calendar?from&to` | any | Bookable days in a range: excludes weekends, closed days, past days and days beyond today + 14. |
| `GET /floors` | any | Floors in display order. |
| `GET /floors/{id}/day/{date}` | any | Every desk on the floor with its state for that day: `free`, `taken`, `mine` or `unavailable`, plus its equipment flags. Never returns who holds a taken desk. Optional `monitor`, `standing`, `window` filters apply to free desks. |

`GET /floors/{id}/day/{date}` is one query joining `desk`, active `reservation` and `desk_outage` for the day; with
the `(day, status)` index it stays well under the 2-second target for 300 desks.

### 6.2 Reservations

| Method and path | Who | Description |
|---|---|---|
| `POST /reservations` `{ deskId, day }` | any | Reserves a desk. |
| `GET /reservations/mine` | any | The caller's active reservations from today on, and all reservations from the last 30 days. |
| `POST /reservations/{id}/release` | owner | Gives up a reservation. |
| `GET /release/{token}` | link from email | Shows a confirm page; `POST` to the same path releases. |

`POST /reservations` runs in one transaction:

1. Check the day is bookable (§6.1 calendar rules) → else `422 day_not_bookable`.
2. Check the desk exists, is not removed, and has no outage covering the day → else `422 desk_unavailable`.
3. Insert the row with `status = 'active'`.
4. On a unique violation of `(desk_id, day)` → `409 desk_taken`; of `(person_id, day)` → `409 already_reserved`.
5. Write an `audit_event` (`reservation.created`) and an `outbox` row of kind `reminder` due at 17:00 office time on
   the day before (skipped when that moment has already passed).

Release is allowed while `now < day 09:00 office time` and `status = 'active'`; otherwise `422 release_closed`. It
sets `status = 'released'`, `released_at`, `released_by`, deletes the unsent reminder from the outbox and writes
`reservation.released`. The desk is free to others as soon as the transaction commits.

Release tokens are HMAC-SHA256 signatures of `reservation_id` with a server secret, valid until the 09:00 cut-off.
The confirm page needs no sign-in but only ever releases that one reservation.

### 6.3 Administration

| Method and path | Description |
|---|---|
| `POST /admin/floors`, `PATCH /admin/floors/{id}`, `DELETE /admin/floors/{id}` | Create, rename, reorder and remove floors. A floor with desks cannot be removed (`409 floor_not_empty`). |
| `POST /admin/floors/{id}/desks`, `PATCH /admin/desks/{id}`, `DELETE /admin/desks/{id}` | Create, change label or equipment, remove desks. Duplicate label on a floor → `409 label_taken`. |
| `POST /admin/desks/{id}/outages` `{ startsOn, endsOn, reason }` | Makes a desk unavailable for a date range. |
| `GET/PUT /admin/closed-days` | Lists and replaces the closed-day list for a year. |
| `GET /admin/usage?from&to` | Daily counts of desks available, reserved and released, for the facilities manager (CSV with `Accept: text/csv`). |

Removing a desk: if it has active reservations from today on, the API refuses with `409 desk_in_use` and the admin
must first add an outage covering them. Otherwise it sets `removed_at`.

Adding an outage runs in one transaction: insert `desk_outage`; set every active reservation of that desk within the
range to `cancelled_by_outage`; delete their pending reminders; queue one `outage_notice` email per cancelled
reservation; write audit events. Adding a closed day that already has reservations does the same for every
reservation on that day.

All admin changes write `audit_event` rows with the before and after values in `details`.

## 7. Background jobs

The `worker` process runs two loops:

| Job | Schedule | Behaviour |
|---|---|---|
| Outbox dispatch | every 30 s | Takes due, unsent rows with `FOR UPDATE SKIP LOCKED`, sends via SMTP, sets `sent_at`. On failure increments `attempts`, stores `last_error` and retries with backoff (1, 5, 15, 60 min); gives up after 6 attempts and logs an error. |
| Reminder check | every 30 s (part of dispatch) | A `reminder` row is sent only if its reservation is still `active`; otherwise it is marked sent without email. |

Emails are plain HTML templates rendered on the server: `reminder` (desk, floor, day, release link) and
`outage_notice` (desk, day, reason, link to reserve another desk). Sending is at-least-once; a duplicate reminder is
acceptable, a missing outage notice is not.

## 8. Web app

| Screen | Route | Notes |
|---|---|---|
| Floor view | `/` | Date picker limited to the calendar endpoint's days; floor tabs; desk grid coloured by state; equipment filter chips; reserve button on a free desk. On `409 desk_taken` the grid refreshes and a message says the desk was just taken. |
| My reservations | `/mine` | Upcoming list with release buttons (disabled after the cut-off, with the reason shown); past 30 days read-only. Uses the same query cache as the floor view, so a new reservation shows without a reload. |
| Release confirm | `/release/:token` | Server-rendered confirm page reached from the email. |
| Admin: office | `/admin` | Floors and desks editor, outage dialog with a preview of the reservations it will cancel, closed days per year. Visible only to admins. |
| Admin: usage | `/admin/usage` | Date range, table and CSV download. |

State management uses TanStack Query; every mutation invalidates the floor-day and `mine` queries it affects.

## 9. Non-functional design

| Concern | Approach |
|---|---|
| Performance | Floor-day query indexed on `(day, status)`; responses for 300 desks under 50 KB. Target p95 < 500 ms on the API, < 2 s to render. |
| Concurrency | Partial unique indexes (§5); no application-level locks for reservations. Outage and closed-day changes lock the affected reservation rows. |
| Browser support | Last two versions of Chrome, Edge, Safari, Firefox; tested at 360, 768 and 1280 px. |
| Security | OIDC + session cookie, CSRF header, admin checks on the server, HMAC release tokens, no other people's names in floor responses. |
| Audit | Every reservation, release, outage, closed-day and layout change writes `audit_event` in the same transaction as the change. |
| Observability | Structured JSON logs; metrics for request latency, `409` rate, outbox backlog and failed sends. |
| Backups | Daily PostgreSQL snapshot, 30-day retention. |

## 10. Testing approach

- Unit tests for the time rules (bookable days, cut-off, reminder time) across time zones and daylight-saving changes.
- API integration tests against a real PostgreSQL container, including two concurrent reservations for one desk and
  for one person on one day.
- End-to-end tests (Playwright) for reserving, releasing before and after 09:00, and an outage cancelling a
  reservation and producing its email (captured by a test SMTP server).
- Load test of the floor view with 300 desks and 200 concurrent users.

## 11. Deployment

- One container image; `api` and `worker` run from it with different commands. Migrations run as a release step
  before the new `api` starts.
- Configuration by environment variables: `DATABASE_URL`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`,
  `SESSION_SECRET`, `RELEASE_TOKEN_SECRET`, `SMTP_URL`, `MAIL_FROM`, `PUBLIC_URL`.
- Environments: development (local Docker Compose with PostgreSQL and a test SMTP server), staging, production.

## 12. Open technical questions

1. Does the SSO provider already expose an `office-admin` group, or must one be created?
2. Is the company SMTP relay rate-limited? Reminder volume peaks at 17:00.
3. Should usage figures exclude reservations released before 09:00, or report them separately?
