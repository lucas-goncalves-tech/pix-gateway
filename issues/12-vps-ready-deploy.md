# 12 — VPS-ready deploy

## Goal

The full stack runs on one VPS behind nginx with TLS, provider-agnostic, secrets only from the environment, with backups that have been restore-tested. Readiness is proven on a clean machine; choosing a provider is not part of this issue.

## Prerequisites

- 10 — Dockerfile and healthcheck.
- 11 — OWASP verification passed before public exposure.
- 01 — CI, extended here with the image build.

## Files you create in this issue

- `docker-compose.prod.yml`
- `.env.example`
- `nginx/default.conf`
- Update `.github/workflows/ci.yml`: Docker image build step only.
- Update `README.md`: deploy section only.

## What to build

- `docker-compose.prod.yml` with services `nginx`, `app`, `postgres`, `kafka`:
  - Only nginx publishes ports (80/443). App, PostgreSQL, and Kafka stay on the internal network; `docker compose ps` proves it.
  - App uses the image from issue 10, prod profile, `restart: unless-stopped`, healthcheck, and depends on healthy PostgreSQL/Kafka. Flyway migrates on startup; a failed migration fails the deploy loudly.
  - PostgreSQL and Kafka data on named volumes. Kafka single-broker KRaft with internal advertised listeners only; document that this is a portfolio-scale choice, not a production Kafka topology.
  - Resource limits and log rotation so a small VPS survives the stack.
- `nginx/default.conf`: reverse proxy to the app, HTTP to HTTPS redirect, TLS termination with Let's Encrypt certificates (certbot renewal documented), security headers, request body size cap matching issue 11, forwarded headers set explicitly. The app trusts forwarded headers only from the proxy.
- `.env.example`: placeholder keys only, exactly the names the app reads: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `KAFKA_BOOTSTRAP_SERVERS`, `PIX_WEBHOOK_HMAC_SECRET`, `PIX_WEBHOOK_HMAC_SECRET_PREVIOUS`, `PIX_READ_API_KEY`, `PIX_ADMIN_API_KEY`, `SERVER_PORT`. The real `.env` lives only on the server and is gitignored since issue 01.
- CI builds the Docker image after tests, coverage, secret, and vulnerability gates pass. No registry push yet; no provider or registry has been chosen.
- Backups: scheduled `pg_dump` from the prod compose with retention, plus a documented restore procedure that is executed once against a scratch database with row counts compared.
- README deploy section: copy project, create `.env` from the example with strong generated secrets, obtain certificates, start prod compose, verify health over HTTPS, send a signed test webhook, query with the read key, where logs live and what to alert on (from issue 11).

## Constraints

- Provider-agnostic: no provider name, CLI, or Terraform.
- No secret in git or in the image. Test secrets from local development must not work in prod; issue 11's fail-fast checks enforce this.
- Webhook and query traffic reach the app only through nginx; direct app-port access from outside must fail.

## Acceptance checks

- [ ] On a clean machine, prod compose starts; the API answers over HTTPS with a valid certificate; HTTP redirects.
- [ ] External port scan shows only 80/443; app, database, and Kafka ports refuse external connections.
- [ ] Signed test webhook through the public URL is accepted and queryable with the read key; unsigned and unauthenticated calls are rejected.
- [ ] Restarting the stack preserves payments; killing the app container recovers to healthy.
- [ ] A backup is taken and restored into a scratch database; row counts match.
- [ ] CI is green including the image build; `./mvnw verify` passes with all gates.
- [ ] `.env` is untracked, `.env.example` contains placeholders only, and no local test secret works against the prod configuration.
## Exact security defaults

- Logs: Docker `json-file` driver, `max-size: 10m`, `max-file: 5` per service. A cron job every 5 minutes checks the health endpoint and the audit thresholds from issue 11 and appends breaches to an alerts log on the VPS. This is log-based alerting without a paging service, stated honestly; wiring it to email or a chat webhook is operator configuration, not application code.
- Backups: daily `pg_dump`, encrypted with **age** to a public key whose private key stays off the VPS, retention 7 daily and 4 weekly, restore test decrypts with the offline key.
