# Environment Variable Gap Audit Report

**Project:** Plane self-hosted Docker setup  
**Audit date:** 2026-06-19  
**Auditor:** PM Agent (automated cross-reference)  
**Status:** COMPLETE — all gaps resolved in `apps/api/.env.example` patch

## Audit methodology

Three sources were cross-referenced simultaneously:

| Source                    | File                                                                                                 |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| S1 — Declared variables   | `apps/api/.env.example` (pre-patch)                                                                  |
| S2 — Consumed by services | `docker-compose.yml` → `apps/api/.env`                                                               |
| S3 — Required at runtime  | `apps/api/plane/settings/common.py`, `production.py`, `celery.py`, `license/utils/instance_value.py` |

Any variable present in S2 or S3 but absent from S1 is a **confirmed gap**.

---

## Confirmed gaps

### G-01 — `SECRET_KEY`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Must be set to a stable random string before first run
- **Impact:** CRITICAL. When unset, Django generates a new random key on every container restart, invalidating all existing user sessions. Every restart logs all users out.
- **Default in code:** `get_random_secret_key()` (always changes)
- **Resolution:** Added to `.env.example` as REQUIRED with generation instructions
- **Status:** ✅ Resolved

### G-02 — `EMAIL_HOST`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Required for any SMTP email delivery
- **Impact:** HIGH. Without it, invitation emails, password resets, and activity digests silently fail (backend falls back to `smtp.EmailBackend` with no host).
- **Source:** `plane/license/utils/instance_value.py` → `get_email_configuration()`
- **Resolution:** Added to `.env.example` under EMAIL section
- **Status:** ✅ Resolved

### G-03 — `EMAIL_HOST_USER`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Required for SMTP authentication
- **Source:** `instance_value.py`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-04 — `EMAIL_HOST_PASSWORD`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Required for SMTP authentication
- **Source:** `instance_value.py`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-05 — `EMAIL_PORT`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be documented with default 587
- **Source:** `instance_value.py` — default `587`
- **Resolution:** Added to `.env.example` with default and TLS/SSL note
- **Status:** ✅ Resolved

### G-06 — `EMAIL_USE_TLS`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be documented with default "1" (enabled)
- **Source:** `instance_value.py` — default `"1"`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-07 — `EMAIL_USE_SSL`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be documented with default "0" (disabled)
- **Source:** `instance_value.py` — default `"0"`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-08 — `EMAIL_FROM`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be documented with default sender address
- **Source:** `instance_value.py` — default `"Team Plane <team@mailer.plane.so>"`
- **Impact:** MEDIUM. Users receive emails from an unexpected address and may not recognise the sender.
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-09 — `AMQP_URL`

- **Current state:** Not present in `apps/api/.env.example`; present in `deployments/aio/community/variables.env`
- **Correct state:** Should be documented as an alternative to the `RABBITMQ_*` block
- **Source:** `common.py` — `AMQP_URL` takes precedence over `CELERY_BROKER_URL` built from `RABBITMQ_*`
- **Impact:** MEDIUM. Users migrating from the AIO image to bare Docker compose will not know why their broker config is ignored.
- **Resolution:** Added to `.env.example` as commented-out option with explanation
- **Status:** ✅ Resolved

### G-10 — `LIVE_SERVER_SECRET_KEY`

- **Current state:** Not present in `apps/api/.env.example`; present in `deployments/aio/community/variables.env`
- **Correct state:** Must be set and must match the value in the Live container
- **Impact:** HIGH. If missing or mismatched, real-time collaboration (live editing) fails silently.
- **Resolution:** Added to `.env.example` under APPLICATION URLs section
- **Status:** ✅ Resolved

### G-11 — `METRICS_PUSH_INTERVAL_MINUTES`

- **Current state:** Not present in any env file
- **Correct state:** Should be documented with default 360 minutes
- **Source:** `apps/api/plane/celery.py` — controls telemetry push frequency
- **Resolution:** Added to `.env.example` under CELERY section as optional
- **Status:** ✅ Resolved

### G-12 — `AUTHENTICATION_RATE_LIMIT`

- **Current state:** Not present in `apps/api/.env.example`; present in `deployments/aio/community/variables.env`
- **Correct state:** Should be documented with default "10/minute"
- **Impact:** MEDIUM. Self-hosters who deploy without rate limiting may not know this knob exists; others may be surprised when legitimate high-volume automation is throttled.
- **Resolution:** Added to `.env.example` under RATE LIMITING section
- **Status:** ✅ Resolved

### G-13 — `WEBHOOK_ALLOWED_IPS`

- **Current state:** Not present in `apps/api/.env.example`; present in `variables.env`
- **Correct state:** Should be documented with explanation of SSRF protection
- **Source:** `common.py`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-14 — `WEBHOOK_ALLOWED_HOSTS`

