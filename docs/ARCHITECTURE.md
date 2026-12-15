# Architecture — pulseboard

Decision record: [`decisions/0001-stack-and-deployment.md`](decisions/0001-stack-and-deployment.md).
Requirements: [`REQUIREMENTS.md`](REQUIREMENTS.md). Build order: [`plans/IMPLEMENTATION_PLAN.md`](plans/IMPLEMENTATION_PLAN.md).

## 1. Components

```
                       ┌──────────────────────── Next.js app (Vercel Hobby) ────────────────────────┐
 Visitors ───────────▶ │ Public pages (RSC, ISR 60s)   /  /incidents  /incidents/[id]               │
 Feed readers ───────▶ │ Feeds              /feed.rss  /feed.atom                                    │
 API clients ────────▶ │ Public JSON API    /api/v1/summary  /components  /incidents  /incidents/[id]│
 Alertmanager ───────▶ │ Ingest             POST /api/v1/ingest/alertmanager (Bearer token)          │
 (hostpulse alerts)    │ Admin UI (RSC + Server Actions, session cookie)   /admin/**                 │
                       │ Health             /api/health                                              │
                       └──────────────┬──────────────────────────────────────────────────────────────┘
                                      │ src/lib/** (domain + services + repositories)
                                      ▼
                              ┌───────────────┐
                              │  PostgreSQL   │  Neon Free (prod) · Docker (dev/CI) · PGlite (unit tests)
                              └───────▲───────┘
                                      │
              ┌───────────────────────┴─────────────────────────┐
              │ Worker (plain Node: `npm run worker`)            │
              │  1. run due monitors  → check_results            │
              │  2. recompute component status → status events   │
              │  3. deliver pending webhooks (outbox)            │
              │  4. upsert daily rollups, prune old rows         │
              └───────────────────────▲─────────────────────────┘
                                      │ triggered by
          GitHub Actions cron (*/5) in the free deploy · `--loop` (60 s) under docker compose
```

| Component | Responsibility | Lives in |
|---|---|---|
| Public UI | Status banner, services/components, 90-day bars, incidents, history | `src/app/(public)/` , `src/components/status/` |
| Admin UI | Login, CRUD for services/components/monitors/incidents/webhooks, dashboard | `src/app/admin/`, `src/components/admin/` |
| Route handlers | JSON API, feeds, ingest, health | `src/app/api/`, `src/app/feed.*/` |
| Domain (pure) | Status precedence, uptime math, alert mapping, Markdown, signing | `src/lib/domain/` |
| Services | Use-cases that combine domain + repositories in transactions | `src/lib/services/` |
| Repositories | Drizzle queries only; no business rules | `src/lib/db/` |
| Worker | Check runner, webhook dispatcher, rollups, retention | `src/worker/` |
| Auth | Password hashing, sessions, `requireAdmin()` | `src/lib/auth/` |

**Rule:** UI and route handlers call **services**; services call **domain** + **repositories**; domain never imports
DB, Next.js or `fetch`. This keeps business logic unit-testable without a server.

## 2. Data flow

1. **Monitor check** — worker selects monitors where `next_check_at <= now()` (`FOR UPDATE SKIP LOCKED` so two
   runners never double-check), performs the HTTP request through `safeFetch`, inserts a `check_results` row, updates
   `monitors.consecutive_failures` / `last_state` / `next_check_at`.
2. **Status recompute** — for each touched component, `computeEffectiveStatus()` (domain) combines override, open
   incident impact and monitor state. If it changed, write `components.status`, insert a `status_events` row and
   enqueue a `component.status_changed` webhook event.
3. **Incident lifecycle** — admin (Server Action) or Alertmanager ingest calls `incidentService`. Each create /
   update / resolve runs in one transaction that writes the incident, its update, affected-component links,
   recomputes component statuses, and enqueues webhook deliveries (outbox). It then calls `revalidatePath('/')`.
4. **Webhook delivery** — worker picks `webhook_deliveries` with `status='pending' AND next_attempt_at <= now()`,
   POSTs signed JSON, records the response, retries with exponential backoff (1 m, 5 m, 30 m, 2 h, 6 h → `failed`).
