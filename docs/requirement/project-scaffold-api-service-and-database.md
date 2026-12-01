# Project Scaffold, API Service and Database (F-009) — End-to-End Discovery and Requirements Baseline

## Document Control

| Field | Value |
|---|---|
| Title | Project Scaffold, API Service and Database (F-009) |
| Version | 1.0 |
| Status | Final for Analysis gate |
| Date | 2026-12-01 |
| Prepared from | `.iris/runs/f-009-project-scaffold-api-service-20261201/inputs/frd.md` (F-009 FRD); `docs/sources/TDD-001-desk-booking-technical-design-document/extracted.md` (TDD-DEMO-002 v1.0); `docs/sources/BRD-001-desk-booking-business-requirements-document/extracted.md` (BRD-DEMO-002 v1.1); human answers to Analyser Batch 1, 2026-12-01 |
| Run | `f-009-project-scaffold-api-service-20261201` — Track: full, Codebase: greenfield |
| Owners | Product Owner, Workplace team (requirement); Tech Lead, Workplace team (technical source) |
| Approver | The person who answers the Analysis gate |

## Run Configuration Answers

| Answer | Value | Status | Source |
| --- | --- | --- | --- |
| Target | full — build and delivery authorised once gates approve | confirmed | Dispatch / run `RUN-STATE.md` |
| Office seed and time zone | Seed one office row in the first migration with `time_zone = 'Asia/Kolkata'`; zone changeable later as a data update | confirmed | Human answer, Analyser Batch 1 Q2, 2026-12-01 |
| Employee data regime | No special regime applies — internal tool; ordinary good practice | confirmed | Human answer, Analyser Batch 1 Q1, 2026-12-01 |
| Deadline / budget shape | No fixed deadline; proceed at the plan's own pace | confirmed | Human answer, Analyser Batch 1 Q3, 2026-12-01 |

UI Design and Deep Review are not stated in any source. Note on UI Design: the FRD places all business endpoints and screens outside this feature ("they belong to the features that use them"), and this run's web-app deliverable is a startable shell, so a UI design contract is not expected for this run — the Orchestrator asks this at its own step if it disagrees. Note on Deep Review: not stated; the Orchestrator asks at its own step.

## Executive Summary

Desk Booking needs its foundations: a React 19 web app shell, a Node.js 22 Fastify API service using Drizzle ORM, and a PostgreSQL 16 database created by a forward-only migration baseline that holds the entire data model — nine tables, the soft-delete rule and the two partial unique indexes that make the one-desk and one-person-per-day rules true at the database level. The office record, its IANA time zone (`Asia/Kolkata`, confirmed), server-side office-time computation and UTC timestamp storage are set once here because every later query depends on them, as are the `/api/v1` JSON conventions that shape every later contract.

Everything in this feature is mandated by TDD-001 and restated in the FRD; the only decisions this analysis elicited from a human were the employee-data regime (none — internal tool), the office seed (one row, Asia/Kolkata) and the absence of a deadline. Readiness: **Ready for Architecture**, with no blocking open questions.

## Business Context and Success Measures