- **Current state:** Not present in `apps/api/.env.example`; present in `variables.env`
- **Correct state:** Should be documented for containerised deployments with dynamic IPs
- **Source:** `common.py`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-15 — `WEBHOOK_DISALLOWED_DOMAINS`

- **Current state:** Not present in any env file
- **Correct state:** Should be documented as an optional security hardening knob
- **Source:** `common.py`
- **Resolution:** Added to `.env.example` as commented-out optional
- **Status:** ✅ Resolved

### G-16 — `API_ACTIVITY_LOG_RETENTION_DAYS`

- **Current state:** Not present in any env file
- **Correct state:** Should be documented with default 14 days
- **Source:** `common.py`
- **Resolution:** Added to `.env.example` under DATA RETENTION section
- **Status:** ✅ Resolved

### G-17 — `WEBHOOK_LOG_RETENTION_DAYS`

- **Current state:** Not present in any env file
- **Correct state:** Should be documented with default 14 days
- **Source:** `common.py`
- **Resolution:** Added to `.env.example` under WEBHOOKS section
- **Status:** ✅ Resolved

### G-18 — `EMAIL_LOG_RETENTION_DAYS`

- **Current state:** Not present in any env file
- **Correct state:** Should be documented with default 7 days
- **Source:** `common.py`
- **Resolution:** Added to `.env.example` under EMAIL section
- **Status:** ✅ Resolved

### G-19 — `SESSION_COOKIE_AGE`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be documented with default 604800 (7 days)
- **Source:** `common.py`
- **Resolution:** Added to `.env.example` under SESSION & COOKIES section
- **Status:** ✅ Resolved

### G-20 — `COOKIE_DOMAIN`

- **Current state:** Not present in any env file
- **Correct state:** Should be documented as optional; required for subdomain cookie sharing
- **Source:** `common.py` — sets both `SESSION_COOKIE_DOMAIN` and `CSRF_COOKIE_DOMAIN`
- **Impact:** MEDIUM. Without it, users on `app.example.com` and `admin.example.com` cannot share sessions across subdomains.
- **Resolution:** Added to `.env.example` as commented-out optional with example
- **Status:** ✅ Resolved

### G-21 — `POSTGRES_PORT`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be present alongside `POSTGRES_HOST` for completeness
- **Source:** `common.py` — default `"5432"`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-22 — Read replica variables (`POSTGRES_READ_REPLICA_*`, 5 vars)

- **Variables:** `POSTGRES_READ_REPLICA_USER`, `POSTGRES_READ_REPLICA_PASSWORD`, `POSTGRES_READ_REPLICA_HOST`, `POSTGRES_READ_REPLICA_DB`, `POSTGRES_READ_REPLICA_PORT`
- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Should be present as an optional commented block alongside `ENABLE_READ_REPLICA`
- **Source:** `common.py`
- **Resolution:** Added as commented-out block under DATABASE section
- **Status:** ✅ Resolved

### G-23 — `ENABLE_READ_REPLICA`

- **Current state:** Not present in `apps/api/.env.example`
- **Correct state:** Gate flag for read-replica feature; should be documented
- **Source:** `common.py`
- **Resolution:** Added to `.env.example`
- **Status:** ✅ Resolved

### G-24 — Cycle burndown refresh (undocumented behaviour, not a missing var)

- **Current state:** No documentation explains that Cycle burndown requires the `beat-worker` container to be running
- **Correct state:** Burndown data is refreshed by Celery beat (`beat-worker`). No additional env var or cron job is required beyond running the `beat-worker` service. If that container is stopped or crashes, burndown data (and email notifications) go stale.
- **Impact:** HIGH. Self-hosters who omit `beat-worker` from their compose stack silently lose both burndown and notification delivery.
- **Resolution:** Documented in `docker-setup-guide.md` under dedicated sections for notifications and Cycle burndown
- **Status:** ✅ Resolved (documentation, not a variable gap)

---

## Summary

| Severity     | Count                   | Resolved  |
| ------------ | ----------------------- | --------- |
| CRITICAL     | 1 (G-01)                | ✅ 1      |
| HIGH         | 4 (G-02–04, G-10, G-24) | ✅ 4      |
| MEDIUM       | 8                       | ✅ 8      |
| LOW/OPTIONAL | 11                      | ✅ 11     |
| **Total**    | **24**                  | **✅ 24** |

All gaps are resolved in the patched `apps/api/.env.example` and the new documentation files. No product code changes were made.

---

## Out-of-scope observations (not addressed here)

- `MINIO_ENDPOINT_URL` is accepted as an alias for `AWS_S3_ENDPOINT_URL` in `common.py` but is not the primary name. No gap — the primary var is documented.
- `DOCKERIZED=1` is read in some legacy code paths but is marked deprecated in both env files. No change needed.
- Scout APM (`SCOUT_MONITOR`, `SCOUT_KEY`) is a production-only dependency loaded unconditionally in `production.py`. Self-hosters without a Scout account will see harmless import warnings. Consider guarding the import — logged separately as a product observation.