5. **Rollups** — worker upserts `daily_uptime` for today and yesterday from `check_results` + `status_events`;
   retention prunes `check_results` > 7 days and delivered webhook rows > 30 days.
6. **Public read** — status page Server Components read via `statusService.getSummary()`; pages use
   `export const revalidate = 60` plus on-demand `revalidatePath` after admin/ingest writes.

## 3. Data model (Drizzle, `src/lib/db/schema.ts`)

All ids are `uuid` (`gen_random_uuid()`), all timestamps `timestamptz` in UTC.

| Table | Columns (key ones) | Notes |
|---|---|---|
| `services` | id, name, slug (unique), description, sort_order | Groups components. |
| `components` | id, service_id → services (cascade), name, slug (unique), description, sort_order, status (enum), status_override (enum, nullable), updated_at | `status` is the cached effective status. |
| `monitors` | id, component_id → components (cascade, unique), kind (`http`), url, method, expected_status_min/max (200/399), timeout_ms (≤ 10000), interval_s (≥ 60), failure_threshold (default 2), enabled, last_state (`up`/`down`/`unknown`), consecutive_failures, last_checked_at, next_check_at | One monitor per component in MVP. |
| `check_results` | id, monitor_id → monitors (cascade), checked_at, ok, status_code (nullable), latency_ms (nullable), error (text, ≤ 500 chars) | Index `(monitor_id, checked_at desc)`. 7-day retention. |
| `status_events` | id, component_id, from_status, to_status, source (`monitor`/`incident`/`override`), at | Feeds the uptime bar and webhooks. |
| `daily_uptime` | component_id, day (date), checks_total, checks_ok, worst_status, incident_ids (uuid[]) | PK `(component_id, day)`. 400-day retention. |
| `incidents` | id, title, impact (`none`/`minor`/`major`/`critical`), status (latest update status), source (`manual`/`alertmanager`), started_at, resolved_at (nullable), created_at | Index on `resolved_at`. |
| `incident_updates` | id, incident_id → incidents (cascade), status, body_md, body_html, created_at, author (`admin:<email>` / `alertmanager`) | `body_html` stored sanitized at write time. |
| `incident_components` | incident_id, component_id, PK both | Affected components. |
| `alert_links` | fingerprint (PK), incident_id → incidents, component_id (nullable), status (`firing`/`resolved`), alertname, labels (jsonb), starts_at, ends_at, last_seen_at | Idempotency key for ingest. `component_id IS NULL` = unmapped. |
| `webhooks` | id, url, secret (random 32 bytes, base64url), events (text[]), enabled, created_at | The secret is shown once in the UI. It is stored in plaintext because it must be readable to sign; DB access is the trust boundary. |
| `webhook_deliveries` | id, webhook_id → webhooks (cascade), event_id, event_type, payload (jsonb), status (`pending`/`delivered`/`failed`), attempts, next_attempt_at, last_status_code, last_error, created_at | Unique `(webhook_id, event_id)`. |
| `admin_users` | id, email (unique, lowercased), password_hash, created_at | Created via CLI. |
| `sessions` | id (= SHA-256 hex of token), user_id → admin_users (cascade), expires_at, created_at | 7-day sliding sessions. |
| `login_attempts` | key (`ip:<ip>` / `email:<email>`), window_start, count | Simple fixed-window rate limit. |

Enum `component_status` order (worst last): `operational` < `under_maintenance` < `degraded_performance` <
`partial_outage` < `major_outage`. `under_maintenance` is shown distinctly but ranks below outages.

## 4. Interfaces and API contracts