- **Problem** (BRD-001 §1): staff share desks and find one by walking around in the morning; the office is sometimes crowded, sometimes half empty, and the facilities team cannot tell how much space is really needed. People needing a monitor, standing desk or window seat often cannot find one.
- **This feature's role**: F-009 is the first FRD and every other feature depends on it. It builds no user-visible capability of its own; it creates the runnable foundations — app, API, database, schema, time rules and API conventions — that F-001 through F-013 build on.
- **Business objectives it serves** (BRD-001 §2): reliable desk reservation ("staff know before they travel that a desk is waiting"), admin control of layout, early release of unused desks, and reliable usage data. Concretely, the partial unique indexes created here are what make "nobody may hold more than one desk on the same day, and a desk can only ever be held by one person on a given day, even when two people try to take it at the same moment" (BRD-001 §5.4) true.
- **Success measures** (BRD-001 §7, launch-relative, not this feature's): 80% of office days reserved in-app within two months of launch; fewer than 5% of reservations left unused without release, measured monthly.
- **Constraint confirmed by the product owner**: no fixed deadline and no budget constraint; work proceeds at the plan's own pace.

## Stakeholders, Users, Roles and Personas

| Role | Interest in this feature | Source |
|---|---|---|
| Product Owner, Workplace team | Owns BRD-001; confirmed the three open answers in Batch 1 | BRD-001 header |
| Tech Lead, Workplace team | Owns TDD-001; the stack, data model and rules in this baseline are theirs | TDD-001 header |
| Employee (end user, indirect) | Gets one-desk-per-day and one-desk-per-person guarantees enforced by the database, not by hope | BRD-001 §4 |
| Office admin (end user, indirect) | Future layout editing (F-001) depends on the floor/desk/desk_outage/closed_day schema created here | BRD-001 §4 |
| Facilities manager (indirect) | Future usage reporting (F-001 admin, F-008 audit) depends on reservation and audit_event tables created here | BRD-001 §4 |
| Developer (direct user of this deliverable) | Starts the whole stack in development and builds later features against the schema and `/api/v1` conventions this run sets | FRD "Why these belong together" |

## Scope

### In Scope

- The web app scaffold: React 19 with TypeScript and Vite, responsive from 360 px wide, startable in development. No business screens.
- The API service scaffold: Node.js 22, Fastify, TypeScript, Drizzle ORM — the process that will hold the REST API, authorisation, all business rules, and audit-log and outbox writes.
- PostgreSQL 16 as system of record, with the complete data model created by a forward-only migration baseline: `office`, `floor`, `desk`, `desk_outage`, `closed_day`, `person`, `reservation`, `audit_event`, `outbox`, with the stated constraints and indexes.
- The two partial unique indexes on `reservation` — the database-level concurrency guarantee for one-desk and one-person-per-day.
- Soft delete of floors and desks via `removed_at`, preserving past reservations and audit references.
- `office.time_zone` as an IANA name; server-side office-time computation; UTC server clock with `timestamptz` storage.
- One seeded office row (`time_zone = 'Asia/Kolkata'`) in the first migration (confirmed by the product owner).
- Drizzle Kit as the migration tool; forward-only migrations.
- The `/api/v1` conventions: all endpoints under `/api/v1`, JSON in and out, errors as `{ "code": string, "message": string }`.
- A development setup in which the web app, API service and database start together and a request reaches PostgreSQL and returns.

### Out of Scope

- Sign-in and sessions: F-010.
- Environments and deployment: F-011.
- The email worker and outbox dispatch: F-012.
- The test harness and automated checks: F-013.
- Business endpoints and screens: they belong to the features that use them (F-001 through F-007).
- Staging and production environments, backups and operational monitoring: F-011.

### Future Scope

Everything this run provides is consumed later: business endpoints and screens (F-001–F-007), the audit trail written on every change (F-008), sign-in (F-010), environments and deployment (F-011), the mail worker (F-012), and the test harness (F-013). The `outbox` and `audit_event` tables are created in this baseline — empty — because they belong to the one migration tree even though their writers and readers arrive later.

## Current State

Not applicable — greenfield. The repository holds no source built by this pipeline; the FRD's estimate evidence states "Existing code: none — the repository holds no source."

## User Journeys and Business Workflows

This feature has no end-user journeys; those belong to F-001 through F-007. The journey this feature enables is the developer's:

- **Developer startup journey**: clone the repository → start the stack (web app, API service, PostgreSQL) in development → the web app serves a page, an API request under `/api/v1` reaches PostgreSQL and returns → later features are built against the schema and conventions that already exist.

The end-user journeys this scaffold makes possible — booking a desk (F-003), releasing before the 09:00 cut-off (F-004), admin layout editing (F-001) — are recorded in their own features' baselines, not here.

## Functional Requirements

| ID | Requirement | Source | Stakeholder | Journey | Acceptance Criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | The web app is React 19 with TypeScript and Vite, responsive from 360 px wide; this run ships it as a startable application shell with no business screens | FRD §2.1 (TDD-001 §2.1) | Tech Lead | Developer startup | The web app starts in development and serves a page | Confirmed |
| FR-002 | The API service is Node.js 22 with Fastify and TypeScript, using Drizzle ORM; it is the process that will hold the REST API, authorisation, all business rules, and the audit-log and outbox writes. This run provides the service skeleton and the request/error conventions; authorisation arrives with F-010 | FRD §2.2 (TDD-001 §2.2) | Tech Lead | Developer startup | A request to the API under `/api/v1` reaches PostgreSQL and returns | Confirmed |
| FR-003 | PostgreSQL 16 is the system of record; its constraints — not application code — enforce the one-desk and one-person-per-day rules | FRD §2.3 (TDD-001 §2.3) | Tech Lead; Employee (indirect) | — (enables F-003, F-004) | Two simultaneous inserts for the same desk and day, or the same person and day, leave exactly one active row, refused by the database | Confirmed |
| FR-004 | The migration baseline creates `office`, `floor`, `desk`, `desk_outage`, `closed_day`, `person`, `reservation`, `audit_event` and `outbox` with the stated constraints and indexes | FRD §5.1 (TDD-001 §5.1) | Tech Lead | — | The migration baseline creates all nine tables with the stated constraints and indexes | Confirmed |
| FR-005 | A desk label is unique within its floor among live desks: unique `(floor_id, label)` where `removed_at` is null | FRD §5.1 (TDD-001 §5.1) | Office admin (indirect, F-001) | — | A second desk with the same label on the same floor is refused by the database while the first is not removed | Confirmed |
| FR-006 | `desk_outage` enforces `ends_on >= starts_on` by check constraint | FRD §5.1 (TDD-001 §5.1) | Office admin (indirect) | — | An outage with `ends_on < starts_on` is refused by the database | Confirmed |
| FR-007 | `closed_day` is keyed on `(office_id, day)` — one closed-day record per office per day | FRD §5.1 (TDD-001 §5.1) | Office admin (indirect) | — | A duplicate closed-day row for the same office and day is refused | Confirmed |
| FR-008 | `reservation` carries `status` in (`active`, `released`, `cancelled_by_outage`), a `(day, status)` index, and the two partial unique indexes: unique `(desk_id, day)` where `status = 'active'` and unique `(person_id, day)` where `status = 'active'` | FRD §5.1, §5.3 (TDD-001 §5.1, §5.3) | Tech Lead; Employee (indirect) | — (enables F-003, F-004) | Of two simultaneous attempts for the same desk or the same person on the same day, the database accepts exactly one | Confirmed |
| FR-009 | `outbox` carries a `(sent_at, due_at)` index for the later dispatch loop | FRD §5.1 (TDD-001 §5.1) | Tech Lead | — (enables F-012) | The outbox table exists with the index | Confirmed |
| FR-010 | Floors and desks are soft-deleted with `removed_at`, so past reservations and audit events keep their references | FRD §5.2 (TDD-001 §5.2) | Office admin (indirect); Facilities manager (indirect) | — (enables F-001) | Removing a floor or a desk sets `removed_at` and leaves past references intact | Confirmed |
| FR-011 | The office time zone is stored in `office.time_zone` as an IANA name | FRD §4.1 (TDD-001 §4.1) | Product Owner | — (enables all day logic) | The office row carries an IANA time zone | Confirmed |
| FR-012 | A reservation's day is a date in office time; "today", the 14-day window, the 09:00 cut-off and the 17:00 reminder are computed in office time on the server, never in the browser. This run establishes the server-side computation mechanism; later features exercise it through endpoints | FRD §4.2 (TDD-001 §4.2) | Product Owner; Employee (indirect) | — (enables F-002–F-007) | A day computed on the server is the same day for a caller in any time zone | Confirmed |
| FR-013 | The server clock is UTC and all timestamps are stored as `timestamptz` | FRD §4.3 (TDD-001 §4.3) | Tech Lead | — | Timestamps are stored in UTC | Confirmed |
| FR-014 | Migrations are managed with Drizzle Kit; each migration is forward-only and tested on a copy of production data before release | FRD §5.4 (TDD-001 §5.4) | Tech Lead; DevOps (F-011) | — | Migrations run forward only and can be applied to a copy of production data | Confirmed |
| FR-015 | The first migration seeds one office row with `time_zone = 'Asia/Kolkata'` | Human answer, Batch 1 Q2, 2026-12-01; consistent with TDD-001 §4.1 example | Product Owner | Developer startup | The office row exists with an IANA zone from the first migration | Confirmed |
| FR-016 | All endpoints are under `/api/v1`, JSON in and out; errors use `{ "code": string, "message": string }` | FRD §6.1 (TDD-001 §6.1) | Tech Lead | — (shapes F-001–F-007 contracts) | API errors come back as a code and a message under `/api/v1` | Confirmed |
| FR-017 | In development, the web app, the API service and the database start together and a served request reaches PostgreSQL and returns | FRD acceptance criteria; TDD-001 §11 (dev Docker Compose) | Developer | Developer startup | The three start together in development and serve a request that reaches PostgreSQL and returns | Confirmed |

## Reference Scenarios

| ID | Actors | Trigger / Input | Expected Observable Outcome | Source |
| --- | --- | --- | --- | --- |
| RS-001 | Two simultaneous reservation attempts (callers) | Two inserts of an active reservation for the same desk and the same day, at the same moment | Exactly one active row is persisted; the database refuses the other (a later feature surfaces this as `409 desk_taken`) | FRD acceptance; TDD-001 §5.3 |
| RS-002 | Two simultaneous reservation attempts (callers) | Two inserts of an active reservation for the same person and the same day but different desks, at the same moment | Exactly one active row is persisted; the database refuses the other (later surfaced as `409 already_reserved`) | FRD acceptance; TDD-001 §5.3 |
| RS-003 | Removal of a floor or desk that has past reservations and audit events | Set `removed_at` on the floor or desk | `removed_at` is set; past `reservation` and `audit_event` references still resolve | FRD acceptance; TDD-001 §5.2 |
| RS-004 | The seeded office row | Read `office.time_zone` and compute "the day" for one instant on the server | The row carries an IANA zone (`Asia/Kolkata`); the computed day is identical for callers whose devices sit in any time zone | FRD acceptance; TDD-001 §4.1–§4.2; human answer Batch 1 Q2 |
| RS-005 | An API caller | Any request under `/api/v1` that fails | A JSON error body of exactly `{ "code": string, "message": string }` | FRD acceptance; TDD-001 §6.1 |
| RS-006 | Developer in development | Start the web app, API service and database together; send one API request | All three are up; the request reaches PostgreSQL and returns | FRD acceptance; TDD-001 §11 |
| RS-007 | Release process | Apply the migration tree forward-only to a copy of production data (for this first baseline: to a fresh database) | The migration applies cleanly; no down-migration exists or is needed | FRD acceptance; TDD-001 §5.4 |
| RS-008 | Second desk insert on a live floor | Insert a second desk with the same label on the same floor while the first still exists | The database refuses the duplicate label | TDD-001 §5.1 model |

## Business Rules

| ID | Rule | Source | Status |
| --- | --- | --- | --- |
| BR-001 | One desk can be held by only one person on a given day, enforced by the database's partial unique index, not by application code | BRD-001 §5.4; TDD-001 §2.3, §5.3 | Confirmed |
| BR-002 | A person can hold at most one desk on a given day, enforced by the database's partial unique index | BRD-001 §5.4; TDD-001 §5.3 | Confirmed |
| BR-003 | Floors and desks are removed, never deleted: soft delete via `removed_at` so past reservations and audit events keep their references | TDD-001 §5.2 | Confirmed |
| BR-004 | Migrations are forward-only; there is no down-migration path | TDD-001 §5.4 | Confirmed |
| BR-005 | All office-time rules (today, 14-day window, 09:00 cut-off, 17:00 reminder) are computed in office time on the server, never in the browser | TDD-001 §4.2; BRD-001 §5.10 | Confirmed |
| BR-006 | The server clock is UTC; all timestamps are stored as `timestamptz` | TDD-001 §4.3 | Confirmed |
| BR-007 | Every API error carries a machine-readable `code` and a human-readable `message` | TDD-001 §6.1 | Confirmed |
| BR-008 | Two live desks on the same floor never share a label | BRD-001 §5.2; TDD-001 §5.1 | Confirmed |
| BR-009 | An outage range must satisfy `ends_on >= starts_on` | TDD-001 §5.1 | Confirmed |

## Data Requirements

- **System of record** — PostgreSQL 16 holds the whole data model; no other store exists in this architecture (the outbox table is the queue; there is no message broker). Status: Confirmed.
- **Data model** — nine tables as specified in FR-004–FR-009 and TDD-001 §5.1: `office(id, name, time_zone)`, `floor(id, office_id, name, position, removed_at)`, `desk(id, floor_id, label, has_monitor, is_standing, is_window, removed_at)`, `desk_outage(id, desk_id, starts_on, ends_on, reason, created_by, created_at)`, `closed_day(office_id, day, name)`, `person(id, sso_subject unique, name, email, is_admin, last_seen_at)`, `reservation(id, desk_id, person_id, day, status, created_at, released_at, released_by)`, `audit_event(id, at, actor_id, action, entity, entity_id, details jsonb)`, `outbox(id, kind, payload jsonb, due_at, sent_at, attempts, last_error)`. Status: Confirmed.
- **Consistency and transaction requirements** — the reservation concurrency guarantee is database-level: the two partial unique indexes on `reservation` decide, with no application-level locks for reservations (TDD-001 §9). Status: Confirmed.
- **Seed data** — exactly one office row, `time_zone = 'Asia/Kolkata'`, created by the first migration. No other seed data is mandated; floors, desks and closed days arrive through F-001's admin features. Status: Confirmed (human answer).
- **Data sensitivity** — `person` holds employee names, emails and SSO subjects; classified internal personal data with no special regulatory regime applying (confirmed by the product owner, 2026-12-01). Handled with ordinary good practice. Status: Confirmed.
- **Retention, archival, deletion, legal hold** — not stated in any source and no regime applies (confirmed); no retention rules are mandated for this feature. Status: Not Applicable for this feature — revisited if a regime ever applies.
- **Backup and restore** — daily PostgreSQL snapshot with 30-day retention is the design target (TDD-001 §9), owned by F-011; nothing to back up until data exists. Status: Deferred to F-011.
- **Residency and sovereignty** — no requirement stated; internal tool, no regime confirmed. Status: Not Applicable (confirmed answer, Batch 1 Q1).
- **Migration and schema evolution** — one forward-only migration tree managed by Drizzle Kit; every later schema change joins this tree, forward-only, tested on a copy of production data before release. Status: Confirmed.
- **Volume and growth** — sized for one office with up to 300 desks (BRD-001 §6, TDD-001 §9); no multi-office growth in scope. Status: Confirmed.

## Integration Requirements

- **External integrations** — none in this feature. Company SSO (OIDC) arrives with F-010; the company SMTP relay with F-012; both are recorded there, not here. Status: Not Applicable for this feature.
- **Internal integration surface created here** — the `outbox` table is the queue the F-012 mail worker will consume with `FOR UPDATE SKIP LOCKED`; the `audit_event` table is what F-008 writes on every change. Both are schema-only in this run. Status: Confirmed.
- **Integration conventions set here** — every later HTTP contract lives under `/api/v1`, JSON in and out, errors `{code, message}` (FR-016). Status: Confirmed.
- **Dependency availability** — PostgreSQL 16 reachable at `DATABASE_URL` from the API service in development; Node.js 22 runtime available in the development environment. Status: Confirmed (TDD-001 §11).

## UI/UX and Accessibility Requirements

- **Interfaces in this feature** — a web application shell only: startable, serving a page, responsive baseline from 360 px. No business screens, routes, forms or states exist in this run; they belong to F-001 through F-007. Status: Confirmed (FRD out-of-scope).
- **Channel** — web browsers on desktop and phone (BRD-001 §3); the shell must be responsive from 360 px wide so later screens inherit the baseline. Status: Confirmed.
- **Browser support (recorded for later features)** — last two versions of Chrome, Edge, Safari, Firefox; tested at 360, 768 and 1280 px (TDD-001 §9). Status: Confirmed, exercised from F-003 onward.
- **Accessibility target** — not stated in any source. Open for a later feature that ships screens; not blocking this shell-only run. Status: Open – Non-blocking (owner: UX, on F-003).
- **Localisation** — not stated; the office time zone is the only localisation-relevant decision and it is settled server-side (FR-011, FR-012). Status: Not Applicable for this feature.

## Security, Privacy and Compliance Requirements

| ID | Requirement | Driver (regulation / policy / risk) | Evidence Needed | Status |
| --- | --- | --- | --- | --- |
| SEC-001 | No authentication or session handling exists in this feature; the API runs unauthenticated until F-010 and must not be exposed beyond the development environment until then | FRD out-of-scope (sign-in: F-010); risk of an unauthenticated service escaping development | Deployment/environment restriction recorded in F-011's baseline | Confirmed |
| SEC-002 | `person` data (name, email, SSO subject, admin flag) is classified as internal personal data; no specific regulatory regime applies; handled with ordinary good practice — access restricted to the application, secrets never in code | Product-owner confirmation, Batch 1 Q1, 2026-12-01 (no GDPR or internal policy regime named) | The recorded confirmation itself; no compliance artefact required | Confirmed |
| SEC-003 | All service configuration and secrets (`DATABASE_URL`, and later `OIDC_*`, `SESSION_SECRET`, `RELEASE_TOKEN_SECRET`, `SMTP_URL`, `MAIL_FROM`, `PUBLIC_URL`) are supplied by environment variables, never committed | TDD-001 §11; supply-chain good practice | Config review: no secret values in the repository | Confirmed |
| SEC-004 | Database access uses parameterised queries through Drizzle ORM; no string-concatenated SQL | Risk: SQL injection; TDD-001 §2.2 technology choice | Code review of query construction | Recommended |
| SEC-005 | Authorisation model (employee vs office-admin, admin-only endpoints returning `403 forbidden`, session scoping of every reservation query, CSRF header) is specified in TDD-001 §3 and is built in F-010, not here | TDD-001 §3; FRD out-of-scope | F-010's own baseline and tests | Confirmed (boundary; built in F-010) |

## Non-Functional Requirements

| ID | Metric | Target | Measurement Point | Workload / Condition | Validation Method | Environment | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-DATA-001 | Timestamp correctness | 100% of timestamp columns are `timestamptz`; server clock UTC | Database schema and service clock | All writes | Schema inspection plus an insert/select round-trip test showing UTC storage | Development | Developer | Confirmed |
| NFR-SCAL-001 | Concurrency guarantee | Of N simultaneous inserts for the same desk or the same person on one day, exactly 1 succeeds and N−1 are refused — for any N | PostgreSQL unique-index enforcement | Two or more concurrent insert attempts | Integration test running concurrent inserts against a real PostgreSQL instance | Development (real PostgreSQL) | Developer; QA (F-013 harness) | Confirmed |
| NFR-REL-001 | Migration safety | Every migration applies forward-only, cleanly, to a copy of production data before release | Migration runner (Drizzle Kit) | Each release | Apply the tree to a production-data copy (for this first baseline: to a fresh database) | Staging process (F-011); fresh database for this run | Tech Lead; DevOps (F-011) | Confirmed |
| NFR-PERF-001 | API latency | p95 < 500 ms on the API; floor-day render < 2 s for 300 desks (TDD-001 §9) | API responses; browser render | 300 desks, 200 concurrent users | Load test of the floor view — carried out in F-002, which owns the endpoint; this run supplies the `(day, status)` index and schema that make it achievable | Staging / load-test environment | QA (F-002); Architecture | Deferred — verification owned by F-002 per FRD "Applicable NFRs" |
| NFR-OBS-001 | Observability baseline | Structured JSON logs from the API service from the first commit | API service logging | All requests | Log output inspection | Development | Architect / Developer | Recommended — TDD-001 §9 names it; the FRD does not require it in this run |
| NFR-AVAIL-001 | Availability | Not stated for this feature | — | — | — | — | F-011 | Not Applicable here — environments, deployment and operations belong to F-011 |

## Architecture-Driving Requirements and Constraints

- **One migration tree, built once** — the data model, soft-delete rule and partial unique indexes are one baseline; the indexes are built with the tables they constrain (FRD "Why these belong together"). The Architect must not split them.
- **Time is one decision** — `office.time_zone`, server-side office-time computation and UTC storage are one decision every later query depends on; the office table and the rule travel together (FR-011–FR-013, FR-015).
- **Contract conventions precede contracts** — `/api/v1`, JSON, `{code, message}` errors are set here so every later endpoint is shaped by them (FR-016).
- **Database enforces business rules** — the one-desk and one-person-per-day rules live in partial unique indexes, not application code (FR-003, FR-008). The Architect must not substitute application-level locking.
- **The outbox is the queue** — no message broker; the API and the later worker share one codebase and one database (TDD-001 §2). This run creates the `outbox` table with its `(sent_at, due_at)` index; the worker process arrives in F-012.
- **Single deployable** — one container image running as `api` and `worker` processes is the deployment shape (TDD-001 §2, §11); this run produces the codebase that image will be built from; the image and environments are F-011's work.
- **Forward-only schema evolution** — no down-migrations ever; every later change joins the Drizzle Kit tree (FR-014).
- **Scale envelope** — one office, up to 300 desks, web app responsive from 360 px; no multi-tenancy, no multi-office (BRD-001 §3).

## Technology Constraints, Preferences and Open Selections

| Area | Item | Tech Status | Driver / Rationale | Decision Owner |
| --- | --- | --- | --- | --- |
| Frontend | React 19 with TypeScript and Vite | Mandated | TDD-001 §2.1; FRD §2.1 | — (not negotiable downstream) |
| Frontend | TanStack Query for state management and cache invalidation | Mandated | TDD-001 §8 (stated for the app this scaffold starts) | — |
| Backend | Node.js 22 | Mandated | TDD-001 §2.2 | — |
| Backend | Fastify | Mandated | TDD-001 §2.2 | — |
| Backend | TypeScript | Mandated | TDD-001 §2.1–§2.2 | — |
| Data stores | PostgreSQL 16 | Mandated | TDD-001 §2.3; system of record | — |
| Data stores | Drizzle ORM and Drizzle Kit for migrations | Mandated | TDD-001 §2.2, §5.4 | — |
| Infrastructure | Docker Compose for the local development stack (PostgreSQL; test SMTP arrives with F-012) | Mandated | TDD-001 §11 | — |
| Infrastructure | One container image running `api` and `worker` processes; migrations run as a release step before the new `api` starts | Mandated (for F-011's design; recorded here as the constraint this codebase must allow) | TDD-001 §2, §11 | F-011 Architect |
| Integration | Company SSO over OpenID Connect | Existing constraint | BRD-001 §8 assumption; TDD-001 §3 | F-010 |
| Integration | Company SMTP relay for notifications | Existing constraint | BRD-001 §8 assumption; TDD-001 §7 | F-012 |
| Backend | Package manager (npm / pnpm / yarn) and monorepo layout (web app and API in one repository) | Open for architecture decision | Not stated in any source; TDD-001 §2 implies one codebase | Architect |
| Backend | Server-side office-time/time-zone library (e.g. a TZDB-backed library) | Open for architecture decision | The rule is mandated (FR-012); the mechanism is not | Architect |

## Environment and Infrastructure Requirements

- **Environments in this run** — development only: local Docker Compose bringing up PostgreSQL 16 alongside the API and web app (TDD-001 §11). Staging and production are F-011. Status: Confirmed.
- **Configuration** — environment variables, starting with `DATABASE_URL` for the development database; the full variable set is consumed feature by feature (TDD-001 §11). Status: Confirmed.
- **Database provisioning** — PostgreSQL 16 instance in the development compose file, reachable at `DATABASE_URL`, with the migration tree applied on startup or on demand. Status: Confirmed.
- **Infrastructure-as-code** — the compose definition for development lives in the repository. Cloud infrastructure is out of scope (F-011). Status: Confirmed for dev; deferred for cloud.
- **Network, DNS, certificates, ingress** — not applicable in this run; F-011. Status: Not Applicable here.

## Engineering and Quality Requirements

- **Repository** — one repository holds the web app and the API service (TDD-001 §2: "one deployable container image... same codebase" for api/worker implies a single codebase); internal layout is the Architect's open decision (Technology Constraints table).
- **Language and runtime** — TypeScript throughout; Node.js 22 for the service; React 19 with Vite for the app. Status: Mandated.
- **Schema discipline** — all DDL goes through Drizzle Kit migrations, forward-only, no hand-edited databases (FR-014).
- **Test harness** — owned by F-013 and out of scope here (FRD out-of-scope); this run still needs enough checking to satisfy its own acceptance criteria (see Testing and Acceptance Strategy). Status: Confirmed boundary.
- **Coding standards, linting, review process** — not stated in any source; open, non-blocking, owner: Developer with the Architect. Status: Open – Non-blocking.
- **Definition of Done for this run** — the FRD's acceptance criteria are all demonstrable: the stack starts together and serves a request through to PostgreSQL; the baseline creates the nine tables with the stated constraints and indexes; the concurrency scenarios resolve at the database; soft delete preserves references; the office row carries the IANA zone; timestamps are UTC; errors follow the `/api/v1` convention; migrations are forward-only and applyable.

## Testing and Acceptance Strategy

- **Acceptance criteria and sign-off authority** — the FRD's seven acceptance criteria (reflected in FR-001–FR-017 and RS-001–RS-008) are the definition of done; sign-off is the run's gate sequence in the IRIS Console (Analysis, Design, Decomposition, QA gates), answered by the project's approver.
- **Required testing for this run** — no harness exists yet (F-013); validation is by direct means: (1) start the stack and serve a request that reaches PostgreSQL; (2) apply the migration to a fresh database and inspect the nine tables, constraints and indexes; (3) run concurrent inserts to prove RS-001/RS-002 resolve at the database; (4) verify soft-delete reference retention (RS-003); (5) verify the seeded office row and server-side day computation across caller time zones (RS-004); (6) verify the error shape (RS-005). Status: Confirmed as this run's acceptance evidence.
- **Later testing levels** (owned by F-013, recorded here for traceability) — unit tests for the time rules across time zones and daylight-saving changes; API integration tests against a real PostgreSQL container including the two concurrency scenarios; Playwright end-to-end tests; a 300-desk / 200-user load test (TDD-001 §10). Status: Confirmed, deferred to F-013 and F-002.
- **Test data** — the seeded office row plus whatever fixtures each feature creates; no production data exists (greenfield). Status: Confirmed.
- **Security and compliance validation** — none required in this run beyond SEC-003/SEC-004 review points; F-010 carries the security test burden. Status: Not Applicable here.

## Delivery, Release and Deployment Requirements

- **This run delivers** — source code and a runnable development stack; no deployment occurs. Environments and deployment belong to F-011 (FRD out-of-scope). Status: Confirmed.
- **Constraints recorded for F-011** — one container image, `api` and `worker` commands; migrations run as a release step before the new `api` starts; configuration entirely by environment variables; environments development/staging/production (TDD-001 §11). Status: Confirmed.
- **Zero-downtime, rollback, strategy** — not chosen by this analysis; no strategy is stated in any source. Captured constraints for whoever recommends one: forward-only migrations (no schema rollback), data written only by confirmed application features, single small user base, outbox at-least-once email. Status: Open – Non-blocking (owner: DevOps + Architect, F-011).
- **Data rollback limitation** — because migrations are forward-only, schema changes cannot be rolled back by down-migration; release safety comes from testing each migration on a copy of production data before release (FR-014). This constraint is set here and binds F-011's release design. Status: Confirmed.

## Migration and Rollout Requirements

Not applicable — this is the first baseline in a greenfield repository; there is no existing system to migrate from or coexist with. The forward-only migration policy established here (FR-014, BR-004) is the seed of all future migration discipline, and each later schema change is tested on a copy of production data before release.

## Operations and Support Requirements

- **Service ownership, support model, SLOs** — not stated in any source and not applicable until F-011 ships environments; the TDD's operational posture (structured JSON logs; metrics for request latency, `409` rate, outbox backlog and failed sends; daily backups with 30-day retention) is recorded as the design target for F-011. Status: Deferred to F-011.
- **Operational obligations created by this run** — the `outbox` rows written by later features must eventually be dispatched or expire; the `audit_event` table must be written transactionally with every change; both obligations belong to F-008/F-012 and F-011's operations. Status: Confirmed (boundary).
- **Runbooks, on-call, capacity** — deferred to F-011 and the Operations workstream. Status: Deferred.

## Traceability Matrix

| Requirement ID | Source | Stakeholder / Owner | Acceptance Criterion | Validation Method | Status |
| --- | --- | --- | --- | --- | --- |
| FR-001 | FRD §2.1; TDD-001 §2.1 | Tech Lead | Web app starts and serves a page | Stack-start check | Confirmed |
| FR-002 | FRD §2.2; TDD-001 §2.2 | Tech Lead | Request reaches PostgreSQL and returns | Stack-start check | Confirmed |
| FR-003 | FRD §2.3; TDD-001 §2.3 | Tech Lead | Database accepts exactly one of simultaneous attempts | Concurrent-insert integration test (RS-001, RS-002) | Confirmed |
| FR-004 | FRD §5.1; TDD-001 §5.1 | Tech Lead | Nine tables with stated constraints and indexes | Migration apply + schema inspection | Confirmed |
| FR-005 | FRD §5.1; TDD-001 §5.1 | Office admin (F-001) | Duplicate label refused while first is live | RS-008 insert test | Confirmed |
| FR-006 | FRD §5.1; TDD-001 §5.1 | Office admin (F-001) | Invalid range refused | Constraint test | Confirmed |
| FR-007 | FRD §5.1; TDD-001 §5.1 | Office admin (F-001) | Duplicate closed day refused | Constraint test | Confirmed |
| FR-008 | FRD §5.1, §5.3; TDD-001 §5.1, §5.3 | Tech Lead; Employee | Exactly one active row per desk-day and per person-day | Concurrent-insert integration test (RS-001, RS-002) | Confirmed |
| FR-009 | FRD §5.1; TDD-001 §5.1 | Tech Lead | Outbox table with `(sent_at, due_at)` index | Schema inspection | Confirmed |
| FR-010 | FRD §5.2; TDD-001 §5.2 | Office admin (F-001) | `removed_at` set; references intact | RS-003 test | Confirmed |
| FR-011 | FRD §4.1; TDD-001 §4.1 | Product Owner | Office row carries IANA zone | RS-004 check | Confirmed |
| FR-012 | FRD §4.2; TDD-001 §4.2 | Product Owner; Employee | Server-computed day identical for any caller zone | RS-004 check; later unit tests (F-013) | Confirmed |
| FR-013 | FRD §4.3; TDD-001 §4.3 | Tech Lead | Timestamps stored UTC | NFR-DATA-001 round-trip test | Confirmed |
| FR-014 | FRD §5.4; TDD-001 §5.4 | Tech Lead; DevOps (F-011) | Forward-only, applies to production-data copy | RS-007 migration test | Confirmed |
| FR-015 | Human answer Batch 1 Q2 | Product Owner | Office row seeded with `Asia/Kolkata` | Post-migration data check | Confirmed |
| FR-016 | FRD §6.1; TDD-001 §6.1 | Tech Lead | Errors as `{code, message}` under `/api/v1` | RS-005 check | Confirmed |
| FR-017 | FRD acceptance; TDD-001 §11 | Developer | Three start together; request reaches PostgreSQL | RS-006 stack-start check | Confirmed |

## Decision Register

| ID | Decision Required | Context and Constraints | Options | Recommendation | Owner | Decision Deadline | Status | Downstream Impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Repository and workspace layout, and package manager | One codebase must yield one deployable image with `api` and `worker` commands (TDD-001 §2); web app and API share the repo | npm / pnpm / yarn workspaces; single-package vs multi-package layout | Multi-package workspace with pnpm or npm workspaces — both satisfy the constraint; exact choice immaterial | Architect | Before build stage | Open – Non-blocking | Developer scaffolding; F-011 image build |
| DEC-002 | Office-time computation mechanism | FR-012 mandates server-side office-time computation with an IANA zone; no library stated | TZDB-backed library (e.g. Luxon or similar) vs hand-rolled conversion | A TZDB-backed library — hand-rolled zone math is a classic defect source | Architect | Before build stage | Open – Non-blocking | Every later date-based endpoint and test (F-002–F-007, F-013) |
| DEC-003 | Seed mechanism for the office row | FR-015 confirmed: one office row with `Asia/Kolkata` from the first migration | Inline in the first migration vs a separate seed step run after migration | Inline in the first migration — matches the confirmed answer's "the first migration includes one office row" | Developer | Before build stage | Open – Non-blocking | F-011 release process (seed must not run twice) |
| DEC-004 | Structured-logging baseline in this run | TDD-001 §9 names structured JSON logs; FRD does not require them here | Include minimal structured logging scaffold now vs defer to F-011 | Include it now — cheap, and later features' log-based metrics assume it | Architect | Before build stage | Open – Non-blocking | F-011 observability; F-012 outbox error logging |
| DEC-005 | Deployment strategy for environments | No strategy stated anywhere; forward-only migrations remove schema rollback; single small user base | Rolling / blue-green / recreate — to be recommended with the constraints recorded | Not made here; DevOps + Architect decide in F-011 | DevOps + Architect | F-011 design | Deferred (owner and stage named) | F-011 environments and release design |

## Assumption Register

| ID | Assumption | Reason | Validation Owner | Validation Deadline | Impact if Incorrect |
| --- | --- | --- | --- | --- | --- |
| ASM-001 | TDD-001 v1.0 (status "Draft for planning") is the agreed technical source of record for this run, as the FRD treats it | The FRD cites it as binding and states "assumptions: none beyond the TDD" | Product Owner (at the Analysis gate) | Analysis gate | If a newer TDD version supersedes it, the schema, stack and rules in this baseline need revision before build |
| ASM-002 | Single office, single tenant | BRD-001 §3 scopes the product to one office; no tenancy model exists | Product Owner | F-001 design | A multi-office future would require `office_id` scoping on more tables and a data-model revision |
| ASM-003 | The office's zone `Asia/Kolkata` is correct for this office's staff | Confirmed by the product owner as the seed value | Product Owner | Before first production release | All day-based rules (09:00 cut-off, 17:00 reminder, 14-day window) shift; the zone is changeable as a data update per the confirmed answer |
| ASM-004 | PostgreSQL 16 and Node.js 22 are available in the development environment | TDD-001 §11 assumes Docker Compose dev stack | Developer | Build stage | Version pinning changes would ripple through the compose file and CI |

## Dependency Register

| ID | Dependency | Type | Owner | Needed By | Status | Impact if Unavailable |
| --- | --- | --- | --- | --- | --- | --- |
| DEP-001 | PostgreSQL 16 (development instance via Docker Compose) | Platform | Developer | Build stage | Available (stated in TDD-001 §11) | No system of record; nothing testable |
| DEP-002 | Node.js 22 runtime | Platform | Developer | Build stage | Available (stated in TDD-001 §2.2) | API service cannot run |
| DEP-003 | Drizzle ORM / Drizzle Kit packages (npm registry) | Third-party package | Developer | Build stage | Available (public registry) | Migration tooling and ORM unavailable; substitute would violate a mandated constraint |
| DEP-004 | Vite, React 19, Fastify packages (npm registry) | Third-party packages | Developer | Build stage | Available (public registry) | Scaffold cannot be built as specified |
| DEP-005 | F-010 (sign-in), F-011 (environments), F-012 (mail worker), F-013 (test harness) | Internal — downstream features that depend on this run | Product Owner | Their own runs | Planned | Not dependencies of this run; this run depends on nothing |

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RSK-001 | The partial unique indexes are built but never truly exercised, leaving the concurrency guarantee unproven until a production race | Medium | High — the product's core fairness rule fails silently | Concurrent-insert tests are an explicit acceptance criterion (RS-001, RS-002) for this run and again in F-013's harness | Developer; QA | Open |
| RSK-002 | Office-time computation bugs (wrong zone handling, DST assumptions) propagate into every date rule | Low — Asia/Kolkata has no daylight saving | High — 09:00 cut-off and 17:00 reminders fire at wrong times | Single TZDB-backed mechanism (DEC-002); time-rule unit tests across zones are mandated in TDD-001 §10 and F-013 | Architect; Developer | Open |
| RSK-003 | Forward-only migrations make a bad schema change expensive to undo | Medium | Medium — schema corrections need new forward migrations | Every migration tested on a copy of production data before release (FR-014); baseline reviewed at gates before data exists | Tech Lead | Open |
| RSK-004 | The unauthenticated API of this run escapes development before F-010 ships | Low | High — unauthenticated access to the system of record | SEC-001 restriction recorded; environments are F-011's scope and include the restriction | DevOps (F-011) | Open |
| RSK-005 | The seeded office zone (`Asia/Kolkata`) is wrong for the actual office | Low | Medium — day-based rules shift; fixable as a data update | Confirmed by product owner (ASM-003); zone changeable without schema change | Product Owner | Open |
| RSK-006 | TDD-001 is still marked "Draft for planning"; a revision could change what this baseline mandates | Low | High — rework of schema and stack | ASM-001 records it as source of record pending gate approval; contradictions would be raised at the Analysis gate | Product Owner | Open |

## Open Questions

### Blocking

None. All three items elicited in Analyser Batch 1 were answered and are recorded as Confirmed (employee-data regime, office seed and zone, deadline/budget). No unanswered item from the mandatory elicitation list remains.

### Non-blocking

- **Accessibility target** (WCAG level or equivalent) for the screens that arrive from F-003 onward — not stated in any source. Owner: UX, at F-003's analysis.
- **Coding standards, linting and review process** — not stated in any source. Owner: Developer with Architect, before build.
- **Package manager and workspace layout** (DEC-001) — owner: Architect, before build.
- **Office-time library choice** (DEC-002) — owner: Architect, before build.
- **Structured-logging scaffold in this run** (DEC-004) — owner: Architect, before build.
- **TDD-001 §12 open questions** (SSO `office-admin` group existence, SMTP relay rate limits at the 17:00 reminder peak, usage-report treatment of pre-09:00 releases) — all concern F-010, F-012 and F-001/F-008 respectively; none affects this run's schema or scaffold. Owners: those features' analyses.

## Readiness Assessment

**Overall rating: Ready for Architecture.** The stack, data model, concurrency rules, time rules, API conventions, seed data and acceptance criteria are all stated in confirmed sources or confirmed by the product owner; the three human answers closed the only gaps that only a user could close; every remaining open item has a named owner and a stage.

| Workstream | Ready / Conditional / Blocked | Evidence | Remaining gap | Owner |
| --- | --- | --- | --- | --- |
| Product and business | Ready | BRD-001 objectives and scope; FRD scope boundaries; three confirmed human answers | None for this feature | Product Owner |
| UX | Ready (not applicable this run) | Shell only; screens are F-001–F-007 | Accessibility target for later screens | UX (F-003) |
| Architecture | Ready | TDD-001 §2 architecture, §5 data model, §6 conventions; mandated stack table | DEC-001–DEC-004 (all owned, non-blocking) | Architect |
| Data | Ready | Nine-table model with constraints and indexes; seed confirmed; PostgreSQL 16 mandated | None | Architect / Developer |
| Security | Ready | No auth in scope (F-010); data regime confirmed as none; secrets pattern stated | F-010's authorisation build; SEC-004 practice at code review | Security review at F-010 |
| Development | Ready | Mandated stack and runtime versions; DoD equals the FRD acceptance criteria | Coding standards (non-blocking) | Developer |
| QA | Ready | Seven acceptance criteria with observable outcomes; RS-001–RS-008 give concrete checks; harness deferred to F-013 by design | Test harness (owned by F-013) | QA (F-013) |
| Infrastructure and DevOps | Ready | Dev-only scope; deployment constraints recorded for F-011 | Deployment strategy (DEC-005, deferred to F-011) | DevOps (F-011) |
| Migration | Ready | Not applicable — greenfield first baseline; forward-only policy set | None | Tech Lead |
| Operations | Ready | Nothing operational until F-011; TDD-001 §9 posture recorded as F-011 target | SLOs, runbooks, ownership (F-011) | Operations (F-011) |

## Delivery Workstreams and Todo List

- **Business analysis** — carry FR-001–FR-017, BR-001–BR-009 and RS-001–RS-008 into decomposition unchanged; keep the confirmed seed and regime answers attached to their IDs.
- **UX** — nothing in this run; pick up the accessibility target question at F-003.
- **Architecture** — resolve DEC-001–DEC-004; confirm the schema realises FR-004–FR-009 exactly; keep the one-image/two-process shape buildable.
- **Security** — review SEC-001–SEC-005 at design; hold the authorisation burden for F-010.
- **Data** — confirm the Drizzle Kit baseline matches TDD-001 §5.1 field for field, including both partial unique indexes and the `(day, status)` index; inline seed per DEC-003.
- **Development** — scaffold web app, API service, compose file; implement the seed and the server-side office-time mechanism; satisfy every acceptance criterion and reference scenario.
- **Testing** — execute the six-point acceptance evidence in Testing and Acceptance Strategy; leave the harness itself to F-013.
- **DevOps** — nothing to deploy in this run; carry TDD-001 §11 constraints into F-011.
- **Migration** — none (greenfield); enforce the forward-only discipline from the first migration onward.
- **Operations** — pick up at F-011 with the observability posture recorded above.

## Handoff Contract

- **Product / BA** — the functional baseline (FR table), scope boundaries matching the FRD, the three confirmed human answers, and the traceability from every requirement to its source and acceptance criterion.
- **UX** — the shell-only boundary, the 360 px responsive baseline and browser-support record, and the open accessibility-target question with its owner.
- **Architect** — the mandated technology table, architecture-driving constraints (one migration tree, database-enforced rules, outbox-as-queue, one image), the open decisions DEC-001–DEC-004 with recommendations, and the scale envelope.
- **Security** — the confirmed data classification (SEC-002), the no-auth boundary (SEC-001), the secrets pattern (SEC-003) and the deferred authorisation model (SEC-005).
- **Developer** — confirmed behaviour in seventeen FRs, nine business rules, eight reference scenarios to demonstrate, the Definition of Done equal to the FRD's acceptance criteria, and the dev-startup journey.
- **QA** — traceable acceptance criteria, RS-001–RS-008 as executable checks, the six-point validation plan for this run, and the deferred harness and load-test obligations with their owning features.
- **DevOps** — the dev-environment definition, the configuration-by-environment-variables pattern, the deployment constraints and data-rollback limitation that F-011's release design must respect.
- **Operations** — the deferred operational posture (logging, metrics, backups) with its owning stage, and the schema obligations (outbox, audit_event) later features must honour transactionally.

