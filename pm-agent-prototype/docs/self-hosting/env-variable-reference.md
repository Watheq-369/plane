# Environment Variable Reference — Plane Self-Hosted (Docker)

This table covers every environment variable consumed by the Plane API service (`apps/api/.env`) and the infrastructure services defined in `docker-compose.yml`.

**Columns:**

- **Required** — `Yes` = no safe default, must be set before first run. `No` = has a working default.
- **Default** — value used when the variable is absent. `—` means no default (behaviour undefined if absent).

---

## Security

| Variable               | Service | Description                                                                                                                   | Type          | Default                        | Required |
| ---------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------ | -------- |
| `SECRET_KEY`           | API     | Django secret key for signing sessions and CSRF tokens. Must be a stable random string. Changing it invalidates all sessions. | String (hex)  | Random (changes every restart) | **Yes**  |
| `DEBUG`                | API     | Enable Django debug mode. Never set to 1 in production.                                                                       | Integer (0/1) | `0`                            | No       |
| `ALLOWED_HOSTS`        | API     | Comma-separated list of valid hostnames for the API.                                                                          | String        | `*`                            | No       |
| `CORS_ALLOWED_ORIGINS` | API     | Comma-separated list of origins allowed for CORS requests. Leave empty to allow all.                                          | String        | (empty — allows all)           | No       |
| `COOKIE_DOMAIN`        | API     | Domain scope for session and CSRF cookies. Set to `.example.com` to share across subdomains.                                  | String        | `None`                         | No       |

---

## Database (PostgreSQL)

| Variable            | Service       | Description                                                              | Type    | Default                    | Required                              |
| ------------------- | ------------- | ------------------------------------------------------------------------ | ------- | -------------------------- | ------------------------------------- |
| `DATABASE_URL`      | API           | Full PostgreSQL connection URL. Takes precedence over `POSTGRES_*` vars. | URL     | —                          | No (either this or POSTGRES\_\* vars) |
| `POSTGRES_USER`     | API, plane-db | PostgreSQL username.                                                     | String  | `plane`                    | No                                    |
| `POSTGRES_PASSWORD` | API, plane-db | PostgreSQL password.                                                     | String  | `plane`                    | No                                    |
| `POSTGRES_HOST`     | API           | PostgreSQL hostname.                                                     | String  | —                          | Yes (if not using DATABASE_URL)       |
| `POSTGRES_DB`       | API, plane-db | PostgreSQL database name.                                                | String  | `plane`                    | No                                    |
| `POSTGRES_PORT`     | API           | PostgreSQL port.                                                         | Integer | `5432`                     | No                                    |
| `PGDATA`            | plane-db      | PostgreSQL data directory inside the container.                          | Path    | `/var/lib/postgresql/data` | No                                    |

### Read replica (optional)

| Variable                         | Service | Description                                                                     | Type          | Default | Required |
| -------------------------------- | ------- | ------------------------------------------------------------------------------- | ------------- | ------- | -------- |
| `ENABLE_READ_REPLICA`            | API     | Set to `1` to route read queries to a replica.                                  | Integer (0/1) | `0`     | No       |
| `DATABASE_READ_REPLICA_URL`      | API     | Full URL for the read replica. Takes precedence over `POSTGRES_READ_REPLICA_*`. | URL           | —       | No       |
| `POSTGRES_READ_REPLICA_USER`     | API     | Replica username.                                                               | String        | —       | No       |
| `POSTGRES_READ_REPLICA_PASSWORD` | API     | Replica password.                                                               | String        | —       | No       |
| `POSTGRES_READ_REPLICA_HOST`     | API     | Replica hostname.                                                               | String        | —       | No       |
| `POSTGRES_READ_REPLICA_DB`       | API     | Replica database name.                                                          | String        | —       | No       |
| `POSTGRES_READ_REPLICA_PORT`     | API     | Replica port.                                                                   | Integer       | `5432`  | No       |

---

## Redis

| Variable     | Service | Description                                                                         | Type    | Default                     | Required |
| ------------ | ------- | ----------------------------------------------------------------------------------- | ------- | --------------------------- | -------- |
| `REDIS_HOST` | API     | Redis hostname.                                                                     | String  | `plane-redis`               | No       |
| `REDIS_PORT` | API     | Redis port.                                                                         | Integer | `6379`                      | No       |
| `REDIS_URL`  | API     | Full Redis connection URL. Used directly by Django cache and Celery result backend. | URL     | `redis://plane-redis:6379/` | No       |

