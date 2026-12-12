---
sidebar_position: 14
---

# Fly.io Deployment Guide

Deploy Ever Gauzy to Fly.io for global edge deployment.

## Prerequisites

- `flyctl` CLI installed
- Fly.io account

## Quick Start

Fly app names are global, so `gauzy-api` and `gauzy-db` below are examples
that are most likely taken. Pick your own names and use them everywhere these
appear: in `--name` and `--app`, in `DB_HOST` (`<your database app>.flycast`)
and in `API_BASE_URL` (`https://<your API app>.fly.dev`). `CLIENT_BASE_URL` is
the address of your web app (see the repository's configs below).

### 1. Launch App

```bash
fly launch --name gauzy-api --image ghcr.io/ever-co/gauzy-api:latest
```

### 2. Create PostgreSQL

```bash
fly postgres create --name gauzy-db
```

It prints the connection details: user `postgres`, its password, and the host
`gauzy-db.flycast` on port 5432. Save the password. Create Gauzy's database:

```bash
fly postgres connect --app gauzy-db
# then, at the postgres=# prompt:
CREATE DATABASE gauzy;
```

Gauzy does not read the `DATABASE_URL` that `fly postgres attach` sets, so give
the API app the separate settings as secrets:

```bash
fly secrets set --app gauzy-api \
  DB_TYPE=postgres DB_HOST=gauzy-db.flycast DB_PORT=5432 \
  DB_NAME=gauzy DB_USER=postgres DB_PASS='replace-with-the-printed-password'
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
fly secrets set --app gauzy-api \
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

You never need the four signing secrets again: the API reads them from Fly.
Setting new ones later signs everyone out.

With `NODE_ENV=production` and `DEMO` not `true` (as in the `fly.toml` below),
the API refuses to start on the default signing secrets, and refuses to seed its
first accounts while the three `DEMO_*_PASSWORD` values are unset or left at
their defaults. With `DEMO=true` it does neither. The first start against an
empty database creates a Super Admin, an Admin and an Employee with those
passwords.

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
and SQLite on a volume.

:::warning As shipped, these are demo configs
With `DEMO=true` and `NODE_ENV=development`, the seeded demo admin and employee
accounts accept a published sign-in code whatever their passwords, an API
without its own signing secrets falls back to defaults published in the
repository, and the first accounts get the published default passwords. Anyone
who finds the address can sign in. Use them as shipped only for a short trial
with no real data, and take the apps down afterward. For anything else, make
the changes for real use below first.

Accounts keep the password they were created with: setting the
`DEMO_*_PASSWORD` secrets later does not change it, and a demo database also
holds extra demo accounts with published passwords. So never carry a trial's
database over to real use: start real use from an empty database (step 2),
where the first start creates only the three accounts, with your passwords.
:::

For both a trial and real use, Fly app names are global, so the `app` names in
the files (`ever-gauzy-api`, `ever-gauzy-webapp`) are most likely taken. Put
your own names in `app` in both files, and set `API_BASE_URL` and
`CLIENT_BASE_URL` in the `[env]` block of both files to
`https://<your API app>.fly.dev` and `https://<your web app>.fly.dev`. Then
create each app, from its folder:

```bash
fly apps create <the app name in this fly.toml>
```

Then set the secrets of step 4 on the API app: `--app <your API app>` in place
of `--app gauzy-api`, and `API_BASE_URL` and `CLIENT_BASE_URL` set to the
addresses above (a Fly secret wins over the same name in `fly.toml`).

For real use, also, before the first deploy:

- In `api/fly.toml`, set `DEMO="false"` and `NODE_ENV="production"` in the
  `[env]` block, and in `webapp/fly.toml` set `DEMO="false"`.
- Switch the images to `ghcr.io/ever-co/gauzy-api` and
  `ghcr.io/ever-co/gauzy-webapp`.
- Use PostgreSQL: step 2, with your API app's name in `--app`.

Then run each command from the app's folder (`.fly/applications/api` or
`.fly/applications/webapp`):

```bash
# API only: a volume for its data folder (the SQLite database),
# mounted as api_data in api/fly.toml. Use the region of primary_region in
# fly.toml (lax as shipped)
fly volumes create api_data --region lax --size 1

# Deploy (or redeploy) the app
fly deploy

# API only, after its first deploy (these change existing machines): a
# larger machine, and one machine while the database is SQLite on a volume
fly scale vm shared-cpu-2x
fly scale count 1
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
