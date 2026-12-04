# F-013: Test harness and automated checks

The project's own tests run and prove the parts that are easy to get wrong: the office-time rules across time zones and daylight saving, two simultaneous claims on one desk and on one person, the end-to-end flows including an outage email, and the floor view under load.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| setup | 3 | must | S / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- TDD-001 §10.1: Unit tests cover the time rules — bookable days, cut-off, reminder time — across time zones and daylight-saving changes.
- TDD-001 §10.2: API integration tests run against a real PostgreSQL container, including two concurrent reservations for one desk and for one person on one day.
- TDD-001 §10.3: End-to-end tests with Playwright cover reserving, releasing before and after 09:00, and an outage cancelling a reservation and producing its email, captured by a test SMTP server.
- TDD-001 §10.4: A load test covers the floor view with 300 desks and 200 concurrent users.

## Source requirements

- TDD-001-R032
- TDD-001-R033
- TDD-001-R034
- TDD-001-R035

## Why these belong together

- The four layers share one harness: the containerised PostgreSQL, the test SMTP server and the ability to set the server clock are used by the integration, end-to-end and load tests alike, and none of them runs before that harness exists.
- The concurrency and time-zone tests cannot be expressed as unit tests of the business rules alone, which is why the same FRD carries the runner that can start a database and two simultaneous requests.
- Later features add tests to this harness rather than build their own, so it is completed once, before the features that lean on it.

## Acceptance criteria

- One command runs unit, integration, end-to-end and load tests, and reports pass or fail for each.
- Unit tests for the time rules pass for several time zones and across a daylight-saving boundary.
- Integration tests run against a real PostgreSQL container and reproduce both concurrency cases: two claims on one desk, and two on one person for the same day — each leaving exactly one active reservation.
- End-to-end tests reserve, release before and after 09:00, and take a desk out of use, with the resulting email captured by a test SMTP server.
- The load test drives the floor view with 300 desks and 200 users and reports latency.

## Applicable NFRs

- TDD-001 §9.4: the load test verifies the performance target this harness measures.

## Out of scope

- A CI service that would run these tests automatically: no source names one.
- The tests of later features: they are added to this harness by the FRD that owns the behaviour.

## Depends on

- F-009: uses the API service, the migration baseline and the database.
- F-010: uses sign-in, so end-to-end tests can act as an employee and as an admin.

## Provides

- Unit tests for the time rules across time zones and daylight saving.
- API integration tests against a real PostgreSQL container, including concurrency.
- Playwright end-to-end tests with a test SMTP server.
- A load test of the floor view at 300 desks and 200 users.

## Estimate evidence

- Signals: 4 requirements, 2 dependencies (F-009, F-010).
- Existing code: none — the repository holds no source.
- Assumptions: the test tooling is Playwright for end-to-end and containers for PostgreSQL, both stated in TDD-001 §10 and §11; no CI runner is named, so nothing beyond the local command is planned.

## Verdict

ready