### 4.1 Domain (pure functions, `src/lib/domain/`)
```ts
// status.ts
export const COMPONENT_STATUSES = ['operational','under_maintenance','degraded_performance','partial_outage','major_outage'] as const;
export type ComponentStatus = typeof COMPONENT_STATUSES[number];
export type Impact = 'none'|'minor'|'major'|'critical';
export function worstStatus(...s: ComponentStatus[]): ComponentStatus;           // 'operational' for empty
export function impactToStatus(i: Impact): ComponentStatus;                      // none→operational, minor→degraded_performance, major→partial_outage, critical→major_outage
export function monitorToStatus(state: 'up'|'down'|'unknown'): ComponentStatus;  // down→major_outage, else operational
export function computeEffectiveStatus(i: { override: ComponentStatus|null; openIncidentImpacts: Impact[]; monitorState: 'up'|'down'|'unknown' }): ComponentStatus;
export function overallStatus(components: ComponentStatus[]): { status: ComponentStatus; label: string };

// uptime.ts
export type DayCell = { day: string /* YYYY-MM-DD */; uptimePct: number|null; worst: ComponentStatus|null; incidentIds: string[] };
export function buildUptimeBar(rows: DailyUptimeRow[], today: Date, days = 90): DayCell[];   // oldest→newest, gaps filled with nulls
export function uptimePercent(ok: number, total: number): number|null;                       // null if total=0, else 2-dp
export function aggregateUptime(cells: DayCell[]): number|null;                               // check-weighted over the window

// monitor.ts
export function evaluateCheck(m: { expectedMin: number; expectedMax: number }, r: { statusCode: number|null; error: string|null }): boolean;
export function nextMonitorState(prev: { consecutiveFailures: number; lastState: 'up'|'down'|'unknown' }, ok: boolean, threshold: number): { consecutiveFailures: number; lastState: 'up'|'down'|'unknown' };

// alertmanager.ts
export const alertmanagerPayloadSchema: z.ZodType<AlertmanagerPayload>;
export function severityToImpact(sev: string|undefined): Impact;   // critical→major, warning→minor, else minor
export function planAlertActions(payload: AlertmanagerPayload, existing: Map<string /*fingerprint*/, AlertLinkRow>, componentsBySlug: Map<string, string>): AlertAction[];
// AlertAction = {type:'open', fingerprint, componentId|null, title, impact, body} | {type:'update', fingerprint, incidentId, body} | {type:'resolve', fingerprint, incidentId, body} | {type:'noop', fingerprint}

// markdown.ts
export function renderMarkdown(md: string): string;  // GFM → sanitized HTML; links get rel="nofollow noopener noreferrer"

// webhook-signature.ts
export function signPayload(secret: string, timestamp: number, body: string): string;  // "t=<ts>,v1=<hex hmac-sha256(secret, `${ts}.${body}`)>"
export function verifySignature(secret: string, header: string, body: string, now: number, toleranceS = 300): boolean;  // constant-time compare
export function backoffDelayMs(attempt: number): number | null;  // 1→60s, 2→300s, 3→1800s, 4→7200s, 5→21600s, ≥6→null (give up)
```

### 4.2 Server utilities
```ts
// src/lib/net/safe-fetch.ts — used by the monitor runner and webhook dispatcher
export function isBlockedAddress(ip: string): boolean; // loopback, RFC1918, link-local (169.254/16 incl. metadata), CGNAT, ULA fc00::/7, ::1, 0.0.0.0/8, multicast
export async function safeFetch(url: string, init: { method: 'GET'|'HEAD'|'POST'; timeoutMs: number; headers?: Record<string,string>; body?: string }): Promise<{ status: number; latencyMs: number; bodySnippet: string }>;
// http/https only; resolves DNS first and rejects blocked IPs unless ALLOW_PRIVATE_TARGETS=true; no redirects followed (manual, max 3, each re-validated); body read capped at 64 KiB.

// src/lib/auth
export async function hashPassword(pw: string): Promise<string>;                  // argon2id, m=19456, t=2, p=1
export async function verifyPassword(hash: string, pw: string): Promise<boolean>;
export async function createSession(userId: string): Promise<{ token: string; expiresAt: Date }>;
export async function validateSession(token: string): Promise<{ user: AdminUser; session: Session } | null>; // slides expiry when < 3.5 days left
export async function invalidateSession(sessionId: string): Promise<void>;
export async function requireAdmin(): Promise<AdminUser>;  // reads cookie `pb_session`; redirects to /admin/login if missing/invalid

// src/lib/env.ts — Zod-validated, imported once; throws at boot with a list of missing vars
```

### 4.3 HTTP endpoints

All JSON responses use `Content-Type: application/json`. Errors use one shape:
`{ "error": { "code": "VALIDATION_FAILED" | "UNAUTHORIZED" | "NOT_FOUND" | "RATE_LIMITED" | "INTERNAL", "message": string, "details"?: unknown } }`.

