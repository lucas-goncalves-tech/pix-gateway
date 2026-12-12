# 10 — Docker + polish

## Goal

Someone else can run the project locally from the README alone, the Docker image builds, and the portfolio story is documented honestly. No new production logic.

## Prerequisites

- 01–09. The Dockerfile built here is what issue 12 deploys.

## Files you create in this issue

- `Dockerfile`, `.dockerignore`
- Update `README.md`: run guide and portfolio sections only.

## What to build

- Multi-stage `Dockerfile`: Maven build stage, slim JRE runtime stage, non-root user, pinned base image tags. The image contains no secrets and no local environment files; `.dockerignore` excludes `target/`, `.git`, and `.env*` except the example added in 12.
- Healthcheck against `/actuator/health` using a tool that exists in the runtime image; verify it actually reports healthy, not merely that the line is present.
- Clean-state run: `docker compose up -d`, `./mvnw spring-boot:run` with documented local test secrets, health UP, OpenAPI reachable in dev profile listing webhook, query, and replay endpoints with their security requirements.
- README run guide with exact commands in order, including how to sign a webhook locally: a short shell example computing the timestamp and HMAC over the raw body with the test secret, sending it, then querying the payment with the read key. Following the guide verbatim must work; test it from a fresh clone.
- README portfolio section in your own words: what the project proves, what is simulated, the accepted-vs-applied design, and what you learned. No claim of real Pix, real money, or provider integration.

## Constraints

- No new endpoint or feature. Fixing a run-guide blocker in earlier code is allowed and noted.
- Example secrets in the README are clearly labeled test-only and match the local compose defaults.

## Acceptance checks

- [ ] `docker build -t pix-gateway:local .` succeeds; the container runs as non-root and its healthcheck passes against compose PostgreSQL/Kafka.
- [ ] A fresh clone plus README instructions produces a working signed-webhook-to-query flow with no undocumented step.
- [ ] `./mvnw verify` passes with the coverage gate; CI is green.
- [ ] OpenAPI in dev lists all endpoints; in prod profile it is disabled (verified by a test or profile run).
