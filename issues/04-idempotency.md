# 04 — Idempotency

## Goal

The same webhook delivered twice, including simultaneously, is processed once. Duplicates return the original result; conflicting reuse of an `endToEndId` is rejected. This is also the anti-replay second guard behind the timestamp check from issue 03.

## Prerequisites

- 03 — webhook endpoint, HMAC, persistence. Update its service and adapters; do not recreate them.

## Files you create in this issue

No new production files. Update files from 03 and add:

- `src/test/java/com/lucas/pixgateway/pix/application/ProcessPixWebhookIdempotencyTest.java`
- `src/test/java/com/lucas/pixgateway/pix/api/PixWebhookIdempotencyIntegrationTest.java`

## What to build

- Duplicate detection by `endToEndId` with payload-hash comparison:
  - Same `endToEndId`, same payload hash: return 200 with the existing payment's current applied/accepted statuses and `duplicate: true`. No new payment, event, or state change.
  - Same `endToEndId`, different payload hash: 409. An identifier must never be reused for different content.
- Concurrency correctness: check-then-insert alone is not enough. Two simultaneous identical deliveries must both return 200, with exactly one payment and one event row. Design for the unique constraint firing on the loser: catch the constraint violation outside the rolled-back transaction, re-read the winner's event in a fresh transaction, compare hashes, and answer as a duplicate. A 500 on a duplicate delivery is a failure of this issue.
- The same discipline for payment creation: two simultaneous first events for one `txid` with different `endToEndId`s produce one payment row; the loser re-reads and applies its event against the existing payment under the normal rules.
- A new event whose target equals the current accepted status is an accepted no-op: event recorded, no status change. Define this in tests so later outbox behavior (issue 05) can rely on it: no state change means no outbox event.
- Audit-log duplicates and conflicts with correlation id and `endToEndId`.

## Constraints

- No Kafka, outbox, or new endpoint in this issue.
- Idempotency must hold across application instances; JVM locks are not the mechanism.
- Signature and timestamp verification from 03 still run first. An unsigned duplicate is rejected, not replayed.

## TDD in this issue

Unit: duplicate returns existing result without persisting; hash mismatch conflicts; constraint-violation recovery path with mocked ports. Integration: sequential duplicate; **parallel duplicate** (at least 10 simultaneous identical deliveries: all 200, one payment, one event); parallel first events for one `txid`; conflicting reuse returns 409; replay with a fresh timestamp but same `endToEndId` and payload is a duplicate, not a new processing.

## Acceptance checks

- [ ] `./mvnw verify` passes; CI is green.
- [ ] Sending the same signed webhook twice returns `duplicate: false` then `duplicate: true`, same payment id, one row in each table.
- [ ] The parallel-duplicate integration test passes reliably on repeated runs.
- [ ] Same `endToEndId` with a changed `valor` returns 409 and changes nothing.
