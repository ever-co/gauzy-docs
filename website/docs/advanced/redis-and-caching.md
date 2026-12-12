---
sidebar_position: 4
---

# Redis & Caching Patterns

Redis usage for caching, session storage, and job queues in Ever Gauzy.

## Overview

Redis is used for several purposes in Gauzy:

| Use Case        | Description                          |
| --------------- | ------------------------------------ |
| Caching         | API response and query caching       |
| Job Queues      | BullMQ background job processing     |
| Session Storage | Distributed session management       |
| Real-time       | Socket.IO adapter for multi-instance |

## Configuration

| Variable         | Description    | Default     |
| ---------------- | -------------- | ----------- |
| `REDIS_HOST`     | Redis host     | `localhost` |
| `REDIS_PORT`     | Redis port     | `6379`      |
| `REDIS_PASSWORD` | Redis password | —           |
| `REDIS_TLS`      | Enable TLS     | `false`     |

Set `REDIS_ENABLED=true` to use Redis. `REDIS_URL` (a full connection URL) takes
precedence over the separate variables above.

### Hosted Redis (TLS)

A hosted Redis such as [Upstash](https://upstash.com), Redis Cloud or a cloud
provider's managed Redis works through `REDIS_URL`. A `rediss://` URL turns TLS
on:

```env
REDIS_ENABLED=true
REDIS_URL=rediss://<user>:<password>@<host>:<port>
```

Use the user, host and port your provider gives you. Upstash, for example, gives
`rediss://default:<password>@<name>.upstash.io:6379`.

Use a Redis password made of letters and digits only (most providers let you
generate or reset one). Gauzy builds and reads the Redis URL in several places,
and a password with characters that have a meaning in a URL (`#`, `@`, `:`, `/`,
`?`, `%`) breaks some of them: unencoded, the URL is cut at that character;
percent-encoded (`#` as `%23`), the background job queues send the encoded text
as the password.

With the separate variables, `REDIS_TLS=true` turns TLS on the same way (the
password goes into the URL as it is, so the same advice applies). When
`NODE_ENV=production`, the API checks the server's TLS certificate.

## BullMQ Job Queues

Background jobs are processed using BullMQ with Redis:

```typescript
import { InjectQueue } from "@nestjs/bull";

@Injectable()
export class MyService {
  constructor(@InjectQueue("email") private emailQueue: Queue) {}

  async sendEmail(data: EmailData) {
    await this.emailQueue.add("send", data, {
      attempts: 3,
      backoff: { type: "exponential", delay: 1000 },
    });
  }
}
```

## Cache Patterns

### API Response Caching

```typescript
@Get('/expensive-query')
@UseInterceptors(CacheInterceptor)
@CacheTTL(300) // 5 minutes
async getExpensiveData() { ... }
```

### Manual Cache Management

```typescript
@Injectable()
export class MyService {
  constructor(@Inject(CACHE_MANAGER) private cache: Cache) {}

  async getData(key: string) {
    const cached = await this.cache.get(key);
    if (cached) return cached;

    const data = await this.fetchFromDB();
    await this.cache.set(key, data, { ttl: 300 });
    return data;
  }
}
```

## Related Pages

- [Scaling & High Availability](/devops/scaling) — multi-instance setup
- [Environment Variables](/devops/environment-variables) — Redis config
