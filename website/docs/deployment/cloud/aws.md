---
sidebar_position: 1
---

# AWS

Deploy Ever Gauzy on Amazon Web Services using ECS, RDS, and S3.

## Recommended Architecture

| Component     | AWS Service            |
| ------------- | ---------------------- |
| API Server    | ECS Fargate or EC2     |
| Web App       | S3 + CloudFront or ECS |
| Database      | RDS PostgreSQL         |
| File Storage  | S3                     |
| Load Balancer | ALB                    |
| DNS           | Route 53               |
| Secrets       | Secrets Manager        |
| Cache         | ElastiCache Redis      |

## ECS Fargate Setup

### Task Definition

```json
{
  "family": "gauzy-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "1024",
  "memory": "2048",
  "containerDefinitions": [
    {
      "name": "gauzy-api",
      "image": "ghcr.io/ever-co/gauzy-api:latest",
      "portMappings": [{ "containerPort": 3000, "protocol": "tcp" }],
      "environment": [
        { "name": "DB_TYPE", "value": "postgres" },
        {
          "name": "DB_HOST",
          "value": "gauzy-db.cluster-xxx.region.rds.amazonaws.com"
        }
      ],
      "secrets": [
        {
          "name": "DB_PASS",
          "valueFrom": "arn:aws:secretsmanager:region:account:secret:gauzy/db-pass"
        },
        {
          "name": "JWT_SECRET",
          "valueFrom": "arn:aws:secretsmanager:region:account:secret:gauzy/jwt"
        }
      ],
      "healthCheck": {
        "command": [
          "CMD-SHELL",
          "curl -f http://localhost:3000/api/health || exit 1"
        ],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      }
    }
  ]
}
```

### RDS Configuration

```bash
# Create PostgreSQL instance
aws rds create-db-instance \
  --db-instance-identifier gauzy-db \
  --engine postgres \
  --engine-version 16 \
  --db-instance-class db.t3.medium \
  --master-username gauzy_admin \
  --master-user-password your-secure-password \
  --allocated-storage 50 \
  --storage-encrypted
```

### S3 File Storage

```bash
# .env
FILE_PROVIDER=S3
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=gauzy-uploads
AWS_REGION=us-east-1
```

## Static Hosting (Web App)

Host the Angular webapp on S3 + CloudFront, with the API running elsewhere (for
example on ECS):

```bash
# The web app takes its settings when it is built: set them first
export API_BASE_URL=https://api.example.com
export CLIENT_BASE_URL=https://app.example.com

# Build the web app (output in dist/apps/gauzy)
yarn build:gauzy:prod

# Upload to S3
aws s3 sync dist/apps/gauzy/ s3://gauzy-webapp/ --delete

# Create CloudFront distribution
aws cloudfront create-distribution \
  --origin-domain-name gauzy-webapp.s3.amazonaws.com
```

- The web app uses hash URLs (`/#/pages/...`), so CloudFront needs only
  `index.html` as its default root object, no rewrite rules.
- On the API, add the web app's address to `ALLOWED_ORIGINS` (see
  [CORS Configuration](/security/cors-configuration)).
- To change a setting without rebuilding, run the `ghcr.io/ever-co/gauzy-webapp`
  image instead: it takes `API_BASE_URL`, `CLIENT_BASE_URL`, `SENTRY_DSN` and
  the other settings listed in
  [`.deploy/webapp/replacements.sed`](https://github.com/ever-co/gauzy/blob/develop/.deploy/webapp/replacements.sed)
  when the container starts. Most settings not in that list, such as the demo
  sign-in values (`DEMO_*_EMAIL`, `DEMO_*_PASSWORD`), are fixed when the image
  is built, so setting them on the container changes nothing. Known gaps:
  `DEFAULT_LATITUDE` and `DEFAULT_LONGITUDE` are in the list but fixed at build
  time all the same, and `COOKIE_DOMAIN` is taken neither at build time nor at
  start.

## Related Pages

- [Deployment Overview](/deployment/deployment-overview)
- [Terraform](/deployment/terraform) — IaC for AWS
- [SSL & Domains](/deployment/ssl-and-domains)
