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

Then set `REDIS_ENABLED=true` and `REDIS_URL` to the URL it prints (as a secret: it holds the password).

### 4. Set Secrets

```bash
fly secrets set \
  JWT_SECRET=$(openssl rand -hex 64) \
  JWT_REFRESH_TOKEN_SECRET=$(openssl rand -hex 64) \
  JWT_VERIFICATION_TOKEN_SECRET=$(openssl rand -hex 64) \
  EXPRESS_SESSION_SECRET=$(openssl rand -hex 64) \
  DEMO_SUPER_ADMIN_PASSWORD=$(openssl rand -hex 24) \
  DEMO_ADMIN_PASSWORD=$(openssl rand -hex 24) \
  DEMO_EMPLOYEE_PASSWORD=$(openssl rand -hex 24) \
  API_BASE_URL=https://gauzy-api.fly.dev \
  CLIENT_BASE_URL=https://gauzy-webapp.fly.dev
```

The API refuses to start on the default signing secrets, and refuses to seed its first accounts while the three `DEMO_*_PASSWORD` values are unset or left at their defaults. The first start against an empty database creates a Super Admin, an Admin and an Employee with those passwords.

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

The repository has ready-made configs for the API and the web app in [`.fly/applications`](https://github.com/ever-co/gauzy/tree/develop/.fly/applications) (`api/fly.toml` and `webapp/fly.toml`). They run the demo images (`gauzy-api-demo`, `gauzy-webapp-demo`) with `DEMO=true` and SQLite on a volume, which suits a trial. For real use, switch the images to `ghcr.io/ever-co/gauzy-api` and `ghcr.io/ever-co/gauzy-webapp`, use PostgreSQL (above) and change the app names and URLs in both files.

Run each command from the app's folder (`.fly/applications/api` or `.fly/applications/webapp`):

```bash
# API only: a volume for its data folder (the SQLite database), mounted as api_data in api/fly.toml
fly volumes create api_data --region lax --size 1

# API only: a larger machine, and one machine while the database is SQLite on a volume
fly scale vm shared-cpu-2x
fly scale count 1

# Deploy (or redeploy) the app
fly deploy
```

- Use the same region for the volume as `primary_region` in `fly.toml`.
- Uploaded files (screenshots, avatars, attachments) are stored in the API container and are lost on every redeploy, until you set `FILE_PROVIDER` to an object storage provider (for example S3).
- With `auto_stop_machines`, an idle app stops; the first request after a pause waits about a minute while the machine starts.

## Related Pages

- [Production Deployment](/devops/production-deployment) — general guide
- [Railway Deployment](/deployment/cloud/railway-deployment) — Railway alternative
