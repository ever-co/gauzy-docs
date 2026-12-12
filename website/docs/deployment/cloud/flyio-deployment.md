---
sidebar_position: 14
---

# Fly.io Deployment Guide

Deploy Ever Gauzy to Fly.io for global edge deployment.

## Prerequisites

- `flyctl` CLI installed
- Fly.io account

## Quick Start

### 1. Launch App

```bash
fly launch --name gauzy-api --image ghcr.io/ever-co/gauzy-api:latest
```

### 2. Create PostgreSQL

```bash
fly postgres create --name gauzy-db
fly postgres attach gauzy-db --app gauzy-api
```

### 3. Create Redis

```bash
fly redis create --name gauzy-redis
```

Then set `REDIS_ENABLED=true` and `REDIS_URL` to the URL it prints (as a secret:
it holds the password).

### 4. Set Secrets

First generate the passwords of the first accounts and save them in your
password manager: Fly does not show a secret's value again once it is set.

```bash
SUPER_ADMIN_PASSWORD=$(openssl rand -hex 24)
ADMIN_PASSWORD=$(openssl rand -hex 24)
EMPLOYEE_PASSWORD=$(openssl rand -hex 24)
# Save these three now
echo "$SUPER_ADMIN_PASSWORD $ADMIN_PASSWORD $EMPLOYEE_PASSWORD"
```

Then set the secrets:

```bash
fly secrets set \
  JWT_SECRET=$(openssl rand -hex 64) \
  JWT_REFRESH_TOKEN_SECRET=$(openssl rand -hex 64) \
  JWT_VERIFICATION_TOKEN_SECRET=$(openssl rand -hex 64) \
  EXPRESS_SESSION_SECRET=$(openssl rand -hex 64) \
  DEMO_SUPER_ADMIN_PASSWORD="$SUPER_ADMIN_PASSWORD" \
  DEMO_ADMIN_PASSWORD="$ADMIN_PASSWORD" \
  DEMO_EMPLOYEE_PASSWORD="$EMPLOYEE_PASSWORD" \
  API_BASE_URL=https://gauzy-api.fly.dev \
  CLIENT_BASE_URL=https://gauzy-webapp.fly.dev
```

The API refuses to start on the default signing secrets, and refuses to seed its
first accounts while the three `DEMO_*_PASSWORD` values are unset or left at
their defaults. The first start against an empty database creates a Super Admin,
an Admin and an Employee with those passwords.

### 5. Deploy

```bash
fly deploy
```

## fly.toml

```toml
[build]
  image = "ghcr.io/ever-co/gauzy-api:latest"

[env]
  NODE_ENV = "production"
  DB_TYPE = "postgres"
  PORT = "3000"

[[services]]
  internal_port = 3000
  protocol = "tcp"

  [[services.ports]]
    handlers = ["http"]
    port = 80

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443

  [[services.http_checks]]
    interval = 10000
    grace_period = "5s"
    method = "get"
    path = "/api/health"
```

## Using the repository's Fly.io configs

The repository has ready-made configs for the API and the web app in
[`.fly/applications`](https://github.com/ever-co/gauzy/tree/develop/.fly/applications)
(`api/fly.toml` and `webapp/fly.toml`). They run the demo images
(`gauzy-api-demo`, `gauzy-webapp-demo`) with `DEMO=true`, `NODE_ENV=development`
and SQLite on a volume, which suits a short private trial.

:::warning Demo settings are not safe on a public address
While `DEMO=true`, an API without its own signing secrets falls back to default
values that are published in the repository, and anyone who knows them can forge
sign-in tokens for any user. Even for a trial, set `JWT_SECRET`,
`JWT_REFRESH_TOKEN_SECRET`, `JWT_VERIFICATION_TOKEN_SECRET` and
`EXPRESS_SESSION_SECRET` as Fly secrets (as in step 4) before the first deploy.
:::

For real use, before the first deploy:

- In `api/fly.toml`, set `DEMO="false"` and `NODE_ENV="production"` in the
  `[env]` block, and in `webapp/fly.toml` set `DEMO="false"`.
- Switch the images to `ghcr.io/ever-co/gauzy-api` and
  `ghcr.io/ever-co/gauzy-webapp`, and use PostgreSQL (above).
- Set the secrets of step 4 on the API app.
- Change the app names and URLs in both files.

Fly app names are global, so the `app` names in the files (`ever-gauzy-api`,
`ever-gauzy-webapp`) are most likely taken: put your own names in `app`, then
create each app before anything else, from its folder:

```bash
fly apps create <the app name in this fly.toml>
```

Then run each command from the app's folder (`.fly/applications/api` or
`.fly/applications/webapp`):

```bash
# API only: a volume for its data folder (the SQLite database),
# mounted as api_data in api/fly.toml
fly volumes create api_data --region lax --size 1

# API only: a larger machine, and one machine while the database
# is SQLite on a volume
fly scale vm shared-cpu-2x
fly scale count 1

# Deploy (or redeploy) the app
fly deploy
```

- Use the same region for the volume as `primary_region` in `fly.toml`.
- Uploaded files (screenshots, avatars, attachments) are stored in the API
  container and are lost on every redeploy, until you set `FILE_PROVIDER` to an
  object storage provider (for example S3).
- With `auto_stop_machines`, an idle app stops; the first request after a pause
  waits about a minute while the machine starts.

## Related Pages

- [Production Deployment](/devops/production-deployment) — general guide
- [Railway Deployment](/deployment/cloud/railway-deployment) — Railway
  alternative
