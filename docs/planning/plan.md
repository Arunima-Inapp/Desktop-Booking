# Desk Booking — feature plan

Twelve features that let staff of one office book a desk for a day, give it up again, and let the office admin keep the office and its closed days current. Five of them set up the project the other seven build on. Planned from `BRD-001` (Desk Booking — Business Requirements Document, version 1.1) and `TDD-001` (Desk Booking — Technical Design Document, version 1.0).

**Every estimate in this plan is IRIS run time only.** It counts the pipeline's own stages, on a continuous clock, and excludes approval waits, working hours, team size and time zones.

## Mode

**`new`.** The repository holds no `docs/planning/plan.json`, no spec under `openspec/specs/` (the folder does not exist), and no source code — only an empty `README.md`. There is no baseline to plan against and no existing plan to add to, so this is a first plan for a new project.

## Setup features

Five setup FRDs record the technical design's statements; none chooses technology that the sources do not name.

| Feature | Sets up |
|---|---|
| F-009 Project scaffold, API service and database | The React 19 and Vite web app, the Node.js 22 Fastify API with Drizzle ORM, PostgreSQL 16 with the full data model and partial unique indexes, the forward-only Drizzle migration baseline, the `/api/v1` conventions, and server-side office time with UTC timestamps. |
| F-010 Sign-in, session and the security baseline | OIDC sign-in through the company SSO, the 8-hour session cookie, the person upserted from token claims, the admin role read from the existing `office-admin` group (questions.md Q6), 403 for employees on admin endpoints, CSRF checks and signed-in-person scoping. |
| F-011 Environments, deployment and operations | One container image running api and worker, migrations as a release step, configuration by environment variables, development, staging and production, structured logs, metrics and daily backups. |
| F-012 Outbox email dispatch and the mail worker | The worker's 30-second dispatch loop, `FOR UPDATE SKIP LOCKED`, retries with backoff, the reminder check, and at-least-once sending through the company SMTP relay. |
| F-013 Test harness and automated checks | Unit tests for office time across time zones, API integration tests with a real PostgreSQL container and the two concurrency cases, Playwright end-to-end tests with a test SMTP server, and the 300-desk, 200-user load test. |

F-001 is the first business feature; it and the other feature FRDs depend on the setup features whose output they use.

## Features by wave

| Wave | Feature | Kind | Size / risk | Days | Earliest done by day |
|---|---|---|---|---|---|
| 1 | F-009 Project scaffold, API service and database | setup | L / Standard | 1 | day 1 |
| 2 | F-010 Sign-in, session and the security baseline | setup | M / High | 1 | day 2 |
| 2 | F-011 Environments, deployment and operations | setup | S / Standard | 1 | day 2 |
| 2 | F-012 Outbox email dispatch and the mail worker | setup | S / High | 1 | day 2 |
| 3 | F-001 Set up the office floors and desks | feature | M / Standard | 1 | day 3 |
| 3 | F-013 Test harness and automated checks | setup | S / Standard | 1 | day 3 |
| 4 | F-002 Manage closed days, then see the floor and book a desk | feature | L / High | 2 | day 5 |
| 5 | F-004 Give up a reservation before the cutoff | feature | S / Standard | 1 | day 6 |
| 5 | F-005 See my own reservations | feature | S / Standard | 1 | day 6 |
| 5 | F-006 Take a desk out of use and tell anyone affected | feature | S / High | 1 | day 6 |
| 6 | F-007 Remind people the day before and let them give the desk up | feature | S / Standard | 1 | day 7 |
| 6 | F-008 Record who did what and when | feature | S / Standard | 1 | day 7 |

Days are each feature's own duration, not the days of the features it depends on. "Earliest done by day" follows the dependency chain alone; it is not a schedule and assumes nothing about who does the work.

## Dependencies

| Feature | Depends on | Because it uses |
|---|---|---|
| F-009 | — | — |
| F-010 | F-009 | the API service, the person table and the configuration pattern |
| F-011 | F-009 | the API service, the migration baseline and the database connection |
| F-012 | F-009 | the outbox table, the API service and the server clock |
| F-001 | F-009, F-010 | the data model and its indexes; the signed-in person and admin role |
| F-013 | F-009, F-010 | the running service and sign-in, so end-to-end tests can act as either role |
| F-002 | F-001, F-009, F-010, F-012 | floors and desks; the indexes and office time; the admin gate; the outbox for notices |
| F-004 | F-002 | reservations and the availability a freed desk returns to |
| F-005 | F-002 | reservations and the signed-in person's identity |
| F-006 | F-001, F-002, F-012 | desks and the admin gate; reservations and availability; the outbox for outage notices |
| F-007 | F-002, F-004, F-012 | reservations; the release action and its 09:00 cutoff; the outbox and its reminder check |
| F-008 | F-001, F-002, F-004, F-006 | the layout changes, reservations, releases, outages and closed days it records |

F-002 merges what were two features in the first draft: TDD-001 §6.3 makes closing a day cancel the reservations on it, so closed days and booking change the same records and cannot be separated by a one-way dependency. The withdrawn FRD for the separate booking feature is kept as a note at `docs/planning/features/F-003-see-a-floor-for-a-day-and-book-a-desk/frd.md` and is not referenced by `plan.json`. Every other feature keeps its original number.

## Coverage

All 21 requirements of `BRD-001` and all 38 requirements of `TDD-001` are planned, and none is met by existing code because no code exists (`existing[]` is empty).

- BRD §3.1–3.5 (scope), §5.1–5.11 (business requirements), §6.1–6.3 (non-functional) and §8.1–8.2 (assumptions) are recorded as individual sections so each is cited and verified on its own. §1, §2, §4 and §7 hold no requirements to build; they shaped the features and are not carried into `plan.json`.
- TDD §2, §3, §4, §5, §6, §7, §9, §10 and §11 contribute the setup statements and the cross-cutting NFRs. §1 (purpose) and §12 (open questions) hold no requirements.
- Cross-cutting NFRs are anchored once: §6.1, §6.2 and TDD §9.4, §9.5, §9.6 in F-002, where the floor view is measured; §6.3 in F-001, which owns the admin gate; TDD §9.7 in F-008; TDD §9.2 and §9.3 in F-011. FRDs that run on the same rules state that the anchor applies to them too.
- The TDD's `GET /admin/usage` endpoint and `/admin/usage` screen (TDD §6.3 and §8) are deliberately **not** planned: the Product Owner confirmed record-only after the conflict was found (questions.md Q2 and Q5). This is a documented deviation from the TDD, not an omission.

## Waived questions

None. Six questions were asked and all six were answered; they are logged with their answers and times in [`questions.md`](./questions.md). Q3 and Q4 brought the TDD into the plan after the first draft, Q5 resolved the usage-report conflict, and Q6 resolved the SSO group question.

## Verdict

**ready.**
