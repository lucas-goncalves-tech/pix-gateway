# 07 — Query API

## Goal

Authenticated, masked, paginated reads of payments. Read only: no status change, no webhook handling, no Kafka.

## Prerequisites

- 03 — payments persisted and READ API key defined.
- 06 — applied status is meaningful because the consumer advances it.

## Files you create in this issue

- `payment/api/PaymentQueryController.java`, `payment/api/dto/PaymentResponse.java`
- `payment/application/GetPaymentUseCase.java`, `GetPaymentService.java`, `PaymentReadRepository.java`
- `payment/infrastructure/PaymentReadRepositoryAdapter.java`
- Matching tests. Paths under `src/main/java/com/lucas/pixgateway/`.

## What to build

- `GET /api/v1/payments/{id}` and `GET /api/v1/payments?status=&page=&size=`, both requiring the READ or ADMIN key. No key: 401. The webhook HMAC secret is not an API key and must not work here.
- `PaymentResponse`: id, `txid`, masked `chavePix` (enough to recognize, never the full key), `valor`, applied status, accepted status, a `processing` flag when they differ, created/updated timestamps. Entities never leak; mapping is explicit or MapStruct.
- Status filter validated against `PixStatus`; invalid value: 400. Filter applies to accepted status; document that choice in the OpenAPI description, since it is the provider's latest word.
- Pagination bounded: default size 20, maximum 100, page at least 0. Sorting allowlist only (created-at ascending/descending); arbitrary sort properties are rejected, not passed through to the query layer.
- Missing id: 404 in the shared error shape. Malformed UUID: 400.
- Read repository is a port with a JPA adapter reusing the payment entity from 03. No second entity mapping the same table, no new table.

## Constraints

- Parameterized queries only; no string-built JPQL/SQL from request input.
- Reads never mutate state, including not triggering relay or consumer work.
- Masking is applied in the response mapping, and tests assert the full `chavePix` never appears in a response body.

## TDD in this issue

Unit: service not-found, masking, processing flag. Integration: authorized read by id; list filtered by status with pagination metadata; invalid status 400; oversized page size clamped or rejected per documented choice; unauthenticated 401; HMAC secret presented as API key 401; response body contains no full `chavePix`.

## Acceptance checks

- [ ] `./mvnw verify` passes; CI is green.
- [ ] Webhook-created payment is readable by the id from the webhook response, using the read key.
- [ ] While the consumer is stopped, a payment shows applied `RECEBIDO`, accepted `CONCLUIDO`, `processing: true`.
- [ ] List endpoint returns only the requested status and respects the size cap.