| Method | Path | Auth | Request | Response 2xx | Errors |
|---|---|---|---|---|---|
| GET | `/api/health` | none | — | `200 {"status":"ok","db":"ok","time":ISO}` | `503 {"status":"degraded","db":"error"}` |
| GET | `/api/v1/summary` | none | — | `200 Summary` | 500 |
| GET | `/api/v1/components` | none | — | `200 {"components": ComponentDTO[]}` | 500 |
| GET | `/api/v1/incidents` | none | `?status=open\|resolved&limit=1..50&cursor=<opaque>` | `200 {"incidents": IncidentDTO[], "nextCursor": string\|null}` | 400 |
| GET | `/api/v1/incidents/{id}` | none | — | `200 IncidentDTO` (with updates) | 404 |
| POST | `/api/v1/ingest/alertmanager` | `Authorization: Bearer <INGEST_TOKEN>` | Alertmanager v4 payload, ≤ 256 KiB | `202 {"accepted": n, "opened": n, "updated": n, "resolved": n, "unmapped": n}` | 400, 401, 413 |
| GET | `/feed.rss`, `/feed.atom` | none | — | RSS 2.0 / Atom 1.0, last 50 incident updates | — |
| GET | `/api/cron/daily` | `Authorization: Bearer <CRON_SECRET>` | — | `200 {"rolledUp": n, "pruned": n}` | 401 |

Public API responses send `Cache-Control: public, s-maxage=30, stale-while-revalidate=60` and
`Access-Control-Allow-Origin: *` (read-only, no credentials).

```ts
type ComponentDTO = { id: string; slug: string; name: string; service: { slug: string; name: string }; status: ComponentStatus; updatedAt: string; uptime90d: number | null };
type Summary = { status: { indicator: ComponentStatus; description: string }; components: ComponentDTO[]; openIncidents: IncidentDTO[]; generatedAt: string };
type IncidentDTO = { id: string; title: string; impact: Impact; status: 'investigating'|'identified'|'monitoring'|'resolved'; source: 'manual'|'alertmanager';
  startedAt: string; resolvedAt: string|null; components: { slug: string; name: string }[];
  updates?: { id: string; status: string; bodyHtml: string; createdAt: string }[]; url: string };
```

Admin mutations are **Server Actions** (not a public API). Every action: `await requireAdmin()` → Zod parse
`FormData` → service call → `revalidatePath` → return `{ ok: true } | { ok: false, fieldErrors }`.
Next.js checks the `Origin` header on Server Actions (CSRF protection); the session cookie is `SameSite=Lax`.

### 4.4 Outbound webhook contract
```
POST <subscriber url>
Content-Type: application/json
User-Agent: pulseboard-webhook/1
X-Pulseboard-Event: incident.created | incident.updated | incident.resolved | component.status_changed
X-Pulseboard-Delivery: <delivery uuid>
X-Pulseboard-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256(secret, "<t>.<raw body>")>

{ "id": "<event uuid>", "type": "...", "createdAt": ISO, "data": { "incident": IncidentDTO } | { "component": ComponentDTO, "previousStatus": ComponentStatus } }
```
2xx = delivered. Anything else, timeout (5 s) or network error = retry per `backoffDelayMs`. Receivers should dedupe
on `id`. A "Send test event" button posts a `ping` event.

### 4.5 Alertmanager ingest (pairs with hostpulse)

Alertmanager config (example ships as `docs/examples/alertmanager.yml`):
```yaml
receivers:
  - name: pulseboard
    webhook_configs:
      - url: https://<your-app>/api/v1/ingest/alertmanager
        send_resolved: true
        http_config:
          authorization: { type: Bearer, credentials_file: /etc/alertmanager/pulseboard_token }
```
hostpulse alert rules add `labels: { pulseboard_component: "<component-slug>", severity: critical|warning }`.

Algorithm (`planAlertActions`, then executed in one transaction by `alertIngestService`):
- For each alert, key = `fingerprint`.
- **firing**, no existing link (or existing link's incident is resolved) → `open`: new incident (title from
  `annotations.summary` ?? `labels.alertname`, impact from `severity`, body from `annotations.description`), link row,
  affected component if `pulseboard_component` matches a slug, else `component_id = NULL` (unmapped, FR-16).
