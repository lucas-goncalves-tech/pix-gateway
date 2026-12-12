# 01 — Base infra + CI

## Goal

A working base with no business logic: the app boots, Flyway runs, PostgreSQL and Kafka are reachable locally, tests run against real containers, and CI validates every push. TDD starts in issue 02 on top of this base.

## Prerequisites

None.

## Files you create in this issue

- `pom.xml`, `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties`
- `.gitignore`
- `docker-compose.yml`
- `.github/workflows/ci.yml`
- `src/main/java/com/lucas/pixgateway/PixGatewayApplication.java`
- `src/main/java/com/lucas/pixgateway/shared/config/KafkaConfig.java`
- `src/main/java/com/lucas/pixgateway/shared/config/WebConfig.java`
- `src/main/java/com/lucas/pixgateway/shared/exception/GlobalExceptionHandler.java`
- `src/main/java/com/lucas/pixgateway/shared/exception/ApiError.java`
- `src/main/resources/application.yml`
- `src/main/resources/db/migration/V1__create_pix_payment.sql`
- `src/main/resources/db/migration/V2__create_webhook_event.sql`
- `src/main/resources/db/migration/V3__create_outbox.sql`
- `src/test/java/com/lucas/pixgateway/PixGatewayApplicationTests.java`
- `src/test/java/com/lucas/pixgateway/support/IntegrationTestBase.java`

## What to build

- Maven wrapper generated and committed; every command in every issue uses `./mvnw`. Java 17, Spring Boot 3.5. Dependencies: Web, Data JPA, Security, Validation, Actuator, PostgreSQL, Flyway, spring-kafka, Lombok, MapStruct, springdoc-openapi; test: JUnit 5, Mockito, AssertJ, Testcontainers (PostgreSQL, Kafka); JaCoCo report configured, gate enforced in issue 09. Pin versions; no floating `LATEST`.
- `.gitignore` covering `target/`, `.env`, IDE files, and local logs, so secrets and build output cannot be committed by accident.
- `docker-compose.yml`: PostgreSQL 15 and a single Kafka broker in KRaft mode, pinned image tags, healthchecks, named volumes, ports bound to `127.0.0.1` only. Local development credentials are clearly local-only values.
- `application.yml`: datasource, Flyway, Kafka bootstrap, and server port from environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `KAFKA_BOOTSTRAP_SERVERS`, `SERVER_PORT`). JPA `ddl-auto: validate`; Flyway owns the schema. Actuator exposes `health` only. Error responses never include stack traces. OpenAPI enabled in dev profile only.
- Migrations with real types and constraints:
  - `pix_payment`: `id UUID PK`, `txid VARCHAR(64) UNIQUE NOT NULL`, `chave_pix VARCHAR(77) NOT NULL`, `valor NUMERIC(19,2) NOT NULL CHECK (valor > 0)`, `applied_status VARCHAR(20) NOT NULL`, `accepted_status VARCHAR(20) NOT NULL`, `version BIGINT NOT NULL DEFAULT 0`, timestamps. Index on `accepted_status`.
  - `webhook_event`: `id UUID PK`, `end_to_end_id VARCHAR(64) UNIQUE NOT NULL`, `txid VARCHAR(64) NOT NULL`, `target_status VARCHAR(20) NOT NULL`, `payload_hash VARCHAR(64) NOT NULL`, `received_at TIMESTAMPTZ NOT NULL`. Index on `txid`.
  - `outbox`: `id UUID PK` (the event id), `aggregate_id UUID NOT NULL` (payment id), `txid VARCHAR(64) NOT NULL`, `event_type VARCHAR(64) NOT NULL`, `payload TEXT NOT NULL`, `status VARCHAR(20) NOT NULL` (`PENDING`/`PROCESSING`/`PUBLISHED`), `attempts INT NOT NULL DEFAULT 0`, `next_attempt_at TIMESTAMPTZ`, `claimed_at TIMESTAMPTZ`, `created_at TIMESTAMPTZ NOT NULL`, `published_at TIMESTAMPTZ`. Index on `(status, created_at)` and on `(aggregate_id, created_at)`.
- `KafkaConfig.java`: bootstrap servers from the environment and topic beans for `payments.processed` and `payments.processed.dlq`, keyed by `txid` for per-payment ordering. No producer or consumer yet.
- `GlobalExceptionHandler` + `ApiError`: one error shape (status, message, timestamp, correlation id) for validation, not-found, conflict, unauthorized, and unexpected errors. Unexpected errors return a generic message; details go to logs only.
- `IntegrationTestBase`: Testcontainers PostgreSQL and Kafka with dynamic properties, shared by later integration tests. The smoke test loads the context against containers, so CI needs no external services.
- CI: on push and pull request, JDK 17, `./mvnw verify`, JaCoCo report artifact, and a secret scan that fails the build on committed secrets. Pin actions to full commit SHAs. No coverage gate and no image build yet.

## Constraints

- No business logic, no endpoint beyond actuator health, no HMAC code yet.
- No secret in git. Local compose credentials are documented as local-only.
- Only the files listed above.

## Acceptance checks

- [ ] `docker compose up -d` starts PostgreSQL and Kafka; both report healthy; ports are not reachable from another machine.
- [ ] `./mvnw spring-boot:run` boots; Flyway creates the three tables; `GET /actuator/health` is UP; other actuator endpoints are not publicly reachable.
- [ ] `./mvnw verify` passes with only the smoke test, using Testcontainers, with the dev compose stopped.
- [ ] JaCoCo report is generated; CI is green and uploads it.
- [ ] Committing a fake secret in a scratch branch makes the secret scan fail; remove the branch after proving it.
## Exact security defaults

- Secret scanner: **gitleaks** in CI, pinned action SHA, default ruleset, fail on any finding.
- Dependency scanner: **OWASP Dependency-Check** Maven plugin, added as a gate in issue 11, fail on CVSS 7.0 or higher. Suppressions live in one reviewed file, each with a reason and an expiry date at most 90 days out; expired suppressions fail the build.
