# F-005: See my own reservations

Staff see the desks they have reserved from today on and everything from the last 30 days, and nothing of anyone else's.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 5 | must | S / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §5.7: Staff see the desks they have reserved, upcoming and for the last month, and only their own.

## Source requirements

- BRD-001-R012

## Why these belong together

- Upcoming and the last 30 days are one list read with one boundary rule: the same rule decides what is upcoming and what has fallen out of the month, so splitting them would duplicate the decision.
- "Only their own" is a limit on that same read, enforced by the service on the signed-in person, and cannot be tested apart from it.
- This FRD only reads reservations; it changes none, which is why it depends on F-002 rather than being part of it.

## Acceptance criteria

- A signed-in person sees the desks they have reserved from today on, and their reservations from the last 30 days.
- Nothing belonging to another person appears in the list, and the service refuses to return another person's reservations.
- A reservation that was given up is no longer shown as held, and one for a day in the past 30 days still appears.
- Dates and day boundaries are shown in office time.

## Applicable NFRs

- BRD-001 §6.2 / TDD-001 §9.6: browser support applies to this screen; it is verified in F-002.
- TDD-001 §3.5: reservation queries are scoped to the signed-in person unless the caller is an admin endpoint.

## Out of scope

- Giving a reservation up from the list: F-004 provides the action, reused here if the person chooses it.
- Any view across other people, including a facilities usage report: the Product Owner chose record-only (questions.md Q5), and F-008 builds that record with no report surface.

## Depends on

- F-002: uses reservations and the signed-in person's identity.

## Provides

- The signed-in user's own reservations, upcoming and for the last 30 days.

## Estimate evidence

- Signals: 1 requirement, 1 contract (own reservations), 1 screen, 1 dependency (F-002).
- Existing code: none — the repository holds no source.
- Assumptions: none beyond the sources; the 30-day window and the signed-in-person scoping are stated in BRD-001 §5.7 and TDD-001 §3.5.

## Verdict

ready
