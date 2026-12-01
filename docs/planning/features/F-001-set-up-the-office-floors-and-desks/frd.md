# F-001: Set up the office floors and desks

The office admin records the office's floors and each floor's desks with their short labels, equipment and position, and keeps them current as the office changes. Only an office admin can change them, and no two desks on a floor share a label.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 3 | must | M / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §3.1: One office only.
- BRD-001 §3.5: Sign-in is not built — the app uses the company's existing single sign-on, and every user already has a name, an email and a role.
- BRD-001 §5.1: The office is organised into floors, each floor has desks with a short label such as "2-14", and desks differ in equipment and position — staff care mainly about a monitor, a standing desk and a window seat.
- BRD-001 §5.2: The office admin keeps the floors and desks up to date by adding, renaming and removing them, and two desks on the same floor never share a label.
- BRD-001 §6.3: Only office admins can change the office layout or the holiday list.
- BRD-001 §8.1: Single sign-on already provides each user's name, email and whether they are an office admin.

## Source requirements

- BRD-001-R001
- BRD-001-R005
- BRD-001-R006
- BRD-001-R007
- BRD-001-R019
- BRD-001-R020

## Why these belong together

- Recording a floor and recording the desks on that floor change the same office layout: a desk's label is unique only within its floor, so neither can be modelled or validated alone.
- The unique-label rule (§5.2) cannot be enforced or tested without the desk records it constrains, and the one-office constraint (§3.1) is what makes a floor label unambiguous.
- The admin-only rule (§6.3) is checked on the very actions that add and rename desks, so the admin role from single sign-on (§3.5, §8.1) is exercised by the same flow rather than by a separate piece of work.
- Removing a desk here is a soft delete, so the reservations and audit events F-006 and F-008 write keep pointing at a desk that still exists — the rule that makes removal safe belongs to this flow.

## Acceptance criteria

- An office admin adds a floor, and adds to it desks with labels such as "2-14", each marked with its equipment and position (monitor, standing desk, window seat).
- Adding or renaming a desk to a label already used on that floor is refused with a label-taken error naming the clash.
- A floor with desks on it cannot be removed until those desks are removed.
- Removing a floor or a desk sets its removal time and leaves it readable for past reservations and audit records; it does not erase history.
- A user who is not an office admin is refused the maintenance actions by the service with 403, not merely by a hidden button.
- The signed-in user's name, email and admin flag come from the existing single sign-on; the product has no sign-in or password screen of its own.

## Applicable NFRs

- BRD-001 §6.3: Only office admins can change the office layout or the holiday list.
- BRD-001 §6.2: browser support (Chrome, Edge, Safari, Firefox, phone width and above) applies to these screens too; it is verified in F-002.

## Out of scope

- The holiday list, and closing a day: F-002.
- Desk outages and their emails: F-006.
- Who may hold a desk: F-002.
- Sign-in itself: F-010 provides the session, and the BRD excludes building sign-in.

## Depends on

- F-009: uses the data model, the API service and the partial indexes that carry the label rule.
- F-010: uses the signed-in person and the office-admin role.

## Provides

- Floors and desks, with labels unique per floor and soft-deleted by removal time.
- Desk attributes: monitor, standing desk, window seat.
- The admin-only gate that F-002 and F-006 apply to their own admin actions.

## Estimate evidence

- Signals: 6 requirements, 2 entities changed (floor, desk), 1 contract (floor and desk maintenance), 1 screen, 1 admin-only rule with its own test (+2 security), 2 dependencies (F-009, F-010).
- Existing code: none — the repository holds no source.
- Assumptions: none beyond the sources; TDD-001 §5 fixes the tables, the unique label rule and the soft delete.

## Verdict

ready
