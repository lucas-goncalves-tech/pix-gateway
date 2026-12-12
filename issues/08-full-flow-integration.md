# 08 — Full-flow integration

## Goal

Prove the whole system end to end with exact expected states: signed webhook in, payment and event stored, outbox published, consumer applies, query reflects it. No new production logic.

## Prerequisites

- 01–07, all of them. This issue only composes what exists.

## Files you create in this issue

No new production files.

- `src/test/java/com/lucas/pixgateway/PixGatewayFullFlowTest.java`

## What to build

One integration test class on `IntegrationTestBase` (Testcontainers PostgreSQL + Kafka) covering, in order:

1. Send a signed `CONCLUIDO` webhook. Response: applied `RECEBIDO`, accepted `CONCLUIDO`, `duplicate: false`, payment id present.
2. Query immediately with the read key: same statuses, `processing: true`.
3. Await consumption with a bounded poll, not a fixed sleep. Query again: applied `CONCLUIDO`, accepted `CONCLUIDO`, `processing: false`. Exactly one payment, one event, one published outbox row, one processed message.
4. Send the identical webhook again: `duplicate: true`, counts unchanged, no second Kafka message.
5. Send `DEVOLVIDO` with a new `endToEndId`: accepted advances, consumer applies, final applied and accepted are `DEVOLVIDO`.
6. Out-of-order-under-lag scenario: stop consumption, accept `CONCLUIDO` then `DEVOLVIDO` for a second payment, resume, and verify both apply in order ending at `DEVOLVIDO` with no dead letters.
7. Kafka-outage scenario: accept a webhook while the broker is unavailable to the relay, verify 200 with a pending outbox row, restore, verify publication and application without operator action.

## Constraints

- No new production file, endpoint, status rule, or topic. If the flow fails, fix the earlier issue that owns the step.
- Waiting uses condition polling with timeouts and useful failure messages. `Thread.sleep` as synchronization is not acceptable.

## Acceptance checks

- [ ] `./mvnw test -Dtest=PixGatewayFullFlowTest` passes repeatedly, including under parallel test execution if enabled.
- [ ] `./mvnw verify` passes with all earlier tests; CI is green.
- [ ] The duplicate, lag, and outage scenarios above are each asserted, not merely exercised.
