# F-002: Manage closed days, then see the floor and book a desk

The office admin maintains the office's public holidays, and closing a day also releases anyone who held a desk on it, telling them. Staff pick a bookable day, see the whole floor with each desk free, taken, theirs or unusable, narrow it by equipment and position, and take one desk — one per person per day, and never two people on one desk, even at the same moment.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 4 | must | L / High | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §3.2: Desks are used for whole days, never part of a day.
- BRD-001 §3.3: The product is a web app used on desktop and phone browsers.
- BRD-001 §3.4: Out of scope — meeting rooms, half-day or hourly use, several offices, parking, calendar integration and sign-in.
- BRD-001 §5.4: Staff reserve a specific desk for a specific day up to two weeks ahead; one person holds at most one desk per day; a desk is held by at most one person per day even when two take it at the same moment, and the person who loses is told the desk was just taken and can choose another.
- BRD-001 §5.5: When choosing, staff see the whole floor for that day with each desk free, taken or unusable, and can narrow the free desks by equipment and position.
- BRD-001 §5.6: The office is closed at weekends and on public holidays; the admin maintains the holiday list; no desk can be reserved for a closed day.
- BRD-001 §5.10: All times in these rules are the office's own time zone, not the time zone of the person's device.
- BRD-001 §6.1: Viewing a floor for a day takes no more than 2 seconds for an office of up to 300 desks.
- BRD-001 §6.2: Works on current Chrome, Edge, Safari and Firefox, at phone width and above.
- TDD-001 §9.4: Performance — the floor-day query is indexed on (day, status), responses for 300 desks stay under 50 KB, with a target of p95 under 500 ms on the API and under 2 s to render.
- TDD-001 §9.5: Concurrency is handled by the partial unique indexes, with no application-level locks for reservations; outage and closed-day changes lock the affected reservation rows.
- TDD-001 §9.6: Browser support — the last two versions of Chrome, Edge, Safari and Firefox, tested at 360, 768 and 1280 px.

## Source requirements

- BRD-001-R002
- BRD-001-R003
- BRD-001-R004
- BRD-001-R009
- BRD-001-R010
- BRD-001-R011
- BRD-001-R015
- BRD-001-R017
- BRD-001-R018
- TDD-001-R028
- TDD-001-R029
- TDD-001-R030

## Why these belong together

- The floor-for-a-day view and the act of taking a desk from it change the same availability: what the screen shows as free is exactly what a claim turns into taken, so neither works without the other.
- The closed-day list and booking are one piece of work because TDD-001 §6.3 makes closing a day cancel the active reservations on it — closing a day changes reservations, and booking reads the closed-day list. Split into two FRDs, each would depend on the other.
- The exclusive claim is only true because the closed-day and reservation writes share one transaction boundary with the partial unique index that refuses the loser; that cannot be verified by looking at either half.
- The two-week window, the office-time rule (§5.10) and the whole-day unit (§3.2) are the same date arithmetic for the calendar, the view and the claim.
- The 2-second bound (§6.1, TDD-001 §9.4), the browser support (§6.2, TDD-001 §9.6) and the no-application-locks rule (TDD-001 §9.5) are measured on precisely these two screens, so they belong with them.
- The exclusions in §3.4 keep the day the unit of the flow: half-day use, other offices and calendar integration would each change the same availability model, so they are recorded here as deliberately absent.

## Acceptance criteria

- The bookable days offered exclude weekends, closed days, past days and anything beyond today plus 14 days, computed in office time on the server, not in the browser.
- Staff open a day and see every desk on the floor as free, taken, theirs, or unavailable, and never see who holds a taken desk.
- Free desks can be narrowed by monitor, standing desk and window seat, and the narrowed set is correct for the chosen day.
- A desk is taken for a specific day within the window; a day outside it is refused as not bookable, with the reason.
- A second reservation for the same person on the same day is refused as already reserved.
- Two claims on the same desk at the same moment leave exactly one holder; the other person is told the desk was just taken, the floor refreshes, and they can choose another.
- A day that is closed cannot be booked, and the refusal says the office is closed.
- An office admin replaces the closed-day list for a year.
- Closing a day that already has reservations cancels them, and each affected person is queued a notice naming the desk and the day; the reservations are cancelled in the same transaction as the closed day.
- A floor of 300 desks renders within 2 seconds, with a p95 API response under 500 ms and under 50 KB of payload.
- The view and the booking work in the last two versions of Chrome, Edge, Safari and Firefox, at 360, 768 and 1280 px.

## Applicable NFRs

- BRD-001 §6.1 and TDD-001 §9.4: the 2-second floor view, with its own performance test and load test (F-013).
- BRD-001 §6.2 and TDD-001 §9.6: browser support.
- BRD-001 §6.3: only office admins may change the layout or the holiday list; the closed-day screen sits behind F-001's gate.

## Out of scope

- Giving a reservation up: F-004.
- Seeing one's own reservations: F-005.
- Desks out of use for a repair, and the outage notice: F-006.
- Reminders: F-007.
- Recording the changes for the facilities manager: F-008.
- The usage report endpoint and screen TDD-001 §6.3 and §8 describe: the Product Owner chose record-only (questions.md Q5), so no report surface is planned.
- Meeting rooms, half-day or hourly use, other offices, parking, calendar integration and sign-in: excluded by §3.4.

## Depends on

- F-001: uses floors and desks with their labels and attributes.
- F-009: uses the data model, the partial unique indexes and server-side office time.
- F-010: uses the signed-in person and the admin role.
- F-012: uses the outbox to queue the reminder a booking creates and the notice a closed day sends.

## Provides

- The closed-day list and the closed-or-open answer for any date in office time.
- Reservations: one person, one desk, one day.
- The floor-for-a-day view with free, taken, mine and unavailable desks, and the equipment filters.
- The two-week window, the one-desk-per-person-per-day rule and the exclusive claim.
- A closed day that cancels the reservations on it in the same transaction.

## Estimate evidence

- Signals: 12 requirements, 2 entities changed (reservation, closed day), 4 contracts (calendar, floor for a day, claim a desk, closed-day maintenance), 2 screens, 2 FRD-specific NFRs (2-second floor view with its own performance test, browser support), 4 dependencies (F-001, F-009, F-010, F-012).
- Existing code: none — the repository holds no source.
- Assumptions: none beyond the sources; TDD-001 §5.3 and §6.2 fix how the loser of a simultaneous claim is refused, and the shared live state is the FRD's main risk.

## Verdict

ready