---

## Message Broker (RabbitMQ / Celery)

| Variable                        | Service           | Description                                                        | Type    | Default    | Required                              |
| ------------------------------- | ----------------- | ------------------------------------------------------------------ | ------- | ---------- | ------------------------------------- |
| `AMQP_URL`                      | API               | Full AMQP connection URL. Takes precedence over `RABBITMQ_*` vars. | URL     | —          | No (either this or RABBITMQ\_\* vars) |
| `RABBITMQ_HOST`                 | API, plane-mq     | RabbitMQ hostname.                                                 | String  | `plane-mq` | No                                    |
| `RABBITMQ_PORT`                 | API, plane-mq     | RabbitMQ AMQP port.                                                | Integer | `5672`     | No                                    |
| `RABBITMQ_USER`                 | API, plane-mq     | RabbitMQ username.                                                 | String  | `plane`    | No                                    |
| `RABBITMQ_PASSWORD`             | API, plane-mq     | RabbitMQ password.                                                 | String  | `plane`    | No                                    |
| `RABBITMQ_VHOST`                | API, plane-mq     | RabbitMQ virtual host.                                             | String  | `plane`    | No                                    |
| `METRICS_PUSH_INTERVAL_MINUTES` | API (beat-worker) | How often the beat worker pushes telemetry metrics, in minutes.    | Integer | `360`      | No                                    |

---

## Object Storage (S3 / MinIO)

| Variable                | Service          | Description                                                                | Type          | Default          | Required               |
| ----------------------- | ---------------- | -------------------------------------------------------------------------- | ------------- | ---------------- | ---------------------- |
| `AWS_ACCESS_KEY_ID`     | API, plane-minio | S3/MinIO access key ID.                                                    | String        | `access-key`     | Yes (for file uploads) |
| `AWS_SECRET_ACCESS_KEY` | API, plane-minio | S3/MinIO secret access key.                                                | String        | `secret-key`     | Yes (for file uploads) |
| `AWS_S3_BUCKET_NAME`    | API              | S3/MinIO bucket name for uploaded files.                                   | String        | `uploads`        | No                     |
| `AWS_REGION`            | API              | AWS region (leave empty for MinIO).                                        | String        | `""`             | No                     |
| `AWS_S3_ENDPOINT_URL`   | API              | S3-compatible endpoint URL. Set to MinIO URL for local storage.            | URL           | —                | Yes (for MinIO)        |
| `USE_MINIO`             | API              | Set to `1` when using the bundled MinIO container. Affects URL generation. | Integer (0/1) | `0`              | No                     |
| `MINIO_ENDPOINT_SSL`    | API, proxy       | Set to `1` when MinIO is served over HTTPS.                                | Integer (0/1) | `0`              | No                     |
| `FILE_SIZE_LIMIT`       | API, proxy       | Maximum file upload size in bytes.                                         | Integer       | `5242880` (5 MB) | No                     |
| `SIGNED_URL_EXPIRATION` | API              | Pre-signed URL expiration in seconds.                                      | Integer       | `3600`           | No                     |

---

## Email (SMTP)

All email variables are read via the instance configuration layer (`get_email_configuration()`). Values can also be set through the God Mode admin panel after first login, which takes precedence over env vars.

| Variable                   | Service | Description                                                   | Type         | Default                               | Required                     |
| -------------------------- | ------- | ------------------------------------------------------------- | ------------ | ------------------------------------- | ---------------------------- |
| `EMAIL_HOST`               | API     | SMTP server hostname.                                         | String       | —                                     | **Yes** (for email delivery) |
| `EMAIL_HOST_USER`          | API     | SMTP username.                                                | String       | —                                     | Yes (if SMTP requires auth)  |
| `EMAIL_HOST_PASSWORD`      | API     | SMTP password.                                                | String       | —                                     | Yes (if SMTP requires auth)  |
| `EMAIL_PORT`               | API     | SMTP port. 587 for STARTTLS, 465 for SSL.                     | Integer      | `587`                                 | No                           |
| `EMAIL_USE_TLS`            | API     | Enable STARTTLS. Set to `0` if using SSL (`EMAIL_USE_SSL=1`). | String (0/1) | `"1"`                                 | No                           |
| `EMAIL_USE_SSL`            | API     | Enable SSL. Mutually exclusive with `EMAIL_USE_TLS`.          | String (0/1) | `"0"`                                 | No                           |
| `EMAIL_FROM`               | API     | "From" address on outgoing emails.                            | String       | `"Team Plane <team@mailer.plane.so>"` | No                           |
| `EMAIL_LOG_RETENTION_DAYS` | API     | Days to retain email notification log records.                | Integer      | `7`                                   | No                           |

