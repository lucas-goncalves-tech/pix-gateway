# 02 — Pix domain rules

## Goal

The Pix domain model with unit TDD only: payment identity, lifecycle transitions, and the accepted-vs-applied status split that makes out-of-order delivery safe. No Spring, no database, no Kafka.

## Prerequisites

- 01 — base infra. Tables exist, but no test here uses the database.

## Files you create in this issue

- `src/main/java/com/lucas/pixgateway/pix/domain/PixPayment.java`
- `src/main/java/com/lucas/pixgateway/pix/domain/PixStatus.java`
- `src/main/java/com/lucas/pixgateway/pix/domain/PixEvent.java`
- Matching unit tests under `src/test/java/com/lucas/pixgateway/pix/domain/`

## What to build

- `PixStatus`: `RECEBIDO`, `CONCLUIDO`, `FALHOU`, `DEVOLVIDO`. Allowed transitions only: `RECEBIDO → CONCLUIDO`, `RECEBIDO → FALHOU`, `CONCLUIDO → DEVOLVIDO`. Same-status is not a transition; it is a no-op handled by the application layer.
- `PixPayment`: `id`, `txid`, `chavePix`, `valor`, `appliedStatus`, `acceptedStatus`. Rules:
  - `txid`, `chavePix` required with length bounds matching the schema; `valor` is `BigDecimal` greater than zero with at most two decimal places.
  - A payment is created from a first accepted event: applied status starts `RECEBIDO`, accepted status is the event's target. A first target of `DEVOLVIDO` is invalid; there is nothing to return yet.
  - `accept(target)`: validates the transition from the current accepted status, then advances accepted status only. It never touches applied status.
  - `apply(target)`: validates the transition from the current applied status, then advances applied status. The consumer uses this in issue 06.
  - `valor` and `chavePix` are immutable; a method or check exists to verify a later event matches them.
- `PixEvent`: `endToEndId`, `txid`, `targetStatus`, `receivedAt`, and the payload hash used for duplicate/conflict detection. Two events with the same `endToEndId` are the same delivery; the hash decides duplicate versus conflict.

## Constraints

- Domain only: no Spring, JPA, or Kafka annotations or imports.
- No endpoint, service, or repository in this issue.
- Invalid input raises domain exceptions with clear messages; mapping them to HTTP is issue 03's job.

## TDD in this issue

Unit TDD, JUnit only. Cover at least: missing/oversized `txid` and `chavePix`; zero, negative, and three-decimal `valor`; creation with each first target including rejected `DEVOLVIDO`; every allowed and forbidden transition for both `accept` and `apply`; accepting `CONCLUIDO` then `DEVOLVIDO` while applied is still `RECEBIDO`; immutability mismatch detection; event identity by `endToEndId`.

## Acceptance checks

- [ ] `./mvnw test -Dtest='com.lucas.pixgateway.pix.domain.*'` passes.
- [ ] `./mvnw verify` passes, including the smoke test.
- [ ] No domain file imports Spring, JPA, or Kafka.
- [ ] CI is green.
