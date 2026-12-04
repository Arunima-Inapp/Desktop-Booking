# F-009: Project scaffold, API service and database

The repository builds and runs: a React and TypeScript web app, a Fastify API service in TypeScript, and a PostgreSQL 16 database created by a forward-only migration baseline that holds the whole data model. Office time is stored with the office and computed on the server.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| setup | 1 | must | L / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- TDD-001 §2.1: The web app is React 19 with TypeScript and Vite, responsive from 360 px wide.
- TDD-001 §2.2: The API service is Node.js 22 with Fastify, TypeScript and Drizzle ORM, holding the REST API, authorisation, all business rules, and the audit log and outbox writes.
- TDD-001 §2.3: PostgreSQL 16 is the system of record, and its constraints enforce the one-desk and one-person-per-day rules.
- TDD-001 §4.1: The office time zone is stored in office.time_zone as an IANA name.
- TDD-001 §4.2: A reservation's day is a date in office time; today, the 14-day window, the 09:00 cut-off and the 17:00 reminder are computed in office time on the server, never in the browser.
- TDD-001 §4.3: The server clock is UTC and all timestamps are stored as timestamptz.
- TDD-001 §5.1: The data model is office, floor, desk, desk_outage, closed_day, person, reservation, audit_event and outbox, with the stated constraints and indexes.
- TDD-001 §5.2: Floors and desks are soft-deleted with removed_at, so past reservations and audit events keep their references.
- TDD-001 §5.3: The two partial unique indexes on reservation are the concurrency guarantee: of two simultaneous attempts for the same desk or the same person on the same day, the database accepts exactly one.
- TDD-001 §5.4: Migrations are managed with Drizzle Kit; each is forward-only and tested on a copy of production data before release.
- TDD-001 §6.1: All endpoints are under /api/v1, JSON in and out, and errors use a code and a message.

## Source requirements

- TDD-001-R001
- TDD-001-R002
- TDD-001-R003
- TDD-001-R013
- TDD-001-R014
- TDD-001-R015
- TDD-001-R016
- TDD-001-R017
- TDD-001-R018
- TDD-001-R019
- TDD-001-R020

## Why these belong together

- The API service, the database and the migration baseline cannot be shown working apart: a migration with no service to apply it to, or a service with no schema, is not testable on its own.
- The data model, the soft-delete rule and the partial unique indexes are one migration baseline — the two indexes are what make the one-desk and one-person-per-day rules true, so they are built with the tables they constrain rather than later.
- The office record, its time zone and the UTC storage rule are one decision about time that every later query depends on; splitting the table from the rule would leave the office-time computation without a source of the zone.
- The /api/v1 conventions are set once here, because every contract built afterwards is shaped by them.

## Acceptance criteria

- The web app, the API service and the database start together in development and serve a request that reaches PostgreSQL and returns.
- The migration baseline creates office, floor, desk, desk_outage, closed_day, person, reservation, audit_event and outbox, with the stated constraints and indexes.
- Two simultaneous inserts for the same desk and day, or the same person and day, leave exactly one active row, refused by the database rather than by application code.
- Removing a floor or a desk sets removed_at and leaves past references intact.
- The office row carries an IANA time zone, and a day computed on the server is the same day for a caller in any time zone.
- Timestamps are stored in UTC, and API errors come back as a code and a message under /api/v1.
- Migrations run forward only and can be applied to a copy of production data.

## Applicable NFRs

- TDD-001 §9.4 and §9.5: the performance and concurrency design depends on the indexes this FRD creates; they are verified in F-002.

## Out of scope

- Sign-in and sessions: F-010.
- Environments and deployment: F-011.
- The email worker: F-012.
- The test harness: F-013.
- Business endpoints and screens: they belong to the features that use them.

## Depends on

- Nothing. It is the first FRD and every other one depends on it.

## Provides

- The React 19 and Vite web app, responsive from 360 px.
- The Node.js 22 Fastify API service with Drizzle ORM.
- PostgreSQL 16 with the full data model and the partial unique indexes.
- The Drizzle Kit migration baseline, forward-only.
- office.time_zone, server-side office-time computation and UTC storage.
- The /api/v1 JSON conventions.

## Estimate evidence

- Signals: 11 requirements, 9 tables in the data model, 1 schema migration tree, 1 contract (the /api/v1 conventions).
- Existing code: none — the repository holds no source.
- Assumptions: none beyond the TDD; the stack, database and migration tool are all stated in TDD-001 §2 and §5.

## Verdict

ready