---

## Application URLs

| Variable                 | Service | Description                                                                              | Type   | Default      | Required                |
| ------------------------ | ------- | ---------------------------------------------------------------------------------------- | ------ | ------------ | ----------------------- |
| `WEB_URL`                | API     | Public URL of the main web app. Used in email links and MinIO domain config.             | URL    | —            | **Yes**                 |
| `APP_BASE_URL`           | API     | Base URL of the web app container.                                                       | URL    | —            | No                      |
| `APP_BASE_PATH`          | API     | URL path prefix for the web app.                                                         | String | `/`          | No                      |
| `ADMIN_BASE_URL`         | API     | Base URL of the God Mode admin panel.                                                    | URL    | —            | No                      |
| `ADMIN_BASE_PATH`        | API     | URL path prefix for the admin panel.                                                     | String | `/god-mode/` | No                      |
| `SPACE_BASE_URL`         | API     | Base URL of the Spaces (public boards) app.                                              | URL    | —            | No                      |
| `SPACE_BASE_PATH`        | API     | URL path prefix for Spaces.                                                              | String | `/spaces/`   | No                      |
| `LIVE_BASE_URL`          | API     | Base URL of the Live (real-time collaboration) server.                                   | URL    | —            | No                      |
| `LIVE_BASE_PATH`         | API     | URL path prefix for the Live server.                                                     | String | `/live/`     | No                      |
| `LIVE_SERVER_SECRET_KEY` | API     | Shared secret between the API and the Live server. Must match the Live container config. | String | —            | **Yes** (if using Live) |

---

## Rate Limiting

| Variable                    | Service | Description                                                                          | Type   | Default       | Required |
| --------------------------- | ------- | ------------------------------------------------------------------------------------ | ------ | ------------- | -------- |
| `API_KEY_RATE_LIMIT`        | API     | DRF throttle rate for API-key-authenticated requests. Format: `"<n>/<period>"`.      | String | `"60/minute"` | No       |
| `AUTHENTICATION_RATE_LIMIT` | API     | Throttle rate for anonymous authentication endpoints (magic-link, sign-in, sign-up). | String | `"10/minute"` | No       |

---

## Sessions & Cookies

| Variable                     | Service | Description                                | Type         | Default           | Required |
| ---------------------------- | ------- | ------------------------------------------ | ------------ | ----------------- | -------- |
| `SESSION_COOKIE_AGE`         | API     | Session lifetime in seconds.               | Integer      | `604800` (7 days) | No       |
| `SESSION_COOKIE_NAME`        | API     | Name of the session cookie.                | String       | `"session-id"`    | No       |
| `COOKIE_DOMAIN`              | API     | Domain scope for session and CSRF cookies. | String       | `None`            | No       |
| `SESSION_SAVE_EVERY_REQUEST` | API     | Refresh session expiry on every request.   | String (0/1) | `"0"`             | No       |
| `ADMIN_SESSION_COOKIE_AGE`   | API     | Admin session lifetime in seconds.         | Integer      | `3600`            | No       |

---

## Webhooks

| Variable                     | Service | Description                                                                 | Type    | Default     | Required |
| ---------------------------- | ------- | --------------------------------------------------------------------------- | ------- | ----------- | -------- |
| `WEBHOOK_ALLOWED_IPS`        | API     | Comma-separated IPs/CIDR ranges allowed as webhook targets even if private. | String  | `""` (none) | No       |
| `WEBHOOK_ALLOWED_HOSTS`      | API     | Comma-separated hostnames that bypass the private-IP SSRF check.            | String  | `""` (none) | No       |
| `WEBHOOK_DISALLOWED_DOMAINS` | API     | Comma-separated domains to block as webhook targets.                        | String  | `""` (none) | No       |
| `WEBHOOK_LOG_RETENTION_DAYS` | API     | Days to retain webhook delivery log records.                                | Integer | `14`        | No       |

