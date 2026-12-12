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

- **GitHub Codespaces:** open <https://codespaces.new/ever-co/gauzy> and pick a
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
the database (see `.env.local`).

### With PostgreSQL and Redis

To use PostgreSQL and Redis instead, start them inside the container and point
the API at them in the same shell. `docker-compose.infra.yml` publishes
PostgreSQL on port 5432 and Redis on a port Docker picks, so read that port
back:

```bash
# Pick a database password: the compose file and the API both read DB_PASS
export DB_TYPE=postgres DB_HOST=localhost DB_PORT=5432
export DB_NAME=gauzy DB_USER=postgres DB_PASS=<a password>

docker compose -f docker-compose.infra.yml up -d db redis

# The host port Docker gave Redis, for example 0.0.0.0:32768
REDIS_ADDR=$(docker compose -f docker-compose.infra.yml port redis 6379)
export REDIS_ENABLED=true REDIS_URL=redis://localhost:${REDIS_ADDR##*:}

yarn start
```

Values set in the shell win over `.env.local` (see below). Run
`docker compose -f docker-compose.infra.yml up -d` without service names to
start MinIO, OpenSearch and the other services too.

## Addresses in a codespace

In a codespace, the terminals set `API_BASE_URL` to the forwarded API address
(`https://<codespace>-3000.app.github.dev`), and `CLIENT_BASE_URL` and
`ALLOWED_ORIGINS` to the forwarded web app address
(`https://<codespace>-4200.app.github.dev`). The script that does it is
[`.devcontainer/codespaces-env.sh`](https://github.com/ever-co/gauzy/blob/develop/.devcontainer/codespaces-env.sh).
Values you set yourself win: first in the shell, then in `.env.local`, then in
`.env`.

Forwarded ports are private by default: only you can open them, after GitHub
signs you in. The web app, though, calls the API from another address (port 4200
calls port 3000), and the browser's cross-origin preflight requests to a private
port carry no GitHub sign-in, so they fail. The web app therefore needs port
3000 set to **Public** in the Ports view, and anyone with its address can then
reach that development API.

Before you make port 3000 public:

1. Give the seeded accounts your own passwords: set `DEMO_SUPER_ADMIN_PASSWORD`,
   `DEMO_ADMIN_PASSWORD` and `DEMO_EMPLOYEE_PASSWORD` in the shell before the
   first `yarn start` (the first start seeds them), or sign in and change the
   passwords of a database that is already seeded.
2. Then set port 3000 to **Public**, and set it back to **Private** when you are
   done.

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
