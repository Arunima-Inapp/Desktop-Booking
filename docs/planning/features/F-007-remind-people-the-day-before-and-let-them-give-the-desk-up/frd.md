# F-007: Remind people the day before and let them give the desk up

At 17:00 office time on the day before each reservation that still stands, the person gets an email carrying a link that gives the desk up, working to the same 09:00 cutoff as anywhere else.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 6 | must | S / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §5.9: Staff receive a reminder email at 17:00 the day before each reservation, from which they can give the desk up under the same 09:00 rule.

## Source requirements

- BRD-001-R014

## Why these belong together

- The reminder and the release it offers are one flow: the email's whole purpose is that release, and a release reached from an email cannot be built or tested apart from the email that carries the link.
- "Under the same 09:00 rule" is F-004's cutoff, reused rather than reimplemented — a second copy of the rule is exactly the defect this grouping avoids.
- Queueing at booking time, checking that the reservation still stands at 17:00, and sending are one scheduled flow; TDD-001 §7.3 puts the check in the worker itself, so it cannot be placed in a separate FRD.

## Acceptance criteria

- Booking a reservation queues a reminder for 17:00 office time on the previous day.
- At that time, if the reservation still stands, its holder receives an email naming the desk and the day.
- The email carries a release token that works until 09:00 office time on the reservation day and is refused after it, with the reason.
- Giving up from the email frees the desk for others immediately, exactly as giving up in the app does.
- A reservation that no longer stands produces a reminder row that is marked sent without an email.
- The 17:00 and 09:00 moments are evaluated in office time on the server, not on the device.
- A duplicate send is tolerable; a missing reminder for a reservation that stood at 17:00 is not.

## Applicable NFRs

- TDD-001 §4.2: the 17:00 reminder is computed in office time on the server.
- BRD-001 §6.2 / TDD-001 §9.6: browser support applies to the page the emailed link opens; it is verified in F-002.

## Out of scope

- The desk-unavailable email: F-006.
- The worker that dispatches the queued reminder: F-012 provides it.
- A general notification preference centre: no requirement states one.
- Building the 09:00 rule: F-004 owns it and this FRD reuses it.

## Depends on

- F-002: uses reservations and their day.
- F-004: uses the release action and its 09:00 cutoff, which the email's link must honour.
- F-012: uses the outbox and the reminder check in the worker.

## Provides

- The 17:00 day-before reminder email and its release link.

## Estimate evidence

- Signals: 1 requirement, 1 entity changed (the queued reminder), 1 contract (queue a reminder when a reservation is made), 1 reminder event, 3 dependencies (F-002, F-004, F-012).
- Existing code: none — the repository holds no source.
- Assumptions: the company SMTP relay is available; the release-token secret is configured in F-011.

## Verdict

ready
