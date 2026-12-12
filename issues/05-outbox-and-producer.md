# 05 — Outbox + producer

## Goal

No accepted event is lost when Kafka is down. State-changing webhook acceptances write an outbox row in the same transaction as the payment update; a relay publishes rows to Kafka in per-payment order and marks them published only after broker acknowledgement.

## Prerequisites

- 04 — idempotency. Duplicates and no-op events must not create outbox rows.
- 01 — outbox table and topic beans.

## Files you create in this issue

- `outbox/domain/OutboxEvent.java`
- `outbox/application/OutboxRepository.java`
- `outbox/infrastructure/OutboxJpaEntity.java`, `OutboxRepositoryAdapter.java`, `OutboxRelay.java`
- `messaging/application/PixPaymentProducer.java`
- `messaging/infrastructure/KafkaPixPaymentProducer.java`
- Matching tests. Paths under `src/main/java/com/lucas/pixgateway/`.

## What to build

- Update the webhook service from 03/04: when an event changes the accepted status (including payment creation), insert one outbox row in the same transaction. Payload is versioned JSON, schema `v1`: event id, payment id, `txid`, `endToEndId`, target status, `valor`, occurred-at. No `chavePix` in the payload; downstream does not need personal data. Duplicates and same-status no-ops create no row.
- `OutboxRepository` port with adapter: insert, claim a batch, mark published, reschedule with backoff. Claiming must be safe with multiple relay instances: select pending rows whose `next_attempt_at` has passed, oldest first, `FOR UPDATE SKIP LOCKED`, and only claim a row when no earlier unpublished row exists for the same payment (per-payment head-of-line ordering). Claimed rows become `PROCESSING` with a claim timestamp; a stale claim older than a configured lease becomes claimable again, so a crashed relay cannot strand events.
- `OutboxRelay`: scheduled polling with configurable interval, enabled via scheduling configuration. For each claimed row in order, publish through `PixPaymentProducer` and wait for the broker acknowledgement with a timeout before marking `PUBLISHED`. On failure, increment attempts, set `next_attempt_at` with capped exponential backoff plus jitter, and return the row to `PENDING`. Never mark published before the ack.
- `KafkaPixPaymentProducer`: publishes to `payments.processed` with key `txid`, `acks=all`, idempotent producer enabled. The event id is also a message header for consumer deduplication in issue 06.
- Relay and producer failures are logged with event id and attempt count; a permanently failing row stays visible as pending with growing attempts instead of disappearing.

## Constraints

- No consumer in this issue.
- Payment, event, and outbox rows commit or roll back together. No payment change without its outbox row, no outbox row without its payment change.
- Ordering guarantee is per payment, not global. Document that distinction.

## TDD in this issue

Unit: service creates outbox rows only on state change; relay marks published only after ack; failure reschedules with backoff; stale claims are reclaimed. Integration with Testcontainers PostgreSQL + Kafka: webhook acceptance produces one message with the `v1` payload and key `txid`; duplicate webhook produces no second message; with Kafka stopped, acceptance still returns 200, the row stays pending, and after Kafka returns the relay publishes it without operator action; two events for one payment publish in acceptance order.

## Acceptance checks

- [ ] `./mvnw verify` passes; CI is green.
- [ ] Valid webhook: one payment, one event, one outbox row that ends `PUBLISHED`, one Kafka message.
- [ ] Duplicate webhook: still one outbox row and one message.
- [ ] Kafka down during acceptance, then restored: the event is published automatically and exactly once from the relay's perspective.
- [ ] `CONCLUIDO` accepted while Kafka is down, then `DEVOLVIDO` accepted: after recovery, messages arrive in that order for the payment.
