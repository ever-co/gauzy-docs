---
sidebar_position: 3
---

# Sentry Error Tracking

Configure Sentry for error monitoring and performance tracking.

## Setup

### 1. Create Sentry Project

1. Go to [sentry.io](https://sentry.io)
2. Create a new project for Node.js
3. Copy the DSN

### 2. Configure

```env
SENTRY_DSN=https://xxx@sentry.io/12345
SENTRY_TRACES_SAMPLE_RATE=0.1
SENTRY_ENVIRONMENT=production
```

### 3. Integration

Sentry is automatically configured in the API when `SENTRY_DSN` is set. It
captures:

- Unhandled exceptions
- HTTP 5xx responses
- Slow database queries
- Performance traces

### API and web app in separate projects

The API and the web app each read `SENTRY_DSN` from their own environment, so
each can report to its own Sentry project: a Node.js project for the API and a
Browser JavaScript project for the web app.

- **API:** set `SENTRY_DSN` on the API container or process.
- **Web app, Docker image** (`gauzy-webapp`): set `SENTRY_DSN` on the web app
  container. The image writes it into the app when the container starts.
- **Web app, static build:** set `SENTRY_DSN` before `yarn build:gauzy:prod`,
  which writes it into the build.

Leave `SENTRY_DSN` empty to turn Sentry off for that part.

The web app reads `SENTRY_TRACES_SAMPLE_RATE` as a whole number, so a fraction
such as `0.1` becomes `0` there and turns its tracing and ordinary session
replays off, while the API uses `0.1`. Sessions with an error still record a
replay either way. For the web app, leave the variable unset (it then
samples 1%) or set `1` to sample everything. The repository's `.env.compose`
sets `0.1` when the variable is unset, so with the Docker Compose setup, set
`SENTRY_TRACES_SAMPLE_RATE=1` for the web app container, or edit that line.

## Features

| Feature          | Description                    |
| ---------------- | ------------------------------ |
| Error grouping   | Similar errors grouped         |
| Stack traces     | Full stack traces with context |
| Breadcrumbs      | Events leading to error        |
| Performance      | Transaction tracing            |
| Release tracking | Errors by release version      |
| Alerts           | Email/Slack notifications      |

## Custom Error Context

```typescript
import * as Sentry from "@sentry/node";

Sentry.setUser({ id: userId, email: userEmail });
Sentry.setTag("tenant", tenantId);
Sentry.captureMessage("Custom event");
```

## Source Maps

Upload source maps for readable stack traces:

```bash
sentry-cli releases files $VERSION upload-sourcemaps ./dist
```

## Related Pages

- [Error Handling Architecture](/architecture/error-handling-architecture) —
  error patterns
- [Prometheus Metrics](/observability/prometheus-metrics) — metrics monitoring
- [Grafana Dashboards](/observability/grafana-dashboards) — visualization