- **firing**, existing open link → `noop` (only `last_seen_at` bumped). Re-delivery is idempotent (NFR-10).
- **resolved**, existing firing link → mark link resolved; if *all* links of that incident are resolved → `resolve`
  (post a `resolved` update "Alert resolved at <endsAt>"), otherwise `update` (note which alert cleared).
- **resolved**, no link or already resolved → `noop`.
- Alerts sharing a `groupKey` and component in one payload attach to the same new incident.

## 5. Error handling

- **Boundaries validate, the core trusts.** Zod parses every request, form, ingest body and env var. Failures map to
  `400 VALIDATION_FAILED` with `fieldErrors` (never stack traces).
- Route handlers wrap logic in `withApiErrors(handler)`: known `AppError` subclasses (`NotFoundError`, `AuthError`,
  `RateLimitError`, `ValidationError`) map to their codes; anything else → `500 INTERNAL`, logged with a request id.
- **Worker:** each monitor check and each delivery is isolated in try/catch; one failure never aborts the pass. A pass
  logs a JSON summary `{checked, failed, delivered, retried, durationMs}` and exits non-zero only on DB connection
  failure (so the GitHub Action shows red).
- Network errors in checks are *results*, not exceptions: stored as `ok=false, error="timeout"|"dns"|"refused"|"tls"|"blocked_address"|...`.
- DB writes that span rows use a transaction (`db.transaction`). Services are the only place that opens one.
- Logging: a tiny `logger` (JSON lines to stdout) with `level`, `msg`, `reqId`; never logs secrets, tokens, passwords
  or full webhook payloads.

## 6. Security model

| Asset / entry point | Threat | Control |
|---|---|---|
| Admin login | Credential stuffing, brute force | Argon2id; rate limit 5 attempts / 15 min per IP and per email (`login_attempts`); generic "invalid credentials" message; constant-time path for unknown email (verify against a dummy hash). |
| Session | Theft, fixation | 32 random bytes (base64url) token in `pb_session` cookie (HttpOnly, Secure in prod, SameSite=Lax, Path=/); only SHA-256 hash stored; new session on login; deleted on logout. |
| Admin mutations | CSRF | Server Actions' built-in Origin check + SameSite cookie; no state-changing GET. |
| Every admin page/action | Missing authz | `requireAdmin()` at the top of each admin layout **and** each action (layouts alone are not a security boundary). Tested. |
| Ingest endpoint | Spoofed alerts | Bearer token compared with `crypto.timingSafeEqual`; 256 KiB body cap; Zod schema; rate limit 60 req/min/IP. |
| Daily cron endpoint | Unauthorized trigger | `CRON_SECRET` bearer, constant-time compare. |
| Monitors & webhooks | SSRF into private networks / cloud metadata | `safeFetch`: http/https only, DNS resolve + block private/link-local/loopback ranges, revalidate each redirect, 10 s timeout, 64 KiB body cap. `ALLOW_PRIVATE_TARGETS=true` for self-hosted LANs only. |
| Markdown | Stored XSS | `rehype-sanitize` with the default (GitHub) schema; raw HTML disabled; output stored sanitized and rendered via `dangerouslySetInnerHTML` only from that column. Tests feed XSS payloads. |
| Whole site | Clickjacking, injection | Headers in `next.config.ts`: CSP (`default-src 'self'`; no `unsafe-eval`), `X-Frame-Options: DENY`/`frame-ancestors 'none'`, `Referrer-Policy: strict-origin-when-cross-origin`, HSTS, `X-Content-Type-Options: nosniff`. |
| Secrets | Leakage | Only via env (`DATABASE_URL`, `INGEST_TOKEN`, `CRON_SECRET`, `SESSION_COOKIE_SECURE`); `.env.example` lists names only; webhook secrets shown once in the UI. GitHub Actions secrets for `DATABASE_URL`. |
| Dependencies | Supply chain | Lockfile committed; `npm ci`; Dependabot weekly; `npm audit --audit-level=high` in CI. |

## 7. Directory layout to build

