# 03 — Webhook endpoint + HMAC

## Goal

Receive a simulated Pix webhook, verify its signature over the raw body, and persist the payment and event atomically. Also lay the security foundation: deny by default, scoped API keys for later read/admin endpoints. No Kafka publishing yet.

## Prerequisites

- 01 — base infra and migrations.
- 02 — domain rules. Use them; do not recreate them.

## Files you create in this issue

- `pix/api/PixWebhookController.java`, `pix/api/dto/PixWebhookRequest.java`, `pix/api/dto/PixWebhookResponse.java`
- `pix/application/ProcessPixWebhookUseCase.java`, `ProcessPixWebhookService.java`, `SignatureVerifier.java`, `PixPaymentRepository.java`, `PixEventRepository.java`
- `pix/infrastructure/HmacSignatureVerifier.java`, `PixPaymentJpaEntity.java`, `PixEventJpaEntity.java`, `PixPaymentRepositoryAdapter.java`, `PixEventRepositoryAdapter.java`
- `shared/security/SecurityConfig.java`, `shared/security/ApiKeyAuthenticationFilter.java`
- Matching tests, including controller integration tests on `IntegrationTestBase` from 01.

Paths are under `src/main/java/com/lucas/pixgateway/` (tests mirrored).

## What to build

- `POST /api/v1/webhooks/pix` accepting the **raw body bytes** plus `X-Pix-Timestamp` and `X-Pix-Signature` headers. Signature format: `sha256=<hex HMAC-SHA256>` over `timestamp + "." + rawBody`. Verify before parsing JSON. Reject timestamps more than five minutes from server time. Compare signatures in constant time. Accept the current secret and, when configured, the previous secret for rotation. Secrets come from `PIX_WEBHOOK_HMAC_SECRET` and `PIX_WEBHOOK_HMAC_SECRET_PREVIOUS`; in the prod profile, missing or shorter-than-32-byte secrets fail startup.
- After verification, parse and validate the DTO (`txid`, `endToEndId`, `chavePix`, `valor`, `status`) with the same bounds as the domain. Malformed JSON and validation failures return 400 in the shared error shape.
- Service flow in one transaction: look up the payment by `txid`; if absent, create it from the event (issue 02 rules, including rejecting a first `DEVOLVIDO` with 422); if present, verify `valor`/`chavePix` match (mismatch: 409) and `accept` the target status (invalid transition: 422; same as accepted status: accepted no-op). Insert the webhook event with its payload hash. Payment and event commit or roll back together.
- Response 200 with payment id, `txid`, applied status, accepted status, and `duplicate: false`. Duplicate handling proper is issue 04; here a repeated `endToEndId` may still hit the unique constraint, which issue 04 fixes.
- Ports and adapters: the service depends on `PixPaymentRepository` and `PixEventRepository` interfaces; JPA entities and Spring Data repositories stay inside the adapters. MapStruct or explicit mapping between domain and entity; entities never leak into the API.
- `SecurityConfig`: stateless, CSRF disabled for this token-based API with the reasoning documented, deny by default. Public: webhook POST (HMAC is its auth) and actuator health. Everything else requires an API key. `ApiKeyAuthenticationFilter` reads `X-Api-Key`, compares in constant time against `PIX_READ_API_KEY` (role READ) and `PIX_ADMIN_API_KEY` (role ADMIN), and never logs keys. No endpoint uses the keys yet; issue 06 (admin) and 07 (read) do.
- Audit log signature failures and rejected transitions with correlation id, `txid` if parseable, and reason. Never log the secret, the full signature, or the full `chavePix`.

## Constraints

- No Kafka or outbox publishing in this issue.
- No query endpoint in this issue.
- The controller contains no business logic beyond raw-body handling and delegation.

## TDD in this issue

Unit: signature verifier (valid, wrong secret, tampered body, stale timestamp, previous-secret rotation), service with mocked ports (create, accept transition, mismatch 409, invalid transition 422, first `DEVOLVIDO` 422). Integration: valid signed webhook returns 200 and rows exist in `pix_payment` and `webhook_event` with correct applied/accepted statuses; bad signature 401 with no rows; stale timestamp 401; invalid payload 400; unauthenticated call to a non-public path 401.

## Acceptance checks

- [ ] `./mvnw verify` passes; CI is green.
- [ ] A manually signed webhook (test secret) returns 200 with a payment id; applied `RECEBIDO`, accepted equals the sent status.
- [ ] The same body with one byte changed returns 401 and writes nothing.
- [ ] A second event for the same `txid` with a new `endToEndId` updates accepted status on the same payment row.
- [ ] No secret or API key appears in git or in logs.
## Exact security defaults

- API keys and the HMAC secret are at least 32 random bytes, generated with a CSPRNG, never human-chosen passwords. Optional previous-value environment variables (`PIX_READ_API_KEY_PREVIOUS`, `PIX_ADMIN_API_KEY_PREVIOUS`) accept the old key during a rotation window of at most 24 hours, after which the previous value is removed.
- Webhook request body cap: 64 KB, enforced before signature verification work beyond hashing the bounded body.
