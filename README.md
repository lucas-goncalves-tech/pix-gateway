# pix-gateway

A backend portfolio project: a simulated Pix webhook gateway that stays correct when webhooks are duplicated, arrive out of order, fail signature checks, or land while Kafka is down.

## What this proves

Not another generic CRUD. This project proves what happens when a payment webhook is hard:

- the same Pix webhook arrives twice, including at the same time — it is processed once
- the HMAC signature is wrong or stale — it is rejected before any state changes
- lifecycle events arrive while earlier ones are still being processed — order is preserved per payment
- the database is up but Kafka is down — the event is not lost (transactional outbox)
- processing fails — it retries with backoff, then goes to a dead-letter queue, then can be replayed by an admin
- read and admin endpoints are authenticated and scoped; the webhook is authenticated by HMAC, not by a user session

## What it is, and what it is not

- Simulated Pix provider only. No real money, no real Pix, no BACEN, no real provider integration.
- Backend only. No frontend.
- You build the backend yourself, issue by issue. This repository delivers only this README and the issues. No code is delivered here.
- Secrets come from the environment only. Local development uses test secrets; a real secret is never committed.

## Stack — pre-defined

- Java 17, Spring Boot 3.5, Maven (wrapper committed)
- Spring Web, Spring Data JPA, Spring Security, Validation, Actuator
- PostgreSQL 15, Flyway
- spring-kafka (single local broker in KRaft mode for development)
- Lombok, MapStruct, springdoc-openapi, Bucket4j (rate limiting, issue 11)
- JUnit 5, Mockito, AssertJ, Testcontainers (PostgreSQL, Kafka)
- JaCoCo, 70% overall coverage gate (issue 09)
- Docker Compose for local PostgreSQL and Kafka; production compose with nginx in issue 12
- GitHub Actions CI from issue 01: `./mvnw verify`, JaCoCo report, secret scan; dependency vulnerability gate in issue 11; Docker image build in issue 12

## TDD scope — agreed

TDD applies only to:

1. Business rules — domain and application packages.
2. Endpoints — api packages.

Test types: unit + integration. Infrastructure, configuration, mappers, and DTOs get no dedicated TDD; they are covered indirectly by endpoint and flow integration tests.

TDD is gradual. Issue 01 is a working base with no business logic. TDD starts in issue 02, and CI validates every issue after it.

## Domain model — identity and lifecycle

- A **payment** is identified by `txid`, unique in the database. It carries `chavePix`, `valor`, an **applied status** (what the consumer has processed), and an **accepted status** (the latest target status accepted from the provider). Keeping both is what makes out-of-order delivery safe while Kafka processing lags behind webhook acceptance.
- A **webhook event** is one delivery, identified by `endToEndId`, unique in the database. The same `endToEndId` with the same payload is a duplicate; with a different payload it is a conflict.
- Statuses: `RECEBIDO`, `CONCLUIDO`, `FALHOU`, `DEVOLVIDO`. Allowed transitions: `RECEBIDO → CONCLUIDO`, `RECEBIDO → FALHOU`, `CONCLUIDO → DEVOLVIDO`. Transitions are validated against the accepted status, then applied in order by the consumer.
- `valor` and `chavePix` are immutable for a `txid`. A later event that disagrees is rejected as a conflict.
- Money is `BigDecimal` / `NUMERIC(19,2)`, never floating point.

## Webhook contract

`POST /api/v1/webhooks/pix` with headers:

- `X-Pix-Timestamp`: Unix epoch seconds when the provider signed.
- `X-Pix-Signature`: `sha256=<hex HMAC-SHA256>` over `timestamp + "." + raw request body`, keyed with the webhook secret.

The server verifies the signature against the raw bytes before parsing, compares in constant time, rejects timestamps outside a five-minute tolerance, and supports a previous secret during rotation. Body: `txid`, `endToEndId`, `chavePix`, `valor`, `status`. Response: payment id, `txid`, applied status, accepted status, and whether the delivery was a duplicate.

