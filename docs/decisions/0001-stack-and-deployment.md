# 0001 — Stack, data layer and $0 deployment topology

- **Status:** Accepted
- **Date:** 2026-12-15
- **Requirements:** FR-04, FR-08, FR-15, FR-18, NFR-01, NFR-03, NFR-05, NFR-08, NFR-11, NFR-12

## Context

pulseboard is a status page and incident tracker built as a full-stack TypeScript portfolio piece. It must
work for real on a **$0 budget with no credit card**, and it must pair with *hostpulse* (a Go host monitor that exports
Prometheus metrics) by ingesting Prometheus Alertmanager webhooks.

The hard constraint is the **uptime worker**: checks need to run every few minutes, but free serverless hosts do not
run long-lived processes, and free cron offerings are limited.

### Prior art

| Tool | What it is | How pulseboard differs |
|---|---|---|
| **Upptime** | Status page built entirely on GitHub: Actions for checks, Issues for incidents, Pages for a static site. | No database or app server, so no authenticated admin UI, no typed API beyond generated files, no inbound alert ingest. pulseboard borrows its best idea (GitHub Actions as a free scheduler) but keeps state in Postgres and has a real admin and API. |
| **Cachet** | PHP/Laravel status page with components, incidents and subscribers. | Cachet has no built-in monitoring (it expects you to push status in) and needs a PHP host + DB. pulseboard runs its own checks, ingests Alertmanager natively and deploys to free serverless. |
| **Uptime Kuma** | Self-hosted Node monitor with many check types, notifications and simple status pages. | Needs an always-on server with a persistent disk (SQLite/MariaDB), so it doesn't fit free serverless. Its incident model is a single pinned message rather than a timeline. pulseboard focuses on the *status page + incident communication* side (timelines, feeds, signed webhooks, alert-driven incidents) with fewer check types. |

## Options considered

### Application framework
| Option | Notes |
|---|---|
| **Next.js (App Router) + TS + Tailwind** ✅ | One codebase for the public page (ISR/caching), admin UI (Server Components + Server Actions) and route handlers (API, feeds, ingest). First-class on Vercel's free Hobby plan. Matches the requested showcase stack. |
| Separate React SPA + Express/Fastify API | More moving parts and two deploy targets; no benefit at this size. |

### Database access
| Option | Security | Cost | Complexity | Scalability | Maintainability |
|---|---|---|---|---|---|
| **Drizzle ORM + postgres.js** ✅ | Parameterized queries; SQL stays visible. | Free. | Low: no generated client or engine binary; schema is TS. | Fine on serverless (small bundle, fast cold start). | Migrations are plain SQL files via drizzle-kit. |
| Prisma | Same safety. | Free. | Generated client + build step; heavier serverless bundle. | Fine. | Good DX, but more magic between code and SQL. |

Drizzle also runs against **PGlite** (Postgres compiled to WASM), so repository-level tests run real Postgres SQL
in-process with no Docker, keeping `npm test` fast and hermetic.

### Hosting and database ($0, no card) — verified December 2026
| Option | Status |
|---|---|
| **Vercel Hobby** (app) ✅ | Free, no card. Cron on Hobby is limited (documented as once per day), so it is **not** used for checks. |
| **Neon Free** (Postgres) ✅ | Free, no card; scales to zero; ≥ 0.5 GB storage per project (current docs list more; we budget for 0.5 GB, NFR-08). |
| Render Free | Web services sleep after 15 min idle; free Postgres **expires after 30 days**. Rejected as primary; documented as an alternative app host. |
| Fly.io | **No free tier for new users** (short trial, then card required). Rejected. |
| Supabase Free | Viable alternative Postgres; projects pause after a week of inactivity. Documented as alternative. |

### Worker scheduler
| Option | Notes |
|---|---|
| **GitHub Actions `schedule` (every 5 min) running `npm run worker`** ✅ | Free for public repositories, no card. Runs the same Node worker code connecting directly to Neon. Caveats: minimum 5-min interval, runs can be delayed under load, and schedules are auto-disabled after 60 days without repo activity (mitigated by a keepalive step and documented). |
| Vercel Cron → `/api/cron/run` | Hobby allows only daily runs. Kept as an optional trigger for the daily **rollup/retention** job. |
| Long-running loop (`npm run worker -- --loop`) | Used for **docker compose / self-hosting**, where an always-on process is available. |

### Authentication
| Option | Notes |
|---|---|
| **Own session auth: Argon2id (`@node-rs/argon2`) + DB sessions with SHA-256-hashed random tokens, HttpOnly/Secure/SameSite=Lax cookie** ✅ | Small, auditable, fully testable in e2e without an external IdP; a good security showcase. Follows the Lucia-style session guide (the Lucia library itself is deprecated). |
| Auth.js with GitHub OAuth | Less code, but e2e needs a mocked IdP, and an allowlist is still needed. Possible stretch. |

### Other dependencies
- **Zod** for every input boundary (forms, API, ingest payloads, env).
- **unified / remark-gfm / rehype-sanitize** for Markdown → sanitized HTML (one pipeline for the page and the feeds).
- **feed** for RSS 2.0 / Atom 1.0.
- **Vitest** (units + PGlite repository tests), **Playwright** (e2e against `next build && next start` + Postgres service).
- Node.js 24 LTS; npm; exact versions pinned in the lockfile at M0.

## Decision

Build a **single Next.js App Router application** in TypeScript with Tailwind, using **Drizzle ORM over Postgres**
(Neon Free in production, Postgres in Docker locally/CI, PGlite in unit tests). Uptime checks, webhook delivery and
rollups live in a **host-agnostic worker module** invoked by **GitHub Actions cron every 5 minutes** in the free
deployment and by a looping process under docker compose. Admin authentication is **in-house session auth with
Argon2id**. The app deploys to **Vercel Hobby**.

## Consequences

- **Positive:** $0 with no card; one language and one repo; real Postgres semantics everywhere; the worker can move
  to any always-on host later without code changes.
- **Negative / accepted risks:**
  - Check interval is ≥ 5 min and best-effort (GitHub may delay runs). The UI shows "last checked" times so this is
    honest. Self-hosting gives 60-second checks.
  - Checks originate from GitHub-hosted runners (US/EU Azure IPs), not from a chosen region.
  - Neon cold starts add ~0.5–1 s to the first uncached request; public pages are cached (ISR) to hide this.
  - Free-tier terms change; the README links each provider's pricing page and the plan records the check date.
- **Follow-ups:** M8 in `docs/plans/IMPLEMENTATION_PLAN.md` sets up CI, the cron workflow and deployment.

## Sources (checked 2026-12-15)
- Vercel cron limits: https://vercel.com/docs/cron-jobs/usage-and-pricing
- Neon free plan: https://neon.com/docs/introduction/free-plan
- Render free tier: https://render.com/docs/free
- Fly.io pricing / trial: https://fly.io/docs/about/pricing/
- GitHub Actions schedule event: https://docs.github.com/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#schedule
- Alertmanager webhook payload: https://prometheus.io/docs/alerting/latest/configuration/#webhook_config
