# Self-Hosting Plane with Docker

This guide walks you through a complete, production-ready Plane deployment using Docker Compose. Follow every step in order; skipping sections is the most common cause of first-time setup failures.

---

## Prerequisites

| Requirement    | Minimum                            | Notes                                  |
| -------------- | ---------------------------------- | -------------------------------------- |
| Docker Engine  | 24.x                               | `docker --version`                     |
| Docker Compose | v2.x                               | `docker compose version`               |
| RAM            | 4 GB                               | 8 GB recommended for teams >10 users   |
| CPU            | 2 cores                            | 4 cores recommended                    |
| Disk           | 20 GB free                         | For database, object storage, and logs |
| OS             | Linux, macOS, or Windows with WSL2 | Tested on Ubuntu 22.04 LTS             |

---

## Architecture overview

A Plane Docker deployment runs the following containers:

| Container     | Role                                                                       |
| ------------- | -------------------------------------------------------------------------- |
| `web`         | Next.js frontend app                                                       |
| `admin`       | God Mode admin panel                                                       |
| `space`       | Public Spaces (boards) app                                                 |
| `api`         | Django REST API (Gunicorn)                                                 |
| `worker`      | Celery worker — processes background tasks triggered by user actions       |
| `beat-worker` | Celery beat scheduler — runs timed jobs (email digests, cleanup, burndown) |
| `migrator`    | Runs Django migrations on startup (exits after completion)                 |
| `live`        | Real-time collaboration server                                             |
| `plane-db`    | PostgreSQL 15                                                              |
| `plane-redis` | Redis (Valkey 7.2)                                                         |
| `plane-mq`    | RabbitMQ 3.13 message broker                                               |
| `plane-minio` | MinIO object storage (optional — skip if using AWS S3)                     |
| `proxy`       | Nginx reverse proxy + TLS termination                                      |