```
.
├── .github/workflows/{ci.yml, worker.yml}   # ci.yml: lint, typecheck, unit, build, e2e jobs
├── docker-compose.yml          # postgres:17 + app + worker --loop (self-host / local)
├── Dockerfile
├── drizzle.config.ts
├── drizzle/                    # generated SQL migrations (committed)
├── docs/{ARCHITECTURE.md, REQUIREMENTS.md, decisions/, plans/, examples/alertmanager.yml, screenshots/}
├── e2e/                        # Playwright specs + fixtures
├── scripts/{create-admin.ts, seed-demo.ts}
├── src/
│   ├── app/
│   │   ├── (public)/{page.tsx, incidents/page.tsx, incidents/[id]/page.tsx, layout.tsx}
│   │   ├── admin/{layout.tsx, page.tsx, login/, components/, services/, incidents/, webhooks/, alerts/}
│   │   ├── api/{health/route.ts, cron/daily/route.ts, v1/{summary,components,incidents,incidents/[id],ingest/alertmanager}/route.ts}
│   │   ├── feed.rss/route.ts, feed.atom/route.ts
│   │   └── layout.tsx, globals.css
│   ├── components/{status/, admin/, ui/}
│   ├── lib/
│   │   ├── domain/{status,uptime,monitor,alertmanager,markdown,webhook-signature}.ts (+ .test.ts beside each)
│   │   ├── services/{status,component,incident,alert-ingest,webhook,feed}.service.ts (+ tests)
│   │   ├── db/{schema.ts, client.ts, repositories/*.ts, test-db.ts}
│   │   ├── auth/{password,session,require-admin,rate-limit}.ts
│   │   ├── net/safe-fetch.ts
│   │   ├── http/{errors.ts, with-api-errors.ts}
│   │   ├── env.ts, logger.ts
│   └── worker/{index.ts, run-monitors.ts, deliver-webhooks.ts, rollup.ts}
├── .env.example
├── next.config.ts, tailwind/postcss config, tsconfig.json, vitest.config.ts, playwright.config.ts
└── package.json
```

## 8. Testing strategy

| Layer | Tool | Scope | DB |
|---|---|---|---|
| Domain | Vitest | Pure functions: every branch of status precedence, uptime math, alert planning, signature, backoff, markdown sanitization | none |
| Server utils | Vitest | `safeFetch` (mock `dns.lookup` + local HTTP server on 127.0.0.1 with `ALLOW_PRIVATE_TARGETS` toggled), auth hashing/sessions | PGlite |
| Services & repositories | Vitest | Incident lifecycle, ingest idempotency, outbox enqueue, rollups, retention | **PGlite** via `createTestDb()` that runs the Drizzle migrations in-memory per test file |
| Worker | Vitest | One pass against PGlite + a local `http.createServer` target and a local webhook receiver | PGlite |
| Route handlers | Vitest | Call exported `GET/POST` with a `Request`; assert status codes, error shape, auth | PGlite |
| E2E | Playwright (Chromium) | Login → create component/monitor → open incident with Markdown → public page shows it → resolve → feed contains it; ingest via `request.post` | Postgres service container in CI, docker compose locally |

Conventions: tests sit beside the file (`foo.ts` → `foo.test.ts`); test names are `describe('<unit>') / it('<behaviour>')`
and match the names in the implementation plan; time is injected (`now: Date` parameters, or `vi.useFakeTimers()`),
never read from the wall clock inside domain code. Coverage gate: `src/lib/**` ≥ 80 % lines (NFR-04).

Commands: `npm test` (Vitest, all units), `npm run test:cov`, `npm run test:e2e` (needs `DATABASE_URL` to a
disposable Postgres), `npm run lint`, `npm run typecheck`.

## 9. Configuration (`.env.example`)

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | yes | Postgres connection string (Neon pooled URL in prod). |
| `INGEST_TOKEN` | yes | Bearer token for Alertmanager ingest (≥ 32 chars). |
| `CRON_SECRET` | yes | Bearer for `/api/cron/daily`. |
| `PUBLIC_BASE_URL` | yes | Absolute URL used in feeds and webhook payloads. |
| `SITE_NAME` | no | Defaults to "pulseboard". |
| `ALLOW_PRIVATE_TARGETS` | no | `true` only for self-hosted LAN monitoring. |
| `WORKER_LOOP_INTERVAL_S` | no | Loop interval for `--loop` (default 60). |
