# 11 — OWASP hardening + verification

## Goal

Verify the system category by category against the OWASP Top 10:2025 and close the remaining gaps before anything is exposed on a VPS. Controls that belong to earlier issues already exist; this issue adds the cross-cutting ones and proves all of them.

## Prerequisites

- 01–10. In particular the security foundation (03), scoped keys (03, 06, 07), and audit logging hooks.

## Files you create in this issue

- `src/main/java/com/lucas/pixgateway/shared/security/RateLimitFilter.java`
- Update `pom.xml` (Bucket4j, dependency vulnerability plugin), `.github/workflows/ci.yml` (vulnerability gate), `SecurityConfig` and `application.yml` from earlier issues.
- Security tests under `src/test/java/com/lucas/pixgateway/security/`.

## What to build, by category

- **A01 Broken Access Control:** test matrix proving deny-by-default: every endpoint without credentials, with the read key, with the admin key, and with the HMAC secret misused as a key. Actuator beyond health is unreachable. OpenAPI is disabled in prod. No code path fetches client-supplied URLs; state SSRF non-applicability in the README matrix.
- **A02 Security Misconfiguration:** security headers on API responses, CORS denied by default, error bodies free of stack traces and SQL, prod profile fails fast on missing or weak secrets and on dev-default credentials.
- **A03 Software Supply Chain Failures:** dependency vulnerability scan as a CI gate with a documented severity threshold and suppression process; secret scan already in CI from 01; actions and base images pinned; Maven wrapper verified. A deliberately vulnerable dependency version in a scratch branch must fail CI.
- **A04 Cryptographic Failures:** tests for signature tampering, stale timestamp, previous-secret rotation window closing, constant-time comparison in place, masked `chavePix` in responses and logs, secret length enforcement.
- **A05 Injection:** oversized and malformed fields rejected; sort allowlist enforced; a `txid` containing SQL or log-forging characters is treated as data and sanitized in logs; no string-built queries anywhere, verified by review checklist in the pull request.
- **A06 Insecure Design:** abuse cases as tests: replayed webhook, conflicting `endToEndId` reuse, amount/field boundary values, invalid lifecycle jumps, duplicate flood. Rate limits below are part of this.
- **A07 Authentication Failures:** `RateLimitFilter` with Bucket4j: strict limits on signature failures and API-key failures per source, a sane ceiling on webhook and query traffic, 429 with retry hint. Limits are configuration; test configuration does not disable the filter wholesale. Document that in-memory limiting is per-instance and what changes with multiple instances behind nginx.
- **A08 Software/Data Integrity Failures:** consumer rejects unknown payload schema versions to DLQ; replay revalidates through the consumer; Flyway checksum validation on startup; image and dependency integrity from A03.
- **A09 Security Logging & Alerting Failures:** structured audit events for signature failure, auth failure, duplicate, conflict, dead letter, and replay, each with correlation id and no secrets or full Pix keys; a documented log-review/alerting note for the VPS in issue 12.
- **A10 Mishandling of Exceptional Conditions:** request body size cap, pagination bounds from 07 re-verified, database-down behavior returns 503 without partial writes, Kafka-down behavior from 05/08 re-verified, poison messages dead-letter without blocking the partition.

## Constraints

- No new domain feature. Hardening must not change endpoint contracts; if a status code changes, update the owning issue's tests with it.
- Rate limiting must not break the concurrency tests from 04 and 08; tune test limits deliberately.

## Acceptance checks

- [ ] The A01 access matrix test passes for every endpoint and credential combination.
- [ ] Auth-failure rate limiting returns 429 after the configured burst; normal traffic is unaffected.
- [ ] CI fails on a deliberately vulnerable dependency and on a committed secret; both proofs documented.
- [ ] Prod profile with a missing or short secret refuses to start.
- [ ] README OWASP matrix matches what the tests actually prove; no category claims more than the evidence.
- [ ] `./mvnw verify` passes with the coverage gate; CI is green.
## Exact security defaults

- Rate limits (Bucket4j, per source IP unless stated): webhook 120/minute; signature failures 10/minute, then 429 for the remainder of the window; read API 120/minute per API key; admin replay 10/minute per API key; invalid API key attempts 10/minute. Limits are configuration with these defaults; tests override them explicitly.
- Security headers on every API response: `Strict-Transport-Security: max-age=31536000; includeSubDomains` (HTTPS only), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`, `Referrer-Policy: no-referrer`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, `Cache-Control: no-store` on authenticated responses.
- Dependency gate: OWASP Dependency-Check, fail CVSS 7.0+, suppressions expire within 90 days. Secret gate: gitleaks, any finding fails.
- Audit metrics: Micrometer counters `security.signature.failures`, `security.auth.failures`, `pix.webhook.duplicates`, `pix.dead_letters`, `pix.replays`, exposed only on the admin-authenticated metrics endpoint. Alert thresholds for issue 12: more than 20 auth or signature failures in 5 minutes, any dead letter, health check failure.
