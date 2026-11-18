# 001: Deploy Umami as the application

Status: accepted, 2026-11-18

## Context

The project needs an existing open-source application to run on ECS Fargate, so the work goes into the platform rather than into writing an app. The application had to be one that ECS can run well. It should keep no state on local disk, so tasks can be replaced or scaled freely. It should use a managed database, have a health endpoint, and take its configuration from environment variables. It also had to be small enough to build at a steady pace, and to produce something that shows the system working.

I shortlisted candidates from awesome-selfhosted and others I already knew of, cloned each one, and read its Dockerfile, configuration, storage code and health endpoint.

## Options considered

- **Memos (notes, Go).** Supports Postgres and S3, and its `/healthz` checks the database. It defaults to SQLite and declares a `VOLUME`, so it would need reconfiguring before it could run as more than one task.
- **Gatus (status page, Go).** Very small image built from scratch, and it can store data in Postgres. Its configuration is a YAML file that has to be baked into the image or fetched at startup, and on its own it is too thin to carry the project.
- **Vikunja (tasks, Go and Vue).** Supports Postgres, Redis and S3, and has a `/health` route. It defaults to SQLite, and its build uses the xgo cross-compiler and mage, which adds work without adding much to explain.
- **Listmonk (newsletters, Go).** Postgres, S3 media, configuration from environment variables. It sends campaigns from inside the application process, and I found no documentation on running more than one instance. A working demo would also need Amazon SES approved for sending.
- **Outline (wiki, Node).** Needs Postgres, Redis, S3 and an external login provider or SMTP. It also uses websockets for live editing and has a heavy build. Too much scope for the first project.
- **Umami (web analytics, Next.js).** Chosen.

## Decision

Umami, for these reasons:

- All state is in Postgres through `DATABASE_URL`, and the image declares no volume. Tasks can be replaced or run in parallel without shared storage.
- Redis and ClickHouse are optional, each switched on by one environment variable (`REDIS_URL`, `CLICKHOUSE_URL`). The first version can run on ECS and RDS alone, and Redis can be added later as a separate step.
- The configuration is entirely environment variables, so one image can serve every environment.
- It is MIT-licensed and actively maintained.
- It produces real data: adding its tracking script to my own site gives a live dashboard, and the collection endpoint (`POST /api/send`) gives a realistic target for load tests and autoscaling.

## Consequences

- The Next.js build is slow and memory-heavy. The CI pipeline will need build caching.
- The build downloads a GeoIP database unless `SKIP_BUILD_GEO` is set.
- Migrations run on every container start (`scripts/check-db.js` runs `prisma migrate deploy`). With several tasks starting together, this needs checking, or moving to a one-off task using `SKIP_DB_MIGRATION`.
- `/api/heartbeat` returns 200 without checking the database. I confirmed this locally by stopping Postgres: the heartbeat stayed healthy while the dashboard failed. The load balancer health check has to account for this.
- Sessions are tokens signed and encrypted with `APP_SECRET`. Every task needs the same secret, so it will be stored in Secrets Manager.
