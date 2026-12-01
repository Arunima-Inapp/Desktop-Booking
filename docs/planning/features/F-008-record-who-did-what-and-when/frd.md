# F-008: Record who did what and when

Every reservation, release, outage, closed-day and layout change is recorded with who made it and when, in the same transaction as the change, so the facilities manager can report on usage from that record. This plan builds the record only.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 6 | must | S / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §5.11: Every reservation, release and change to the office layout is recorded with who made it and when, so the facilities manager can report on usage.
- TDD-001 §9.7: Every reservation, release, outage, closed-day and layout change writes an audit_event in the same transaction as the change.

## Source requirements

- BRD-001-R016
- TDD-001-R031

## Why these belong together

- The record has one shape and is written by the flows that change data — reserving, releasing, a desk going out of use, closing a day, and a layout change — so splitting it would produce inconsistent records of the same kind of event.
- TDD-001 §9.7 puts the write in the same transaction as the change, so the record cannot be added later to an existing change: it has to be in each flow when that flow is written.
- There is no screen in this FRD: the Product Owner chose record-only (questions.md Q5), so nothing here is user-visible and the UI Design stage does not apply.

## Acceptance criteria

- Making a reservation writes one audit_event naming the person, the desk, the floor, the day and the moment.
- Giving a reservation up writes one audit_event naming the person, the reservation and the moment.
- A desk going out of use, a closed day being set, and a floor, desk or holiday being added, renamed or removed each write one audit_event naming the admin and the moment.
- Each event is written in the same transaction as the change it describes: a rolled-back change leaves no event, and a committed change always has one.
- Each record's moment is stored as a UTC timestamp and rendered in office time, consistent with TDD-001 §4.
- Nothing in the product rewrites or deletes a record once written, and no screen is built that exposes or exports them.

## Applicable NFRs

- TDD-001 §9.7: the audit write and its same-transaction rule.
- BRD-001 §6.3: only office admins may change the layout or the holiday list; those actions already sit behind the gate from F-001.

## Out of scope

- Any usage report, dashboard or export: the Product Owner chose record-only over the TDD's GET /admin/usage endpoint and /admin/usage screen (questions.md Q5). Reading the record is the facilities team's own work.
- Recording reads, page views or failed attempts: §5.11 and TDD-001 §9.7 list changes that succeeded, not attempts.

## Depends on

- F-001: uses the layout changes and the signed-in admin's identity.
- F-002: uses reservations, releases and closed-day changes.
- F-004: uses releases.
- F-006: uses the desk going out of use.

## Provides

- An audit event for every reservation, release, outage, closed-day and layout change, with who, when and the before and after values.

## Estimate evidence

- Signals: 2 requirements, 1 entity changed (audit event), 1 contract (write an audit event), 4 dependencies (F-001, F-002, F-004, F-006).
- Existing code: none — the repository holds no source.
- Assumptions: the audit_event table and its transaction boundary are stated in TDD-001 §5.1 and §9.7.

## Verdict

ready
