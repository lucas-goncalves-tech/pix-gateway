# 06 — Consumer + retry + DLQ + replay

## Goal

Consume payment events at-least-once safely: apply status transitions in order, deduplicate redeliveries, retry transient failures with backoff, dead-letter poison messages, and let an admin replay a dead letter after fixing the cause.

## Prerequisites

- 05 — outbox, producer, topic, payload schema `v1`.
- 03 — security foundation with scoped API keys.
- 02 — `apply` transition rules.

## Files you create in this issue

- `messaging/application/PixPaymentConsumer.java`
- `messaging/infrastructure/KafkaPixPaymentConsumer.java`, `ProcessedMessageJpaEntity.java`, `DeadLetterJpaEntity.java`, `DeadLetterRecorder.java`
- `messaging/config/KafkaConsumerConfig.java`
- `messaging/api/DeadLetterReplayController.java`
- `src/main/resources/db/migration/V4__create_processed_message_and_dead_letter.sql`
- Matching tests. Paths under `src/main/java/com/lucas/pixgateway/`.

## What to build

- Migration V4: `processed_message` (`event_id UUID PK`, `processed_at`) and `dead_letter` (`event_id UUID PK`, `txid`, `reason`, `failed_at`, `replay_count INT DEFAULT 0`, `last_replayed_at`).
- Consumer: validates the `v1` payload schema before touching state; unknown schema versions and malformed payloads are poison, not retryable. In one transaction: insert the event id into `processed_message` (duplicate insert means already processed: acknowledge and stop), load the payment, `apply` the target status, save. A target equal to the applied status is a successful no-op, still recorded as processed. An invalid transition against applied status, given per-payment ordering from 05, indicates a bug or tampering: treat as poison.
- `KafkaConsumerConfig`: consumer group, manual offset acknowledgement after successful processing, error handler distinguishing retryable failures (database unavailable, transient infrastructure) from poison (malformed payload, unknown schema, invalid transition). Retryable: capped exponential backoff with jitter, fixed maximum attempts. After exhaustion, or immediately for poison, publish to `payments.processed.dlq` preserving key, payload, and event-id header, and record the dead letter via `DeadLetterRecorder` with the failure reason. Offsets for dead-lettered messages are committed so one poison message cannot block the partition.
- Replay: `POST /api/v1/admin/events/{eventId}/replay`, ADMIN key only. Looks up the dead letter and the original outbox payload, republishes it to `payments.processed` with the same event id, increments `replay_count`, and audit-logs who replayed what. Unknown event id: 404. Replaying an already-processed event is a safe no-op through consumer deduplication. Replay never edits payment state directly; the consumer remains the only applier.
- Audit logs for dead-letter arrival and replay, with event id and reason, no personal data.

## Constraints

- The consumer is the only writer of applied status. Webhook acceptance never advances it.
- Retry must not change applied status on a failed attempt; the transaction rolls back whole.
- DLQ contents are data, not a trash can: every dead letter has a recorded reason and a replay path.

## TDD in this issue

Unit: apply transitions, already-applied no-op, duplicate event id short-circuit, poison classification, replay authorization and bookkeeping. Integration with Testcontainers PostgreSQL + Kafka: message applies status; redelivered message changes nothing; transient failure retries then succeeds; persistent failure lands in DLQ with a dead-letter row after max attempts; malformed payload dead-letters without retries; admin replay after the failure cause is removed applies the event; READ key cannot replay (403), no key 401.

## Acceptance checks

- [ ] `./mvnw verify` passes; CI is green.
- [ ] Full local flow: webhook `CONCLUIDO`, consumer applies it, applied and accepted status agree.
- [ ] A forced-failure message appears in `payments.processed.dlq` with a dead-letter row stating the reason.
- [ ] Admin replay of that event, after removing the failure, applies it exactly once.
- [ ] Replaying twice does not double-apply.
