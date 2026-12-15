# pulseboard

An open-source **status page and incident tracker** you can run for $0. It runs its own uptime checks, publishes
incident timelines, and turns Prometheus Alertmanager alerts into incidents automatically.

**Status: architecture/planning — implementation in progress**

## The problem

When a service goes down, users want one place to check what is broken and when it will be fixed. Hosted status
pages cost money. Self-hosted monitors usually need an always-on server, and most status pages don't connect to
the alerting you already have, so someone has to copy alerts into incidents by hand during an outage.

## Who it's for

- Small teams, side projects and homelabs that want a public status page without paying for one.
- Anyone already running Prometheus + Alertmanager (for example with
  [hostpulse](https://github.com/nadarallen/hostpulse), a Go host monitor that exports Prometheus metrics) who wants
  alerts to open and resolve public incidents automatically.

## Planned features

- **Services and components** with five statuses (operational, degraded, partial outage, major outage, maintenance).
- **HTTP uptime checks** run by a scheduled worker, with failure thresholds to avoid flapping.
- **Incidents with timelines**: Markdown updates (sanitized), affected components and impact levels.
- **90-day uptime bar** per component, with per-day uptime and incident tooltips.
- **Subscriptions**: RSS 2.0 and Atom feeds, plus signed (HMAC-SHA256) outbound webhooks with retries.
- **Alertmanager ingest**: a webhook endpoint that opens, updates and resolves incidents from firing and resolved
  alerts, idempotently.
- **Public read-only JSON API** (summary, components, incidents).
- **Admin dashboard** behind password login (Argon2id, server-side sessions, rate limiting).
- **$0 deployment**: Vercel Hobby (app), Neon Free (Postgres), GitHub Actions (CI and the 5-minute worker), or
  self-host everything with Docker Compose.

## How it compares

| | pulseboard | Upptime | Cachet | Uptime Kuma |
|---|---|---|---|---|
| Built-in checks | HTTP (TCP planned) | HTTP/TCP via GitHub Actions | No | Many types |
| Incident timelines | Yes | Via GitHub Issues | Yes | Single pinned message |
| Alertmanager ingest | Yes | No | No | No |
| Runs on free serverless | Yes | Yes (static) | No | No (always-on server) |
| Database / admin UI | Postgres / yes | None / GitHub | MySQL·Postgres / yes | SQLite·MariaDB / yes |

## Planned usage

> **Planned.** None of the commands below work yet; they describe the intended interface.

```bash
# planned: local development
npm ci
docker compose up -d db
npm run db:migrate
npm run create-admin -- --email you@example.com
npm run seed:demo       # optional demo data
npm run dev             # http://localhost:3000, admin at /admin

# planned: run the worker once, or continuously when self-hosting
npm run worker
npm run worker -- --loop
```

Planned Alertmanager receiver (full example in [`docs/examples/alertmanager.yml`](docs/examples/alertmanager.yml)):

```yaml
receivers:
  - name: pulseboard
    webhook_configs:
      - url: https://<your-app>/api/v1/ingest/alertmanager
        send_resolved: true
        http_config:
          authorization: { type: Bearer, credentials_file: /etc/alertmanager/pulseboard_token }
```

Add a `pulseboard_component: <component-slug>` label to an alert rule to attach its incidents to that component.

## Stack

Next.js (App Router) · TypeScript · Tailwind CSS · PostgreSQL · Drizzle ORM · Zod · Vitest · Playwright ·
GitHub Actions. Reasons are in [ADR 0001](docs/decisions/0001-stack-and-deployment.md).

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Architecture](docs/ARCHITECTURE.md): components, API contracts, data model, security model
- [Implementation plan](docs/plans/IMPLEMENTATION_PLAN.md): milestones and progress checklist
- [Decisions](docs/decisions/)

## License

[MIT](LICENSE) © 2026 Allen Nadar
