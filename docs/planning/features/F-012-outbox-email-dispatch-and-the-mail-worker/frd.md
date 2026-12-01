# F-012: Outbox email dispatch and the mail worker

Emails leave the product without anyone waiting for them: rows queued in the outbox are dispatched by the worker every 30 seconds, retried with backoff when the SMTP relay fails, and a missing notice is never acceptable while a duplicate reminder is.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| setup | 2 | must | S / High | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- TDD-001 §2.6: The scheduler and mail worker run from the same codebase as the API, as a separate process, sending queued emails and the 17:00 reminders.
- TDD-001 §7.1: Outbox dispatch runs every 30 seconds, takes due unsent rows with FOR UPDATE SKIP LOCKED, sends them over SMTP and sets sent_at.
- TDD-001 §7.2: A failed send increments attempts, stores the last error and retries with backoff of 1, 5, 15 and 60 minutes, giving up after 6 attempts and logging an error.
- TDD-001 §7.3: A reminder row is sent only if its reservation is still active; otherwise it is marked sent without an email.
- TDD-001 §7.4: Sending is at-least-once: a duplicate reminder is acceptable, a missing outage notice is not.

## Source requirements

- TDD-001-R006
- TDD-001-R021
- TDD-001-R022
- TDD-001-R023
- TDD-001-R024

## Why these belong together

- The dispatch loop, the take-without-blocking rule and the retry policy are one send: a row taken but not retried, or retried without being taken exclusively, breaks the same guarantee.
- The reminder check is the same loop's decision for one kind of message, and it cannot be tested without a dispatch that actually runs.
- The at-least-once rule (§7.4) is what the retries and the reminder check together must satisfy, so it is the acceptance of this FRD and not of the features that queue messages.
- No product feature changes outbox dispatch; they only queue rows, which is why this is a setup FRD they depend on.

## Acceptance criteria

- The worker runs as its own process from the same build as the API, and starts alongside it in every environment.
- A due, unsent row is sent over SMTP and marked sent; two workers running at once never send the same row twice in one pass.
- A failing send is retried after 1, 5, 15 and 60 minutes, then abandoned after 6 attempts with an error logged.
- A reminder whose reservation is no longer active is marked sent without an email.
- No outage notice is lost: a failure to send one is retried until it succeeds or the give-up rule logs it.
- The 30-second cycle and the SMTP endpoint come from configuration, not from code.

## Applicable NFRs

- TDD-001 §9.2: outbox backlog and failed sends are exposed as metrics.

## Out of scope

- The reminder email's content, its 17:00 time and its release link: F-007.
- The outage notice's content and the decision to send one: F-006.
- Choosing or administering the SMTP relay: the sources name it as company infrastructure.

## Depends on

- F-009: uses the outbox table, the API service and the server-side clock.

## Provides

- The worker process and its outbox dispatch loop.
- Send retries with backoff and the give-up rule.
- The reminder check that suppresses a reminder whose reservation no longer stands.
- One email sender that the other features queue through.

## Estimate evidence

- Signals: 5 requirements, 1 entity changed (outbox), 1 event (outbox dispatch), 1 SMTP integration with a test SMTP server named, 1 dependency (F-009).
- Existing code: none — the repository holds no source.
- Assumptions: the company SMTP relay's rate limits are unknown (TDD-001 §12 raises it); volume peaks at 17:00, which the retry policy absorbs but does not remove.

## Verdict

ready
