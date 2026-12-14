---
sidebar_position: 24
---

# Dev Container and GitHub Codespaces

Develop Ever Gauzy in a ready-made container, in VS Code or in GitHub
Codespaces, without installing Node.js and the other tools on your machine.

The repository ships a [Dev Container](https://containers.dev) definition in
[`.devcontainer/devcontainer.json`](https://github.com/ever-co/gauzy/blob/develop/.devcontainer/devcontainer.json):

- Node.js 26 (the version in `.nvmrc`) and Yarn 1.22, on Debian
- Docker inside the container, for `docker-compose.infra.yml`
- The GitHub CLI
- Ports 3000 (API) and 4200 (web app) forwarded
- The VS Code extensions the repository's formatting and linting rely on
  (ESLint, Prettier, EditorConfig, Angular, Nx Console, Jest Runner, Stylelint)

## Requirements

- **In VS Code on your machine:** Docker Desktop (Windows, macOS) or Docker
  Engine (Linux), running before you open the container.
- **In GitHub Codespaces:** nothing to install.

The monorepo build needs memory: give the container at least **4 CPU cores, 16
GB of memory and 64 GB of disk**. Smaller machines run out of memory during the
build.

## Open it

- **GitHub Codespaces:** open
  [codespaces.new/ever-co/gauzy](https://codespaces.new/ever-co/gauzy) and pick a
  machine with at least 4 cores and 16 GB of memory.
- **VS Code:** install the
  [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
  extension and run **Dev Containers: Clone Repository in Container Volume**
  with `https://github.com/ever-co/gauzy`. On Windows and macOS a container
  volume is much faster than a folder shared from your disk.

When the container is created, `yarn bootstrap` runs once to install the
dependencies. It takes a while.

## Run Gauzy

```bash
yarn start
```

This starts the API on port 3000 and the web app on port 4200, with SQLite as
the database. The first start seeds a Super Admin, an Admin and an Employee with
the published default passwords. To give them your own passwords, export
`DEMO_SUPER_ADMIN_PASSWORD`, `DEMO_ADMIN_PASSWORD` and `DEMO_EMPLOYEE_PASSWORD`
before that first start.

### How settings reach the API

The API reads `.env`, then the tracked `.env.local`, which wins over both `.env`
and your shell. It runs the API in demo mode, with SQLite and without Redis. To
keep a value you export in the shell over `.env.local`, add its name to
`ENV_LOCAL_NO_OVERRIDE` (a comma-separated list), as the examples below do.
Variables that `.env.local` does not set, such as the three passwords above,
need no listing.

### With PostgreSQL and Redis

To use PostgreSQL and Redis instead, start them inside the container and point
the API at them in the same shell. `docker-compose.infra.yml` publishes
PostgreSQL on port 5432 and Redis on a port Docker picks, so read that port
back:

```bash
# Replace the password: the compose file and the API both read DB_PASS.
# Once the database volume exists, keep the password it was created with.
export DB_TYPE=postgres DB_HOST=localhost DB_PORT=5432
export DB_NAME=gauzy DB_USER=postgres DB_PASS='replace-with-a-password'

docker compose -f docker-compose.infra.yml up -d db redis

# The host port Docker gave Redis, for example 0.0.0.0:32768
REDIS_ADDR=$(docker compose -f docker-compose.infra.yml port redis 6379)
export REDIS_ENABLED=true REDIS_URL=redis://localhost:${REDIS_ADDR##*:}

# Keep these over the SQLite and no-Redis values of .env.local
KEEP=DB_TYPE,DB_HOST,DB_PORT,DB_NAME,DB_USER,DB_PASS,REDIS_ENABLED,REDIS_URL
SEP=${ENV_LOCAL_NO_OVERRIDE:+$ENV_LOCAL_NO_OVERRIDE,}
export ENV_LOCAL_NO_OVERRIDE="$SEP$KEEP"

yarn start
```

PostgreSQL sets its password only when it creates its data volume, so a new
`DB_PASS` on a later run does not change it, and the API then fails to sign in.
Reuse the first password, or change it in PostgreSQL (`ALTER USER postgres
PASSWORD '...'`) before you start the API.

Run `docker compose -f docker-compose.infra.yml up -d` without service names to
start MinIO, OpenSearch and the other services too.

## Addresses in a codespace

In a codespace, the terminals set `API_BASE_URL` to the forwarded API address
(`https://<codespace>-3000.app.github.dev`), and `CLIENT_BASE_URL` and
`ALLOWED_ORIGINS` to the forwarded web app address
(`https://<codespace>-4200.app.github.dev`), and add the three names to
`ENV_LOCAL_NO_OVERRIDE`. The script that does it is
[`.devcontainer/codespaces-env.sh`](https://github.com/ever-co/gauzy/blob/develop/.devcontainer/codespaces-env.sh).
For these three, values you set yourself win: first in the shell, then in
`.env.local`, then in `.env`. In those two files the script ignores the
`localhost` defaults of `API_BASE_URL` and `CLIENT_BASE_URL`
(`http://localhost:3000` and `http://localhost:4200`), so to use those, export
them in the shell (as shown at the end of this page). An `ALLOWED_ORIGINS` in
those files is used as written, even a `localhost` one, which leaves the
forwarded web app out of the API's allowed origins: in a codespace, leave it
unset there.

Forwarded ports are private by default: only you can open them, after GitHub
signs you in. The web app, though, calls the API from another address (port 4200
calls port 3000), and the browser's cross-origin preflight requests to a private
port carry no GitHub sign-in, so they fail. The web app therefore needs port
3000 set to **Public** in the Ports view, and anyone with its address can then
reach that development API. Keep port 4200 private.

As `.env.local` sets it up, a public API is open to anyone: demo mode lets the
demo accounts sign in with a published code, the signing secrets are published
too, so anyone can forge a sign-in token, and the demo seed creates extra
accounts with published passwords. Before you make port 3000 public, start again
from an empty database, outside demo mode, with your own secrets and passwords,
and with rate limits on (the tracked `.env.local` sets `THROTTLE_ENABLED=false`,
which also turns off the limit of five sign-in tries a minute):

1. Stop the API and delete its database. For SQLite, delete the file that
   `DB_PATH` names, or `apps/api/data/gauzy.sqlite3` when `DB_PATH` is unset.
   For PostgreSQL, drop and create the `gauzy` database again.
2. In the same shell, run:

```bash
export DEMO_SUPER_ADMIN_PASSWORD='replace-with-a-password'
export DEMO_ADMIN_PASSWORD='replace-with-another-password'
export DEMO_EMPLOYEE_PASSWORD='replace-with-a-third-password'
export DEMO=false
export THROTTLE_ENABLED=true
export JWT_SECRET=$(openssl rand -hex 64)
export JWT_REFRESH_TOKEN_SECRET=$(openssl rand -hex 64)
export JWT_VERIFICATION_TOKEN_SECRET=$(openssl rand -hex 64)
export EXPRESS_SESSION_SECRET=$(openssl rand -hex 64)
KEEP=DEMO,JWT_SECRET,JWT_REFRESH_TOKEN_SECRET,JWT_VERIFICATION_TOKEN_SECRET
SEP=${ENV_LOCAL_NO_OVERRIDE:+$ENV_LOCAL_NO_OVERRIDE,}
export ENV_LOCAL_NO_OVERRIDE="$SEP$KEEP,EXPRESS_SESSION_SECRET,THROTTLE_ENABLED"
yarn start
```

The first start seeds only the Super Admin, the Admin and the Employee, with
your passwords. Then set port 3000 to **Public**, and set it back to **Private**
when you are done.

If you only open the API yourself in the browser (for example its Swagger page),
keep it private.

In VS Code on your desktop you can keep the forwarded `localhost` ports instead:

```bash
export API_BASE_URL=http://localhost:3000
export CLIENT_BASE_URL=http://localhost:4200
export ALLOWED_ORIGINS=http://localhost:4200
yarn start
```

## Related Pages

- [Development Guide](/development/development-guide)
- [Environment Variables](/development/environment-variables)
- [Docker Compose](/deployment/docker/docker-compose)