---

## Data Retention

| Variable                          | Service | Description                                               | Type    | Default | Required |
| --------------------------------- | ------- | --------------------------------------------------------- | ------- | ------- | -------- |
| `HARD_DELETE_AFTER_DAYS`          | API     | Days before soft-deleted records are permanently removed. | Integer | `60`    | No       |
| `API_ACTIVITY_LOG_RETENTION_DAYS` | API     | Days to retain API request/response activity logs.        | Integer | `14`    | No       |

---

## Proxy & Network

| Variable            | Service | Description                                                  | Type    | Default                                          | Required |
| ------------------- | ------- | ------------------------------------------------------------ | ------- | ------------------------------------------------ | -------- |
| `LISTEN_HTTP_PORT`  | proxy   | Host port to bind for HTTP traffic.                          | Integer | `80`                                             | No       |
| `LISTEN_HTTPS_PORT` | proxy   | Host port to bind for HTTPS traffic.                         | Integer | `443`                                            | No       |
| `FILE_SIZE_LIMIT`   | proxy   | Maximum file upload size enforced at the proxy layer.        | Integer | `5242880`                                        | No       |
| `CERT_EMAIL`        | proxy   | Email address for Let's Encrypt ACME certificate requests.   | String  | `""`                                             | No       |
| `CERT_ACME_CA`      | proxy   | ACME CA directory URL.                                       | URL     | `https://acme-v02.api.letsencrypt.org/directory` | No       |
| `CERT_ACME_DNS`     | proxy   | DNS-01 ACME challenge config for wildcard certificates.      | String  | `""`                                             | No       |
| `SITE_ADDRESS`      | proxy   | Address the proxy listens on.                                | String  | `:80`                                            | No       |
| `TRUSTED_PROXIES`   | proxy   | CIDR ranges of trusted upstream proxies.                     | String  | `0.0.0.0/0`                                      | No       |
| `GUNICORN_WORKERS`  | API     | Number of Gunicorn worker processes. Rule of thumb: 2×CPU+1. | Integer | `2`                                              | No       |

---

## Optional Integrations

| Variable                 | Service | Description                                              | Type         | Default | Required |
| ------------------------ | ------- | -------------------------------------------------------- | ------------ | ------- | -------- |
| `UNSPLASH_ACCESS_KEY`    | API     | Unsplash API key for in-app image search.                | String       | —       | No       |
| `GITHUB_ACCESS_TOKEN`    | API     | GitHub OAuth token for GitHub integration.               | String       | —       | No       |
| `POSTHOG_API_KEY`        | API     | PostHog project API key for product analytics.           | String       | —       | No       |
| `POSTHOG_HOST`           | API     | PostHog instance URL.                                    | URL          | —       | No       |
| `SCOUT_MONITOR`          | API     | Enable Scout APM monitoring (production only).           | Boolean      | `False` | No       |
| `SCOUT_KEY`              | API     | Scout APM license key.                                   | String       | `""`    | No       |
| `INSTANCE_CHANGELOG_URL` | API     | URL for the instance changelog shown in the admin panel. | URL          | `""`    | No       |
| `ENABLE_DRF_SPECTACULAR` | API     | Enable OpenAPI schema generation via drf-spectacular.    | String (0/1) | `"0"`   | No       |

---

## Deprecated variables

These variables are still read in some code paths but are superseded and should not be relied upon in new deployments.

| Variable          | Replacement          | Notes                                                                             |
| ----------------- | -------------------- | --------------------------------------------------------------------------------- |
| `DOCKERIZED`      | —                    | Legacy flag. Set to `1` for backwards compatibility but has no functional effect. |
| `OPENAI_API_BASE` | God Mode admin panel | GPT integration moved to admin UI.                                                |
| `OPENAI_API_KEY`  | God Mode admin panel | GPT integration moved to admin UI.                                                |
| `GPT_ENGINE`      | God Mode admin panel | GPT integration moved to admin UI.                                                |
