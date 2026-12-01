# F-011: Environments, deployment and operations

The product can be deployed and watched: one container image runs the API and the worker, migrations run as a release step, configuration comes from environment variables, and development, staging and production environments exist. Logs, metrics and daily backups are in place before the first feature ships.

| Kind | Wave | Priority | Size / risk | Estimate |
|---|---|---|---|---|
| setup | 2 | must | S / Standard | to be computed by iris_plan_validate — IRIS run time only (excludes approvals and working hours) |

## Requirements covered

- TDD-001 §2.4: One deployable container image runs as two processes, api and worker.
- TDD-001 §2.5: There is no message broker; the outbox table is the queue.
- TDD-001 §9.2: Observability — structured JSON logs, and metrics for request latency, 409 rate, outbox backlog and failed sends.
- TDD-001 §9.3: Backups — a daily PostgreSQL snapshot with 30-day retention.
- TDD-001 §11.1: One container image; api and worker run from it with different commands, and migrations run as a release step before the new api starts.
- TDD-001 §11.2: Configuration is by environment variables: DATABASE_URL, OIDC_ISSUER, OIDC_CLIENT_ID, OIDC_CLIENT_SECRET, SESSION_SECRET, RELEASE_TOKEN_SECRET, SMTP_URL, MAIL_FROM and PUBLIC_URL.
- TDD-001 §11.3: Environments are development (local Docker Compose with PostgreSQL and a test SMTP server), staging and production.

## Source requirements

- TDD-001-R004
- TDD-001-R005
- TDD-001-R026
- TDD-001-R027
- TDD-001-R036
- TDD-001-R037
- TDD-001-R038

## Why these belong together

- The image, its two processes and the release step that applies migrations before the API starts are one deployment: a migration step that runs at a different time from the process it prepares is a source of broken releases.
- The environment variables are how each environment tells that same image which database, SSO and SMTP endpoint to use, so they are configured where the environments are defined.
- Logs, metrics and backups are what makes a deployed environment observable and recoverable; they belong to the same piece of work as the deployment that first needs them.
- Nothing here changes product data or a product contract, which is why this is a separate FRD that only uses the scaffold rather than part of it.

## Acceptance criteria

- One image runs the API and the worker from the same build with different commands.
- A release applies the migrations before the new API instance starts serving.
- Each environment is configured from its own environment variables, with no secret in the image.
- Development starts from Docker Compose with PostgreSQL and a test SMTP server; staging and production run the same image with their own configuration.
- Requests are logged as structured JSON, and metrics expose latency, 409 rate, outbox backlog and failed sends.
- A daily PostgreSQL snapshot exists with 30-day retention.

## Applicable NFRs

- TDD-001 §9.2: observability as stated.
- TDD-001 §9.3: daily snapshot with 30-day retention.

## Out of scope

- A CI service or pipeline: no source names one, so no CI work is planned.
- Provisioning the staging and production infrastructure beyond the configuration above: the sources state the environments, not a hosting platform.
- The worker's dispatch logic: F-012.

## Depends on

- F-009: uses the API service, the migration baseline and the database connection.

## Provides

- The single container image running api and worker.
- Migrations as a release step.
- Configuration by environment variables.
- Development, staging and production environments.
- Structured logs, metrics and daily backups.

## Estimate evidence

- Signals: 7 requirements, 2 FRD-specific NFRs (observability, backups), 1 dependency (F-009).
- Existing code: none — the repository holds no source.
- Assumptions: the hosting platform for staging and production is not named in the sources, so this FRD is planned up to configuration and release mechanics only.

## Verdict

ready
