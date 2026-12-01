# F-010: Sign-in, session and the security baseline

A person signs in through the company's single sign-on and is recognised from then on by name, email and whether they are an office admin. Employees are refused admin actions by the service, and every state-changing request must carry the session's CSRF token. The product never asks for a password.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| setup | 2 | must | M / High | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- TDD-001 §3.1: The SPA signs in with OIDC authorisation code plus PKCE; the API validates the ID token and issues an HTTP-only, SameSite=Lax session cookie lasting 8 hours.
- TDD-001 §3.2: On each sign-in the API upserts a person row from the token claims (sub, name, email).
- TDD-001 §3.3: A person is an admin when the token carries the office-admin group.
- TDD-001 §3.4: There are two roles, employee for everyone and admin; admin-only endpoints return 403 forbidden to employees.
- TDD-001 §3.5: Every query for reservations is scoped to the signed-in person unless the caller is an admin endpoint.
- TDD-001 §3.6: State-changing requests require the X-CSRF-Token header matching the session.
- TDD-001 §9.1: Security — OIDC plus session cookie, CSRF header, admin checks on the server, HMAC release tokens, and no other people's names in floor responses.

## Source requirements

- TDD-001-R007
- TDD-001-R008
- TDD-001-R009
- TDD-001-R010
- TDD-001-R011
- TDD-001-R012
- TDD-001-R025

## Why these belong together

- Signing in, upserting the person and deciding the admin role are one flow: the role cannot be known before the token is read, and the person row is what every later request is authorised against.
- The CSRF check and the 403 on admin endpoints are the same session's rules; a session that exists but is not checked is not a security baseline.
- Scoping reservation queries to the signed-in person is the same lifetime as the session, and it is the rule the reservation features rely on rather than re-implement.

## Acceptance criteria

- A user reaching the product is redirected to the company's single sign-on, and returns signed in without the product asking for a password.
- A person row exists or is refreshed with the token's subject, name and email, and is_admin is true only when the token carries the office-admin group.
- An employee calling an admin endpoint receives 403 forbidden.
- A request that changes state without the matching X-CSRF-Token header is refused.
- A query for the signed-in person's reservations returns only their own.
- The session cookie is HTTP-only, SameSite=Lax and lasts 8 hours; signing out ends it.

## Applicable NFRs

- TDD-001 §9.1: the security design above is verified by its own test.

## Out of scope

- Building or administering the SSO provider or its office-admin group: the group exists and is read, by the Product Owner's answer (questions.md Q6).
- Password handling, password reset or a local user store: no source asks for one, and §3.4 of the BRD excludes sign-in.
- Release tokens: F-004, though the HMAC secret comes from the configuration in F-011.

## Depends on

- F-009: uses the API service, the person table and the configuration pattern.

## Provides

- The OIDC sign-in and the 8-hour session cookie.
- The person record upserted from the token claims.
- The admin role from the office-admin group, and the 403 for employees.
- The CSRF check on state-changing requests.
- The signed-in-person scoping other features reuse.

## Estimate evidence

- Signals: 7 requirements, 1 entity changed (person), 1 contract (sign-in and session), 1 security NFR with its own test (+2 security), 1 dependency (F-009).
- Existing code: none — the repository holds no source.
- Assumptions: the OIDC provider is reachable from development with no sandbox or test double named in the sources, which is the FRD's main risk; the office-admin group claim exists (Product Owner, questions.md Q6).

## Verdict

ready
