# Requirements — pulseboard

IDs are stable. A requirement is never renumbered or silently dropped; changes go in the change log at the bottom.
Priority: **MVP** must ship in the first release; **Stretch** comes after the MVP.

## Functional — MVP

| ID | Requirement |
|---|---|
| FR-01 | An admin can create, edit, reorder and delete **services** (top-level groups) and **components** (things that have a status) belonging to a service. |
| FR-02 | Each component has a status from the fixed set `operational`, `degraded_performance`, `partial_outage`, `major_outage`, `under_maintenance`. An admin can set a manual override. |
| FR-03 | An admin can attach an **HTTP monitor** to a component: URL, method (GET/HEAD), expected status range, timeout, failure threshold (consecutive failures before the component is marked down). |
| FR-04 | A **scheduled worker** runs every due monitor, stores each result (ok, status code, latency, error) and updates the component's computed status. |
| FR-05 | The effective status of a component is the worst of: its manual override, the impact of any open incident affecting it, and its monitor state. |
| FR-06 | An admin can open an **incident** with a title, impact (`none`/`minor`/`major`/`critical`), affected components and a first update. |
| FR-07 | Incidents have a **timeline of updates**. Each update has a status (`investigating`, `identified`, `monitoring`, `resolved`), a Markdown body and a timestamp. Posting a `resolved` update closes the incident. |
| FR-08 | Markdown in updates is rendered to **sanitized** HTML (GFM tables/lists/links; no raw HTML, no scripts, no inline event handlers). |
| FR-09 | The **public status page** shows: overall banner, each service with its components and current status, open incidents with their timelines, and resolved incidents from the last 14 days. |
| FR-10 | Each component shows a **90-day uptime bar**: one cell per UTC day, coloured by that day's worst state, with a tooltip giving uptime % and incident titles; days with no data are grey. |
| FR-11 | An **incident history** page lists past incidents, paginated, and each incident has its own permalink page. |
| FR-12 | **RSS 2.0 and Atom 1.0 feeds** of incidents and their updates. |
| FR-13 | A **public read-only JSON API**: summary (overall + components), components, incidents (open and recent), one incident. |
| FR-14 | **Outbound webhooks**: an admin registers a URL with a generated secret; pulseboard sends signed JSON events (`incident.created`, `incident.updated`, `incident.resolved`, `component.status_changed`) with retries. |
| FR-15 | **Alertmanager ingest**: `POST /api/v1/ingest/alertmanager` accepts the Prometheus Alertmanager webhook payload (version 4), authenticated with a bearer token, and opens, updates or resolves incidents from firing/resolved alerts. |
| FR-16 | Alert-to-component mapping uses the alert label `pulseboard_component` (component slug). Alerts without a matching component are recorded and shown to the admin as "unmapped", not dropped. |
| FR-17 | Alert severity maps to incident impact (`critical`→`major`, `warning`→`minor`, others→`minor`); the mapping is a single typed table in code. |
| FR-18 | **Admin authentication**: email + password login, server-side sessions, logout; an admin user is created with a CLI command (no open sign-up). |
| FR-19 | The admin dashboard lists components with live status, open incidents, unmapped alerts, recent check failures and webhook delivery failures. |
| FR-20 | A `GET /api/health` endpoint reports app and database reachability for external uptime checks. |

## Functional — Stretch

| ID | Requirement |
|---|---|
| FR-S1 | TCP and keyword (response body contains text) monitors. |
| FR-S2 | Scheduled maintenance windows that set `under_maintenance` automatically and appear on the page in advance. |
| FR-S3 | Email subscriptions with double opt-in (via a free SMTP tier). |
| FR-S4 | SVG status badge per component (`/badge/<slug>.svg`). |
| FR-S5 | Response-time sparkline per component (last 24 h). |
| FR-S6 | Multiple admins with roles (`owner`, `editor`) and an audit log of admin actions. |
| FR-S7 | Per-component RSS/Atom feeds and webhook subscriptions filtered by component. |
| FR-S8 | Dark mode and a configurable brand (name, logo URL, accent colour) via settings. |

## Non-functional

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | **Cost** | $0 to run: free tiers only, no credit card required for any service. |
| NFR-02 | **Language** | TypeScript `strict` everywhere; no `any` in source without a comment justifying it. |
| NFR-03 | **Testing** | Every domain module has Vitest unit tests; core user flows have Playwright e2e tests; CI runs both on every push and PR. |
| NFR-04 | **Coverage** | ≥ 80 % line coverage on `src/lib/**` (domain and server logic). |
| NFR-05 | **Security** | Passwords hashed with Argon2id; session tokens stored only as SHA-256 hashes; all inputs validated with Zod; ingest and webhooks authenticated; outbound requests SSRF-guarded; security headers (CSP, HSTS, frame-ancestors none). |
| NFR-06 | **Secrets** | No secret in the repo; configuration from environment variables, documented in `.env.example`. |
| NFR-07 | **Performance** | Public status page served from cache/ISR, revalidated ≤ 60 s; p95 TTFB < 500 ms on the free host for a warm page. |
| NFR-08 | **Storage budget** | Fits in a 0.5 GB Postgres: raw check results kept 7 days, daily rollups kept 400 days. |
| NFR-09 | **Accessibility** | Status never conveyed by colour alone (icon + text label); uptime bar cells keyboard-focusable with accessible labels; Lighthouse a11y ≥ 95. |
| NFR-10 | **Idempotency** | Re-delivering the same Alertmanager payload or re-running the worker never duplicates incidents, updates or check results. |
| NFR-11 | **Self-hostable** | Runs locally and self-hosted with `docker compose up` (Postgres + app + looping worker), in addition to the free-tier deployment. |
| NFR-12 | **Portability** | Worker logic is plain Node (no host-specific API), callable as `npm run worker` (one pass) or `npm run worker -- --loop`. |

## Open questions
- None blocking. See "Decisions needed" in `docs/plans/IMPLEMENTATION_PLAN.md`.

## Change log
| Date | Change |
|---|---|
| 2026-12-15 | Initial requirements. |