Read endpoints require the read API key; DLQ replay requires the admin API key. Keys are scoped, compared in constant time, and never logged.

## Design — SOLID, package-by-feature

One feature is one package. Inside each feature: `api` / `domain` / `application` / `infrastructure`.

- `api` — controllers and DTOs only. No business logic.
- `domain` — payment model and rules. No Spring, no JPA, no Kafka.
- `application` — use-case interfaces, services, and ports (repository/producer interfaces). A service depends on interfaces, never on concrete JPA or Kafka classes.
- `infrastructure` — adapters: JPA entities and repositories, HMAC verification, Kafka producer/consumer, relay, security filters.

## Security — OWASP Top 10:2025 mapping

| Category | How this project addresses it | Proven in |
| --- | --- | --- |
| A01 Broken Access Control | Scoped read/admin API keys, deny by default, health-only public actuator, OpenAPI off in production, no client-supplied URL fetching (SSRF not applicable) | 03, 06, 07, 11, 12 |
| A02 Security Misconfiguration | nginx TLS + headers, only proxy ports public, no default credentials, verbose errors off, CORS denied by default | 01, 11, 12 |
| A03 Software Supply Chain Failures | Pinned dependencies/actions/base images, Maven wrapper, gitleaks secret scan, OWASP Dependency-Check gate at CVSS 7.0+ | 01, 11, 12 |
| A04 Cryptographic Failures | HMAC-SHA256 raw-body signatures, constant-time compares, secret length/rotation rules, TLS, masked `chavePix` in logs and reads | 03, 07, 11, 12 |
| A05 Injection | Parameterized JPA only, strict field validation, enum statuses, pagination/sort allowlists, log sanitization | 02, 03, 07, 11 |
| A06 Insecure Design | Threat model below, state machine, idempotency, amount/rate limits, abuse-case tests | 02–08, 11 |
| A07 Authentication Failures | Signature + timestamp anti-replay, event deduplication, rate-limited auth failures, fail-fast on weak/missing secrets | 03, 04, 11 |
| A08 Software/Data Integrity Failures | Signed webhooks, versioned Kafka payload schema, DTO-only deserialization, Flyway checksums, replay revalidates state | 03, 05, 06 |
| A09 Security Logging & Alerting Failures | Structured audit logs for signature/auth failures, duplicates, DLQ, replay; correlation ids; no secrets in logs | 03, 06, 11 |
| A10 Mishandling of Exceptional Conditions | Fail closed, constraint-race handling, outbox on Kafka outage, bounded inputs, capped retries, poison messages to DLQ | 04–06, 11 |

Threat model in one paragraph: the attacker can reach the webhook and read endpoints from the internet, replay captured webhooks, forge payloads, flood requests, and probe ids. The attacker cannot read the database, Kafka, or environment secrets. Every control above exists because of that model; anything outside it, such as a compromised host, is out of scope and stated as such.

## Target tree — you create each file in its issue

This is a plan, not delivered code. No file below exists yet.

