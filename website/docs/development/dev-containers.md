---
sidebar_position: 24
---

# Dev Container and GitHub Codespaces

Develop Ever Gauzy in a ready-made container, in VS Code or in GitHub Codespaces, without installing Node.js and the other tools on your machine.

The repository ships a [Dev Container](https://containers.dev) definition in [`.devcontainer/devcontainer.json`](https://github.com/ever-co/gauzy/blob/develop/.devcontainer/devcontainer.json):

- Node.js 26 (the version in `.nvmrc`) and Yarn 1.22, on Debian
- Docker inside the container, for `docker-compose.infra.yml`
- The GitHub CLI
- Ports 3000 (API) and 4200 (web app) forwarded
- The VS Code extensions the repository's formatting and linting rely on (ESLint, Prettier, EditorConfig, Angular, Nx Console, Jest Runner, Stylelint)

## Requirements

- **In VS Code on your machine:** Docker Desktop (Windows, macOS) or Docker Engine (Linux), running before you open the container.
- **In GitHub Codespaces:** nothing to install.

The monorepo build needs memory: give the container at least **4 CPU cores, 16 GB of memory and 64 GB of disk**. Smaller machines run out of memory during the build.

## Open it

- **GitHub Codespaces:** open https://codespaces.new/ever-co/gauzy and pick a machine with at least 4 cores and 16 GB of memory.
- **VS Code:** install the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension and run **Dev Containers: Clone Repository in Container Volume** with `https://github.com/ever-co/gauzy`. On Windows and macOS a container volume is much faster than a folder shared from your disk.

When the container is created, `yarn bootstrap` runs once to install the dependencies. It takes a while.

## Run Gauzy

```bash
yarn start
```

This starts the API on port 3000 and the web app on port 4200, with SQLite as the database (see `.env.local`). For PostgreSQL, Redis, MinIO and the other services, start them inside the container first:

```bash
docker compose -f docker-compose.infra.yml up -d
```

## Addresses in a codespace

In a codespace, the terminals set `API_BASE_URL` to the forwarded API address (`https://<codespace>-3000.app.github.dev`), and `CLIENT_BASE_URL` and `ALLOWED_ORIGINS` to the forwarded web app address (`https://<codespace>-4200.app.github.dev`). The script that does it is [`.devcontainer/codespaces-env.sh`](https://github.com/ever-co/gauzy/blob/develop/.devcontainer/codespaces-env.sh). Values you set yourself win: first in the shell, then in `.env.local`, then in `.env`.

The web app calls the API from your browser, and a browser cannot reach a private forwarded port. Set port 3000 to **Public** in the Ports view. Anyone with its address can then reach that development API and its default seeded accounts, so switch it back to private when you are done. If it stayed public for a while, change the seeded accounts' passwords or start again from an empty database.

In VS Code on your desktop you can keep the forwarded `localhost` ports instead:

```bash
export API_BASE_URL=http://localhost:3000 CLIENT_BASE_URL=http://localhost:4200 ALLOWED_ORIGINS=http://localhost:4200
yarn start
```

## Related Pages

- [Development Guide](/development/development-guide)
- [Environment Variables](/development/environment-variables)
- [Docker Compose](/deployment/docker/docker-compose)
