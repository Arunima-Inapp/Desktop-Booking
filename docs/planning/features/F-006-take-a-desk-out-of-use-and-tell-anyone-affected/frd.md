# F-006: Take a desk out of use and tell anyone affected

The office admin marks a desk unusable for a period, for example during a repair, seeing first whose reservations it will cancel. Everyone affected is emailed, and the desk stays in the office as unavailable rather than disappearing.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 5 | must | S / High | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §5.3: A desk can be unusable for a period, for example during repair; everyone who was relying on that desk for the period is told by email and is not left believing they still have it; a desk people rely on in the future does not simply disappear from the office.
- BRD-001 §8.2: The company's email service can be used to send notifications and reminders.

## Source requirements

- BRD-001-R008
- BRD-001-R021

## Why these belong together

- Marking the period, finding the reservations inside it and emailing those people are one flow: the email cannot be composed without the period, and the period would leave people believing they still have the desk without the email.
- TDD-001 §9.5 says outage changes lock the affected reservation rows, and §9.7 requires the outage and its cancellations to be recorded in one transaction — so the change and the notification are decided together.
- The guard on removing a desk is the same desk lifecycle and the same set of affected reservations, so it is tested by the same scenarios.
- The email service (§8.2) is used by this flow and is the assumption that would change it if wrong, so it is recorded here.

## Acceptance criteria

- An office admin sees whose reservations a desk outage would cancel before confirming it.
- An office admin marks a desk unusable for a date range; the desk shows as unusable for each day inside the range.
- Everyone who held that desk inside the range receives an email naming the desk and the period, queued to the outbox as part of the same change.
- On the same change, those reservations no longer stand and their holders no longer see that desk as theirs.
- The desk itself remains in the office and visible as unusable; it is not deleted.
- Removing a desk that people hold reservations for in the future is refused rather than silently dropping those reservations.
- A period that touches no reservation produces no email and still marks the desk unusable.

## Applicable NFRs

- BRD-001 §6.3: only office admins may change the office layout; this action is subject to the gate from F-001.
- BRD-001 §6.2 / TDD-001 §9.6: browser support applies to the admin screen; it is verified in F-002.
- TDD-001 §7.4: the outage notice must not be lost, even at the cost of a duplicate send.

## Out of scope

- The day-before reminder email: F-007.
- The worker that sends queued mail: F-012 provides it.
- Repair tracking or a reason log beyond what §5.11 requires, which F-008 records.
- Notifying anyone other than the people whose reservations fall in the period: no requirement states one.

## Depends on

- F-001: uses desks, and the admin-only gate with the signed-in admin's identity.
- F-002: uses reservations and the availability model, since an unusable desk is one more state that availability carries.
- F-012: queues the outage notices the change produces.

## Provides

- Unavailable periods per desk, with their reservations cancelled in the same transaction.
- The outage notice email to everyone affected.
- Removal refused while a desk is still held in the future.

## Estimate evidence

- Signals: 2 requirements, 1 entity changed (desk outage, plus the affected reservations), 1 contract (mark a desk unusable), 1 notification event, 1 screen, 3 dependencies (F-001, F-002, F-012).
- Existing code: none — the repository holds no source.
- Assumptions: the company SMTP relay is available; its rate limits are unknown (TDD-001 §12), which is the FRD's main risk.

## Verdict

ready