| File you will create | Created in |
| --- | --- |
| `pom.xml`, `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties`, `.gitignore` | 01 |
| `docker-compose.yml`, `.github/workflows/ci.yml` | 01, extended in 09/11/12 |
| `src/main/java/com/lucas/pixgateway/PixGatewayApplication.java` | 01 |
| `shared/config/KafkaConfig.java`, `shared/config/WebConfig.java`, `shared/exception/GlobalExceptionHandler.java`, `shared/exception/ApiError.java` | 01 |
| `src/main/resources/application.yml` | 01 |
| `db/migration/V1__create_pix_payment.sql`, `V2__create_webhook_event.sql`, `V3__create_outbox.sql` | 01 |
| `pix/domain/PixPayment.java`, `PixStatus.java`, `PixEvent.java` | 02 |
| `pix/api/PixWebhookController.java`, `pix/api/dto/PixWebhookRequest.java`, `PixWebhookResponse.java` | 03 |
| `pix/application/ProcessPixWebhookUseCase.java`, `ProcessPixWebhookService.java`, `SignatureVerifier.java`, `PixPaymentRepository.java`, `PixEventRepository.java` | 03 |
| `pix/infrastructure/HmacSignatureVerifier.java`, `PixPaymentJpaEntity.java`, `PixEventJpaEntity.java`, `PixPaymentRepositoryAdapter.java`, `PixEventRepositoryAdapter.java` | 03 |
| `shared/security/SecurityConfig.java`, `shared/security/ApiKeyAuthenticationFilter.java` | 03 |
| `outbox/domain/OutboxEvent.java`, `outbox/application/OutboxRepository.java`, `outbox/infrastructure/OutboxJpaEntity.java`, `OutboxRepositoryAdapter.java`, `OutboxRelay.java` | 05 |
| `messaging/application/PixPaymentProducer.java`, `messaging/infrastructure/KafkaPixPaymentProducer.java` | 05 |
| `messaging/application/PixPaymentConsumer.java`, `messaging/infrastructure/KafkaPixPaymentConsumer.java`, `messaging/config/KafkaConsumerConfig.java` | 06 |
| `messaging/infrastructure/ProcessedMessageJpaEntity.java`, `DeadLetterJpaEntity.java`, `DeadLetterRecorder.java` | 06 |
| `messaging/api/DeadLetterReplayController.java`, `db/migration/V4__create_processed_message_and_dead_letter.sql` | 06 |
| `payment/api/PaymentQueryController.java`, `payment/api/dto/PaymentResponse.java`, `payment/application/GetPaymentUseCase.java`, `GetPaymentService.java`, `PaymentReadRepository.java`, `payment/infrastructure/PaymentReadRepositoryAdapter.java` | 07 |
| `shared/security/RateLimitFilter.java` | 11 |
| `Dockerfile`, `.dockerignore` | 10 |
| `docker-compose.prod.yml`, `.env.example`, `nginx/default.conf` | 12 |

Test files mirror the main tree. Create each test file in the same issue as the production file it tests.

## Issues — do them in order

| Issue | Goal |
| --- | --- |
| 01 — base infra + CI | Working base, wrapper, compose, migrations, Testcontainers, CI |
| 02 — Pix domain rules | Identity, lifecycle, accepted vs applied status |
| 03 — webhook endpoint + HMAC | Raw-body signature, timestamp anti-replay, persistence, security foundation |
| 04 — idempotency | Duplicates, including concurrent ones, process once |
| 05 — outbox + producer | No lost events when Kafka is down; ordered, claimed relay |
| 06 — consumer + retry + DLQ + replay | At-least-once safe consumption, dead letters, admin replay |
| 07 — query API | Authenticated, masked, paginated reads |
| 08 — full-flow integration | Webhook to query, end to end, exact statuses |
| 09 — coverage 70% gate | Reach and enforce coverage in CI |
| 10 — Docker + polish | Image, run guide with signing example, portfolio README |
| 11 — OWASP hardening + verification | Category-by-category controls and tests |
| 12 — VPS-ready deploy | nginx + TLS production compose, backups, provider-agnostic |

Issue N may only require things created in issues before N, or things you create inside issue N itself. Do not jump ahead. The same plan is mirrored as GitHub issues #1–#12, with numbers matching the table above: https://github.com/lucas-goncalves-tech/pix-gateway/issues

## Configuration

Environment variables only; `.env.example` in issue 12 lists placeholders. Names used across the issues: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `KAFKA_BOOTSTRAP_SERVERS`, `PIX_WEBHOOK_HMAC_SECRET`, `PIX_WEBHOOK_HMAC_SECRET_PREVIOUS` (optional, rotation), `PIX_READ_API_KEY`, `PIX_ADMIN_API_KEY`, `SERVER_PORT`.

## Out of scope

- Real Pix, real money, real provider keys, BACEN integration.
- Frontend and user accounts/sessions. Access is by scoped API keys and webhook HMAC.
- A specific VPS provider and Terraform. Issue 12 is provider-agnostic.
- Multi-instance clustering beyond what the database constraints and outbox claiming already make safe.
- A ready-made solution. There is none in this repo.