**All containers except `migrator` must be running for full functionality.** Stopping `beat-worker` or `worker` disables background tasks (see [Background workers](#background-workers) below).

---

## Step 1 — Clone the repository

```bash
git clone https://github.com/makeplane/plane.git
cd plane
```

---

## Step 2 — Configure environment variables

### 2a — Root env file (infrastructure services)

```bash
cp .env.example .env
```

Edit `.env` and set at minimum:

```dotenv
# Change these from their defaults before first run
POSTGRES_PASSWORD=<strong-password>
RABBITMQ_PASSWORD=<strong-password>
AWS_ACCESS_KEY_ID=<your-key>
AWS_SECRET_ACCESS_KEY=<your-secret>
```

See [env-variable-reference.md](./env-variable-reference.md) for the full list.

### 2b — API env file (application settings)

```bash
cp apps/api/.env.example apps/api/.env
```

Edit `apps/api/.env` and set these **required** values before starting:

#### Critical — must set before first run

```dotenv
# Generate with: python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY=<64-character-random-string>

# Public URL of your Plane instance (used in email links)
WEB_URL=http://your-domain.example.com

# Match the passwords you set in .env above
POSTGRES_PASSWORD=<same-as-root-.env>
RABBITMQ_PASSWORD=<same-as-root-.env>
AWS_ACCESS_KEY_ID=<same-as-root-.env>
AWS_SECRET_ACCESS_KEY=<same-as-root-.env>
```

> **Why `SECRET_KEY` is critical:** If not set, Django generates a new random key on every container restart. This invalidates all existing user sessions — every user is logged out whenever the API container restarts, including during routine `docker compose up` calls.

#### Required for email delivery

```dotenv
EMAIL_HOST=smtp.your-provider.com
EMAIL_HOST_USER=your-smtp-username
EMAIL_HOST_PASSWORD=your-smtp-password
EMAIL_PORT=587
EMAIL_USE_TLS=1
EMAIL_FROM="Your Team <noreply@your-domain.example.com>"
```

Without a working email configuration, invitation emails, password resets, and activity notifications are silently dropped. You can also set email configuration through the God Mode admin panel after first login (at `/god-mode/`), which takes precedence over env vars.

#### Required for real-time collaboration

```dotenv
# Must match the value set for the Live container
LIVE_SERVER_SECRET_KEY=<random-string>
```

---

## Step 3 — Start services

```bash
docker compose up -d
```

The `migrator` container runs database migrations and exits. All other containers start and remain running. Verify everything is healthy:

```bash
docker compose ps
```

All containers except `plane-migrator` should show status `running` or `Up`.

---

## Step 4 — Create the first workspace

Open your browser at `http://your-domain.example.com` (or `http://localhost:80` for local deployments). Complete the onboarding wizard to create your first workspace and admin account.

---

## Step 5 — Configure email and integrations (God Mode)

Navigate to `http://your-domain.example.com/god-mode/` (or the path set in `ADMIN_BASE_PATH`). This admin panel lets you:

- Configure SMTP email settings (overrides env vars)
- Enable/disable OAuth providers
- Configure AI/GPT integration
- View instance health and telemetry

---

## Step 6 — (Optional) Configure TLS

To enable automatic Let's Encrypt certificates, set in your root `.env`:

```dotenv
CERT_EMAIL=admin@your-domain.example.com
SITE_ADDRESS=your-domain.example.com
```

For DNS challenge (wildcard certificates):

```dotenv
CERT_ACME_DNS="acme_dns <provider> <api-key>"
```

Then restart the proxy container:

```bash
docker compose restart proxy
```

---

## Background workers

Two background worker containers are required for full functionality:

### `worker` (Celery worker)

Processes tasks triggered by user actions: webhook delivery, file asset cleanup, activity log writes, export generation, and real-time notification queueing.

### `beat-worker` (Celery beat scheduler)

Runs scheduled jobs on a fixed timetable:

| Job                                 | Schedule (UTC)  | Effect if missing                         |
| ----------------------------------- | --------------- | ----------------------------------------- |
| Email notification digest           | Every 5 minutes | Notifications queue up but are never sent |
| Hard delete soft-deleted records    | Daily 00:00     | Disk fills up over time                   |
| Archive/close old issues            | Daily 01:00     | Issue automation never fires              |
| Delete expired export links         | Daily 01:30     | Stale S3 links accumulate                 |
| Delete unuploaded file assets       | Daily 02:00     | Orphaned uploads accumulate               |
| Clean up API activity logs          | Daily 02:30     | Log table grows without bound             |
| Clean up email notification logs    | Daily 02:45     | Log table grows without bound             |
| Clean up page version history       | Daily 03:00     | Version table grows without bound         |
| Clean up issue description versions | Daily 03:15     | Version table grows without bound         |
| Clean up webhook delivery logs      | Daily 03:30     | Log table grows without bound             |
| Push telemetry metrics              | Every 6 hours   | No operational impact                     |

**If `beat-worker` is not running, none of these scheduled jobs execute.** The most user-visible consequence is that email notifications stop delivering and Cycle burndown data goes stale.

To verify both workers are running:

```bash
docker compose ps worker beat-worker
```

Both should show status `Up`.

---

## Notification defaults

Out of the box, Plane sends email notifications for:

- Issue assignments, mentions, and status changes
- Project invitations
- Password resets and account activation

**Delivery mechanism:** The `worker` container queues notifications immediately when events occur. The `beat-worker` container batches and sends them every 5 minutes via the `stack_email_notification` Celery task.

**Result for new deployments:** Users will receive their first notification email within 5 minutes of the triggering event, provided:

1. `EMAIL_HOST` (and auth credentials) are configured correctly
2. Both `worker` and `beat-worker` containers are running
3. The target email address is reachable from the SMTP server

**Relevant env vars:**

| Variable                   | Default                               | Effect                                               |
| -------------------------- | ------------------------------------- | ---------------------------------------------------- |
| `EMAIL_HOST`               | — (no default)                        | SMTP server. Required — no email is sent without it. |
| `EMAIL_PORT`               | `587`                                 | SMTP port                                            |
| `EMAIL_USE_TLS`            | `1`                                   | Enable STARTTLS                                      |
| `EMAIL_FROM`               | `"Team Plane <team@mailer.plane.so>"` | Sender address users see                             |
| `EMAIL_LOG_RETENTION_DAYS` | `7`                                   | How long delivery logs are kept                      |

To test email delivery after setup, use the God Mode admin panel (`/god-mode/`) → Email settings → Send test email.

---

## Cycle burndown refresh

Cycle burndown charts display the number of open issues per day across a cycle's duration. This data is **not** updated by a separate cron job or a feature flag — it is computed on-demand from issue state history.

**What makes burndown go stale?** The burndown graph becomes stale when issue activity events stop being processed. This happens if the `worker` container is not running — activity writes back into the issue activity log are queued but never consumed.

**No additional configuration is required** beyond ensuring that `worker` and `beat-worker` are both running. There is no `CYCLE_BURNDOWN_*` env var, no separate cron entry, and no feature flag to enable.

**Checklist if burndown is not updating:**

1. Confirm `worker` is running: `docker compose ps worker`
2. Check worker logs for errors: `docker compose logs worker --tail=50`
3. Confirm `plane-mq` (RabbitMQ) is running and healthy: `docker compose ps plane-mq`
4. Confirm `RABBITMQ_*` credentials in `apps/api/.env` match those in root `.env`

---

## Common failure modes

### All users are logged out after every restart

**Cause:** `SECRET_KEY` is not set. Django generates a new key on each start, invalidating sessions.  
**Fix:** Set a stable `SECRET_KEY` in `apps/api/.env` (see Step 2b).

### Invitation emails are not received

**Cause:** `EMAIL_HOST` is not configured, or SMTP credentials are wrong.  
**Fix:** Set `EMAIL_HOST`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` in `apps/api/.env`. Verify with God Mode → Email → Send test email.

### File uploads fail or return 403

**Cause:** `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in `apps/api/.env` do not match those in root `.env` (used to initialise MinIO).  
**Fix:** Ensure both env files use identical credentials.

### Notifications stop delivering after a period of normal operation

**Cause:** `beat-worker` crashed or was stopped.  
**Fix:** `docker compose up -d beat-worker`. Check logs: `docker compose logs beat-worker`.

### Real-time collaboration (live editing) does not work

**Cause:** `LIVE_SERVER_SECRET_KEY` in `apps/api/.env` does not match the Live container config.  
**Fix:** Set a consistent random value in both places and restart: `docker compose restart api live`.

### Burndown chart is frozen / not updating

**Cause:** `worker` container is down, so issue activity events are not being processed.  
**Fix:** `docker compose up -d worker`. Check: `docker compose logs worker`.

---

## Upgrading

```bash
git pull
docker compose pull
docker compose up -d
```

The `migrator` container runs new database migrations automatically on startup.

---

## Monitoring

Check all container health at once:

```bash
docker compose ps
docker compose logs --tail=100 api worker beat-worker
```

For ongoing monitoring, consider exporting logs to a log aggregation service or checking the God Mode dashboard for instance-level health indicators.

---

## Further reading

- [Environment Variable Reference](./env-variable-reference.md) — complete table of every variable
- [Gap Audit Report](./gap-audit-report.md) — record of every documentation gap found and resolved
