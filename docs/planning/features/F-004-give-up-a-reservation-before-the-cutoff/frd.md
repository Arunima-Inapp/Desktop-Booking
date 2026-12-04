# F-004: Give up a reservation before the cutoff

Staff give up a reservation until 09:00 office time on the day itself, after which it stands. A desk given up is free for others straight away, including from a link in an email.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| feature | 5 | must | S / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- BRD-001 §5.8: Staff can give up a reservation until 09:00 on the day itself, after which it stands; a desk given up is available to others straight away.

## Source requirements

- BRD-001-R013

## Why these belong together

- The release action and its 09:00 cutoff are one change to one reservation: the cutoff has no meaning without the action it refuses, and the action has no rule without the cutoff.
- "Available straight away" is the same availability the floor view renders, so the release cannot be shown working apart from the reservation it frees.
- The release link in an email must honour the same cutoff as the screen, so the token-check and the in-app release are the same rule, not two copies.

## Acceptance criteria

- A reservation can be given up up to 09:00 office time on the day of the reservation.
- At or after 09:00 office time on that day, giving it up is refused and the person is told the reservation now stands.
- Once given up, the desk shows as free to everyone else for that day immediately.
- The person who gave it up no longer sees that desk among their reservations.
- The 09:00 boundary is evaluated in office time on the server, not on the device.
- A release reached through a valid release token frees the desk under the same rule; an invalid or tampered token is refused.

## Applicable NFRs

- TDD-001 §9.1: release tokens are HMAC-signed and checked on the server.
- BRD-001 §6.2 / TDD-001 §9.6: browser support applies to the screen and to the page the email link opens; it is verified in F-002.

## Out of scope

- The reminder email that carries the link: F-007.
- Any administrative release on someone's behalf: no requirement states one.
- Deleting the record of what happened: every release is recorded by F-008.

## Depends on

- F-002: uses reservations, their day, and the availability a freed desk returns to.

## Provides

- The release action and its 09:00 office-time cutoff.
- Release tokens that free a reservation from an email link without sign-in.
- A released desk returning to the free pool immediately.

## Estimate evidence

- Signals: 1 requirement, 1 entity changed (the reservation gains its release), 2 contracts (release a reservation, release by token), 1 screen, 1 dependency (F-002).
- Existing code: none — the repository holds no source.
- Assumptions: the TDD states the HMAC release token; RELEASE_TOKEN_SECRET is configured in F-011.

## Verdict

ready
