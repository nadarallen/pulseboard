# Implementation plan — pulseboard

Work **milestone by milestone, in order**. Within a milestone, do tasks in order. Before ticking a box:
the task's unit tests exist and pass, and its **acceptance command** exits 0.
Contracts (types, endpoints, schema) are defined in [`../ARCHITECTURE.md`](../ARCHITECTURE.md). If a task needs a contract
change, update ARCHITECTURE.md in the same commit and say so in the commit message.

**Global definition of done (applies to every task):** `npm run lint && npm run typecheck && npm test` pass; no
`console.log` left in `src/` (use `logger`); no secrets or personal paths committed; the checkbox here is ticked.

Estimates assume part-time work (~15–20 h/week). **MVP total: ~54 h ≈ 3 weeks.**

| Milestone | Title | Est. |
|---|---|---|
| M0 | Project scaffold and tooling | 3 h |
| M1 | Database schema and test harness | 6 h |
| M2 | Domain logic (pure) | 5 h |
| M3 | Uptime check worker | 6 h |
| M4 | Public status page, JSON API and feeds | 7 h |
| M5 | Admin auth and dashboard | 9 h |
| M6 | Alertmanager ingest | 4 h |
| M7 | Outbound webhooks | 5 h |
| M8 | CI, scheduled worker and free deployment | 4 h |
| M9 | End-to-end tests | 3 h |
| M10 | Demo and README screenshots | 2 h |
| | **MVP total** | **54 h** |

---

## M0 — Project scaffold and tooling (3 h)

### - [ ] T0.1 Next.js app scaffold
- **Files:** `package.json`, `tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `src/app/layout.tsx`, `src/app/globals.css`, `src/app/(public)/page.tsx` (placeholder), `.nvmrc` (`24`), `.env.example`.
- **Behaviour:** `create-next-app` with App Router, TypeScript, Tailwind, ESLint, `src/` dir, import alias `@/*`. TS `strict: true`, `noUncheckedIndexedAccess: true`. Scripts: `dev`, `build`, `start`, `lint`, `typecheck` (`tsc --noEmit`), `test` (`vitest run`), `test:watch`, `test:cov`, `test:e2e`, `db:generate`, `db:migrate`, `worker`, `create-admin`, `seed:demo`. Pin exact dependency versions.
- **Tests:** covered by T0.2 smoke test.
- **Edge cases:** none.
- **Acceptance:** `npm ci && npm run build && npm run typecheck`
- **Done when:** build succeeds and the placeholder page renders with `npm run dev`.

### - [ ] T0.2 Vitest, env validation and logger
- **Files:** `vitest.config.ts`, `src/lib/env.ts`, `src/lib/env.test.ts`, `src/lib/logger.ts`, `src/lib/logger.test.ts`.
- **Signatures:** `export function parseEnv(source: Record<string, string|undefined>): Env` and `export const env: Env` (lazy getter so tests can avoid it); `logger.info|warn|error(msg: string, fields?: Record<string, unknown>)`.
- **Behaviour:** Zod schema per ARCHITECTURE §9; `parseEnv` throws one `Error` listing *all* missing/invalid variables. Logger writes one JSON line to stdout/stderr and redacts keys matching `/token|secret|password|authorization|cookie/i`.
- **Unit tests:**
  - `parseEnv › accepts a complete valid env` — returns typed object; defaults `SITE_NAME='pulseboard'`, `WORKER_LOOP_INTERVAL_S=60`.
  - `parseEnv › lists every missing variable in one error` — missing `DATABASE_URL` and `INGEST_TOKEN` → message contains both.
  - `parseEnv › rejects INGEST_TOKEN shorter than 32 chars`.
  - `parseEnv › parses ALLOW_PRIVATE_TARGETS 'true'/'false' to boolean, default false`.
  - `logger › writes a single JSON line with level, msg and time`.
  - `logger › redacts secret-like keys` — `{token:'x', nested:{password:'y'}}` → both `"[redacted]"`.
- **Edge cases:** empty-string env values count as missing; `PUBLIC_BASE_URL` trailing slash stripped.
- **Acceptance:** `npm test -- src/lib/env.test.ts src/lib/logger.test.ts`
- **Done when:** tests pass; `.env.example` lists every variable with a placeholder.

---

## M1 — Database schema and test harness (6 h)

### - [ ] T1.1 Drizzle schema and migrations
- **Files:** `drizzle.config.ts`, `src/lib/db/schema.ts`, `drizzle/0000_*.sql` (generated), `src/lib/db/client.ts`, `docker-compose.yml` (postgres:17 service only for now).
- **Behaviour:** All tables, enums and indexes from ARCHITECTURE §3. `client.ts` exports `db` (postgres.js, `max: 1` when `process.env.VERCEL`, `prepare: false` for Neon pooler) and `type DB`.
- **Tests:** via T1.2.
- **Edge cases:** cascade deletes as specified; `components.slug`, `services.slug`, `admin_users.email` unique.
- **Acceptance:** `docker compose up -d db && npm run db:migrate`
- **Done when:** migrations apply cleanly to an empty database and are committed.

### - [ ] T1.2 PGlite test database helper
- **Files:** `src/lib/db/test-db.ts`, `src/lib/db/schema.test.ts`.
- **Signatures:** `export async function createTestDb(): Promise<{ db: DB; close(): Promise<void> }>` — new in-memory PGlite, applies `drizzle/` migrations, returns a Drizzle instance typed like production.
- **Unit tests:**
  - `schema › migrations apply to an empty database` — `select 1 from components` works.
  - `schema › deleting a service cascades to its components and monitors`.
  - `schema › component slug is unique` — second insert rejects.
  - `schema › daily_uptime primary key prevents duplicate (component, day)`.
  - `schema › webhook_deliveries is unique on (webhook_id, event_id)`.
- **Edge cases:** each test file gets its own DB (no shared state); helper must close PGlite in `afterAll`.
- **Acceptance:** `npm test -- src/lib/db`
- **Done when:** tests pass without Docker running.

### - [ ] T1.3 Repositories
- **Files:** `src/lib/db/repositories/{services,components,monitors,checks,incidents,alerts,webhooks,uptime,users,sessions}.repo.ts`, `src/lib/db/repositories/repositories.test.ts`.
- **Signatures (examples; keep one function per query):** `listServicesWithComponents(db)`, `getComponentBySlug(db, slug)`, `upsertComponent(db, input)`, `listDueMonitors(db, now, limit)` (uses `FOR UPDATE SKIP LOCKED` inside a tx), `insertCheckResult(db, row)`, `listOpenIncidents(db)`, `listIncidents(db, {status, limit, cursor})` (keyset on `(started_at, id)`), `getIncidentWithUpdates(db, id)`, `getAlertLinks(db, fingerprints)`, `listDailyUptime(db, componentIds, fromDay)`.
- **Behaviour:** queries only; no business rules; every function takes `db` (or a tx) as the first argument.
- **Unit tests:**
  - `repositories › listServicesWithComponents orders by sort_order then name`.
  - `repositories › listDueMonitors returns only enabled monitors with next_check_at <= now`.
  - `repositories › listIncidents paginates with a stable cursor` — 5 incidents, limit 2 → 3 pages, no duplicates.
  - `repositories › getIncidentWithUpdates returns updates oldest first`.
  - `repositories › getIncidentWithUpdates returns null for unknown id`.
- **Edge cases:** an invalid cursor throws `ValidationError` (mapped to 400); it is never silently treated as the first page.
- **Acceptance:** `npm test -- src/lib/db`
- **Done when:** tests pass.

---

## M2 — Domain logic (5 h)

All files in `src/lib/domain/`, no imports from `db`, `next` or network. Signatures exactly as ARCHITECTURE §4.1.

### - [ ] T2.1 Status precedence — `status.ts`, `status.test.ts`
- **Unit tests:**
  - `worstStatus › returns operational for no input`.
  - `worstStatus › major_outage beats partial_outage beats degraded_performance beats under_maintenance`.
  - `impactToStatus › maps none, minor, major, critical` (table test, 4 rows).
  - `computeEffectiveStatus › monitor down alone gives major_outage`.
  - `computeEffectiveStatus › override under_maintenance with monitor up gives under_maintenance`.
  - `computeEffectiveStatus › open critical incident beats an operational override`.
  - `computeEffectiveStatus › monitor unknown is treated as operational`.
  - `overallStatus › all operational → "All systems operational"`; `any major_outage → "Major outage"`; `only maintenance → "Under maintenance"`.
- **Acceptance:** `npm test -- src/lib/domain/status.test.ts`

### - [ ] T2.2 Uptime math — `uptime.ts`, `uptime.test.ts`
- **Unit tests:**
  - `buildUptimeBar › returns exactly 90 cells oldest to newest ending today (UTC)`.
  - `buildUptimeBar › fills days with no row as null uptime and null worst`.
  - `buildUptimeBar › ignores rows older than the window`.
  - `buildUptimeBar › uses UTC day boundaries` — `today = 2026-03-01T00:30:00+05:30` → last cell `2026-02-28`.
  - `uptimePercent › returns null when total is 0`; `› rounds to 2 dp (2/3 → 66.67)`.
  - `aggregateUptime › weights by checks, not by days` — (1/1, 0/99) → 1.00, not 50.
- **Edge cases:** leap day; `days` param 1; rows with `checks_total=0` but `worst_status` set (incident without checks) keep `worst`.
- **Acceptance:** `npm test -- src/lib/domain/uptime.test.ts`

### - [ ] T2.3 Monitor evaluation — `monitor.ts`, `monitor.test.ts`
- **Unit tests:**
  - `evaluateCheck › 200 within 200–399 is ok`; `› 500 is not ok`; `› error with null status is not ok`.
  - `nextMonitorState › stays up until failures reach threshold` (threshold 2: 1 failure → up, 2 → down).
  - `nextMonitorState › one success resets failures and sets up`.
  - `nextMonitorState › first ever success from unknown becomes up`.
- **Acceptance:** `npm test -- src/lib/domain/monitor.test.ts`

### - [ ] T2.4 Markdown — `markdown.ts`, `markdown.test.ts`
- **Behaviour:** unified: `remark-parse` → `remark-gfm` → `remark-rehype` (no `allowDangerousHtml`) → `rehype-sanitize` → add `rel`/`target` on links → `rehype-stringify`.
- **Unit tests:**
  - `renderMarkdown › renders headings, lists, code and GFM tables`.
  - `renderMarkdown › strips <script> and raw HTML`.
  - `renderMarkdown › removes javascript: links` — `[x](javascript:alert(1))` has no `href="javascript`.
  - `renderMarkdown › strips event handlers from images` — `<img src=x onerror=alert(1)>` produces no `onerror`.
  - `renderMarkdown › adds rel="nofollow noopener noreferrer" to links`.
  - `renderMarkdown › returns empty string for empty input`.
- **Edge cases:** 20 KB body max is enforced by the Zod schema in services, not here.
- **Acceptance:** `npm test -- src/lib/domain/markdown.test.ts`

### - [ ] T2.5 Webhook signature and backoff — `webhook-signature.ts`, `webhook-signature.test.ts`
- **Unit tests:**
  - `signPayload › produces t=<ts>,v1=<64 hex chars>` and matches a known HMAC vector.
  - `verifySignature › accepts a fresh valid signature`.
  - `verifySignature › rejects a tampered body`.
  - `verifySignature › rejects a timestamp older than tolerance`.
  - `verifySignature › rejects a malformed header without throwing`.
  - `backoffDelayMs › follows 60s, 300s, 1800s, 7200s, 21600s then null`.
- **Acceptance:** `npm test -- src/lib/domain/webhook-signature.test.ts`

### - [ ] T2.6 Alertmanager planning — `alertmanager.ts`, `alertmanager.test.ts`, `src/lib/domain/__fixtures__/alertmanager-*.json`
- **Behaviour:** see ARCHITECTURE §4.5. Fixtures: `firing-mapped.json`, `firing-unmapped.json`, `resolved.json`, `mixed-group.json` (copied from the official v4 format).
- **Unit tests:**
  - `alertmanagerPayloadSchema › parses the official v4 example`; `› rejects version "3"`; `› rejects missing alerts array`.
  - `severityToImpact › critical→major, warning→minor, info/undefined→minor`.
  - `planAlertActions › opens an incident for a new firing alert mapped to a component`.
  - `planAlertActions › opens an unmapped incident when the component slug is unknown` (`componentId: null`).
  - `planAlertActions › is a noop for an alert already firing` (idempotent re-delivery).
  - `planAlertActions › resolves when the last firing alert of an incident resolves`.
  - `planAlertActions › updates (not resolves) when other alerts of the incident still fire`.
  - `planAlertActions › groups alerts of one payload and component into one open action`.
  - `planAlertActions › reopens a new incident when a resolved fingerprint fires again`.
- **Acceptance:** `npm test -- src/lib/domain/alertmanager.test.ts`

**M2 done when:** `npm run test:cov -- src/lib/domain` reports ≥ 95 % lines for `src/lib/domain`.

---

## M3 — Uptime check worker (6 h)

### - [ ] T3.1 SSRF-safe fetch — `src/lib/net/safe-fetch.ts`, `safe-fetch.test.ts`
- **Signatures:** ARCHITECTURE §4.2. Accept an injectable `lookup` (defaults to `dns.promises.lookup` with `all: true`) for tests.
- **Unit tests:**
  - `isBlockedAddress › blocks 127.0.0.1, 10.0.0.1, 172.16.0.1, 192.168.1.1, 169.254.169.254, 100.64.0.1, ::1, fc00::1, fe80::1, 0.0.0.0` (table).
  - `isBlockedAddress › allows 1.1.1.1 and 2606:4700::1111`.
  - `isBlockedAddress › blocks IPv4-mapped IPv6 ::ffff:127.0.0.1`.
  - `safeFetch › rejects non-http(s) schemes` (`file:`, `ftp:`).
  - `safeFetch › rejects a hostname that resolves to a private IP` (mock lookup → `10.0.0.5`).
  - `safeFetch › rejects if any resolved address is private` (mixed public + private).
  - `safeFetch › returns status and latency from a local server when ALLOW_PRIVATE_TARGETS is true`.
  - `safeFetch › times out after timeoutMs` (server that never responds; result rejects with `TimeoutError`).
  - `safeFetch › re-validates redirect targets and stops after 3 redirects`.
  - `safeFetch › caps the body read at 64 KiB`.
- **Edge cases:** DNS rebinding is reduced by pinning the resolved IP for the connection (undici `Agent` with a `connect.lookup` that returns the validated address).
- **Acceptance:** `npm test -- src/lib/net`

### - [ ] T3.2 Monitor runner — `src/worker/run-monitors.ts`, `run-monitors.test.ts`, `src/lib/services/status.service.ts` (`recomputeComponentStatus`)
- **Signatures:** `export async function runDueMonitors(db: DB, opts: { now: Date; fetcher?: typeof safeFetch; limit?: number }): Promise<{ checked: number; failed: number; statusChanges: number }>`; `export async function recomputeComponentStatus(tx, componentId: string, now: Date): Promise<{ changed: boolean; from: ComponentStatus; to: ComponentStatus }>`.
- **Behaviour:** ARCHITECTURE §2 steps 1–2. Checks run with concurrency 5. `next_check_at = now + interval_s`. Status changes insert `status_events` and enqueue `component.status_changed` (enqueue function stubbed until M7; keep the call site).
- **Unit tests (PGlite + fake fetcher):**
  - `runDueMonitors › records an ok result and keeps component operational`.
  - `runDueMonitors › marks component major_outage only after failure_threshold consecutive failures`.
  - `runDueMonitors › recovers to operational on the next success and writes a status_event`.
  - `runDueMonitors › skips disabled monitors and monitors not yet due`.
  - `runDueMonitors › one throwing check does not stop the others`.
  - `runDueMonitors › stores error code "timeout" when the fetcher times out`.
  - `recomputeComponentStatus › keeps the open incident impact when the monitor is up`.
- **Acceptance:** `npm test -- src/worker/run-monitors.test.ts`

### - [ ] T3.3 Rollups and retention — `src/worker/rollup.ts`, `rollup.test.ts`
- **Signatures:** `rollupDays(db, { now, days: 2 }): Promise<number>`; `pruneOldData(db, { now }): Promise<{ checks: number; deliveries: number; rollups: number }>`.
- **Unit tests:**
  - `rollupDays › aggregates checks into checks_total and checks_ok per UTC day`.
  - `rollupDays › is idempotent when run twice`.
  - `rollupDays › records worst_status from status_events and incident ids for the day`.
  - `pruneOldData › deletes check_results older than 7 days and keeps newer ones`.
  - `pruneOldData › deletes daily_uptime older than 400 days`.
- **Acceptance:** `npm test -- src/worker/rollup.test.ts`

### - [ ] T3.4 Worker entry point — `src/worker/index.ts`, `index.test.ts`
- **Behaviour:** `npm run worker` (via `tsx src/worker/index.ts`) runs one pass: monitors → webhooks (no-op until M7) → rollups (last 2 days) → prune (once per run is fine). `--loop` repeats every `WORKER_LOOP_INTERVAL_S`, handles SIGTERM gracefully. Logs one JSON summary per pass. Exit code 1 on DB connection failure only.
- **Unit tests:**
  - `worker › runPass calls stages in order and returns a summary`.
  - `worker › a failing stage is logged and the next stage still runs`.
- **Acceptance:** `npm test -- src/worker && docker compose up -d db && npm run db:migrate && npm run worker`
- **Done when:** a manual run against local Postgres prints the summary line.

---

## M4 — Public status page, JSON API and feeds (7 h)

### - [ ] T4.1 Status service — `src/lib/services/status.service.ts` (+ test)
- **Signatures:** `getSummary(db, now): Promise<Summary>`; `getComponentUptime(db, componentIds, now): Promise<Map<string, DayCell[]>>`; `toIncidentDTO(row, baseUrl)`.
- **Unit tests:**
  - `getSummary › returns overall indicator from component statuses`.
  - `getSummary › includes only open incidents with their components`.
  - `getComponentUptime › returns 90 cells per component, null-filled`.
- **Acceptance:** `npm test -- src/lib/services/status.service.test.ts`

### - [ ] T4.2 Public pages — `src/app/(public)/page.tsx`, `incidents/page.tsx`, `incidents/[id]/page.tsx`, `src/components/status/{StatusBanner,ServiceGroup,ComponentRow,UptimeBar,IncidentCard,IncidentTimeline,StatusIcon}.tsx`
- **Behaviour:** FR-09–FR-11, `revalidate = 60`. Uptime bar: 90 `<button>`s (or focusable `<li tabindex=0>`) with `aria-label="2026-03-01: 99.31% uptime, 1 incident"`, tooltip on hover/focus; colours + icon + text per NFR-09. Mobile: bar shows the last 30 days under 640 px. Incident body rendered from stored `body_html`. 404 page for unknown incident.
- **Unit tests (Vitest + @testing-library/react, jsdom):**
  - `UptimeBar › renders one cell per day with an accessible label`.
  - `UptimeBar › renders no-data days as grey with "No data"`.
  - `StatusIcon › renders a text label for every status` (never colour only).
  - `IncidentTimeline › shows updates newest first with status badges`.
- **Acceptance:** `npm test -- src/components/status && npm run build`
- **Done when:** with `npm run seed:demo` (T10.1 stub allowed: a minimal seed script now) the page shows services, bars and an incident.

### - [ ] T4.3 JSON API — `src/app/api/v1/{summary,components,incidents,incidents/[id]}/route.ts`, `src/app/api/health/route.ts`, `src/lib/http/{errors,with-api-errors}.ts` (+ tests)
- **Behaviour:** ARCHITECTURE §4.3 including cache and CORS headers and the error shape.
- **Unit tests (call handlers directly with `new Request(...)`, PGlite injected via a `getDb()` seam):**
  - `GET /api/v1/summary › returns 200 with indicator and components`.
  - `GET /api/v1/incidents › validates limit (0 and 51 → 400 VALIDATION_FAILED)`.
  - `GET /api/v1/incidents › filters by status=resolved`.
  - `GET /api/v1/incidents/[id] › returns 404 NOT_FOUND for an unknown uuid and 400 for a non-uuid`.
  - `GET /api/health › returns 503 when the DB query fails`.
  - `withApiErrors › maps unknown errors to 500 INTERNAL without leaking the message`.
- **Acceptance:** `npm test -- src/app/api src/lib/http`

### - [ ] T4.4 Feeds — `src/lib/services/feed.service.ts`, `src/app/feed.rss/route.ts`, `src/app/feed.atom/route.ts` (+ tests)
- **Signatures:** `buildFeed(db, { baseUrl, siteName, limit: 50 }): Promise<Feed>` (from `feed` package).
- **Unit tests:**
  - `buildFeed › produces one item per incident update, newest first`.
  - `buildFeed › item links point to the incident permalink with the update anchor`.
  - `rss route › returns application/rss+xml that parses as XML`.
  - `atom route › returns application/atom+xml with an <updated> element`.
  - `buildFeed › escapes titles containing & < >`.
- **Acceptance:** `npm test -- src/lib/services/feed.service.test.ts src/app/feed.rss src/app/feed.atom`

---

## M5 — Admin auth and dashboard (9 h)

### - [ ] T5.1 Passwords, sessions, rate limit — `src/lib/auth/{password,session,rate-limit,require-admin}.ts` (+ tests), `scripts/create-admin.ts`
- **Signatures:** ARCHITECTURE §4.2; `checkRateLimit(db, key, { limit: 5, windowS: 900, now }): Promise<{ allowed: boolean; retryAfterS: number }>`.
- **Unit tests:**
  - `password › verifies a correct password and rejects a wrong one`.
  - `password › hash uses argon2id parameters` (hash string starts with `$argon2id$`).
  - `session › createSession stores only the SHA-256 of the token`.
  - `session › validateSession returns null for an expired session and deletes it`.
  - `session › validateSession extends expiry when less than half remains`.
  - `session › invalidateSession removes the row`.
  - `rateLimit › allows 5 attempts then blocks the 6th within the window`.
  - `rateLimit › resets after the window passes`.
  - `createAdmin script › lowercases email and refuses a duplicate`.
- **Edge cases:** password min length 12, max 128; unknown email still runs a dummy verify (timing).
- **Acceptance:** `npm test -- src/lib/auth scripts`

### - [ ] T5.2 Login/logout UI and guard — `src/app/admin/login/{page.tsx,actions.ts}`, `src/app/admin/layout.tsx`, `src/app/admin/logout/route.ts` (POST only), `src/middleware.ts` (cheap cookie-presence redirect only; real check is `requireAdmin`)
- **Unit tests:**
  - `loginAction › sets pb_session cookie with HttpOnly, SameSite=Lax and returns redirect on success`.
  - `loginAction › returns a generic error for wrong password and unknown email (same message)`.
  - `loginAction › returns RATE_LIMITED after 5 failures`.
  - `requireAdmin › redirects to /admin/login without a valid session`.
- **Acceptance:** `npm test -- src/app/admin/login src/lib/auth`

### - [ ] T5.3 Services, components and monitors CRUD — `src/lib/services/component.service.ts` (+ test), `src/app/admin/{services,components}/**` (pages + `actions.ts`), `src/components/admin/*`
- **Behaviour:** FR-01–FR-03. Slug auto-generated from name, editable, `^[a-z0-9-]{2,64}$`. Monitor URL validated as http(s). Reorder with up/down buttons (no drag-and-drop in MVP). Every action calls `requireAdmin()`.
- **Unit tests:**
  - `componentService › creates a component under a service with a unique slug`.
  - `componentService › rejects a duplicate slug with a field error`.
  - `componentService › setting an override recomputes status and writes a status_event`.
  - `componentService › deleting a component removes its monitor and check results`.
  - `componentService › upsertMonitor clamps interval to ≥ 60 s and timeout to ≤ 10 000 ms`.
  - `component actions › every exported action calls requireAdmin` (spy on `requireAdmin`; loop over exports).
- **Acceptance:** `npm test -- src/lib/services/component.service.test.ts src/app/admin`

### - [ ] T5.4 Incidents — `src/lib/services/incident.service.ts` (+ test), `src/app/admin/incidents/**`
- **Signatures:** `createIncident(db, input, actor, now)`, `addUpdate(db, incidentId, input, actor, now)`, `listForAdmin(db)`.
- **Behaviour:** FR-06–FR-08. One transaction per call; sanitized HTML stored; component statuses recomputed; `revalidatePath('/')`, `revalidatePath('/incidents')`; webhook enqueue hook (wired in M7). Markdown preview tab in the form uses a Server Action calling `renderMarkdown`.
- **Unit tests:**
  - `incidentService › createIncident stores the first update and affected components`.
  - `incidentService › createIncident raises affected components to the impact status`.
  - `incidentService › resolved update sets resolved_at and restores component status`.
  - `incidentService › rejects updates to a resolved incident`.
  - `incidentService › stores sanitized body_html` (script stripped).
  - `incidentService › rejects body over 20 000 chars`.
- **Acceptance:** `npm test -- src/lib/services/incident.service.test.ts`

### - [ ] T5.5 Admin dashboard — `src/app/admin/page.tsx`, `src/app/admin/alerts/page.tsx`
- **Behaviour:** FR-19 overview cards: components by status, open incidents, unmapped alerts (link to `/admin/alerts` with "map to component" action), last 20 failed checks, failed webhook deliveries.
- **Unit tests:** `adminOverview query › returns counts and the last 20 failed checks newest first` (in `src/lib/services/status.service.test.ts`).
- **Acceptance:** `npm test && npm run build`

---

## M6 — Alertmanager ingest (4 h)

### - [ ] T6.1 Ingest service — `src/lib/services/alert-ingest.service.ts` (+ test)
- **Signatures:** `ingestAlertmanager(db, payload: AlertmanagerPayload, now: Date): Promise<{ accepted; opened; updated; resolved; unmapped }>`.
- **Behaviour:** loads links + component slugs, calls `planAlertActions`, executes actions in one transaction through `incidentService` (author `alertmanager`, source `alertmanager`).
- **Unit tests:**
  - `ingest › firing payload opens an incident linked to the component`.
  - `ingest › delivering the same payload twice creates one incident` (NFR-10).
  - `ingest › resolved payload posts a resolved update and restores status`.
  - `ingest › unmapped alert creates an incident with no components and counts as unmapped`.
  - `ingest › mapping an unmapped alert later (admin action) attaches the component`.
- **Acceptance:** `npm test -- src/lib/services/alert-ingest.service.test.ts`

### - [ ] T6.2 Ingest route — `src/app/api/v1/ingest/alertmanager/route.ts` (+ test), `docs/examples/alertmanager.yml` (exists; keep in sync)
- **Unit tests:**
  - `POST ingest › 401 without or with a wrong bearer token`.
  - `POST ingest › 413 for a body over 256 KiB`.
  - `POST ingest › 400 for invalid JSON and for schema violations`.
  - `POST ingest › 202 with counts for a valid payload`.
  - `POST ingest › compares tokens in constant time` (spy on `timingSafeEqual`).
- **Acceptance:** `npm test -- src/app/api/v1/ingest`
- **Done when:** a `curl` with `docs/examples` fixture against `npm run dev` creates an incident visible on `/`.

---

## M7 — Outbound webhooks (5 h)

### - [ ] T7.1 Webhook service and outbox — `src/lib/services/webhook.service.ts` (+ test), `src/app/admin/webhooks/**`
- **Signatures:** `createWebhook(db, { url, events })` → `{ webhook, secret }` (secret returned once); `enqueueEvent(tx, event: { type, data }, now)` inserts one delivery per enabled matching webhook; `sendTestEvent(db, webhookId)`.
- **Behaviour:** wire `enqueueEvent` into `incidentService` and `recomputeComponentStatus` (replace M3/M5 stubs). URL must be https in production (http allowed when `NODE_ENV !== 'production'`).
- **Unit tests:**
  - `webhookService › createWebhook returns a 43-char base64url secret`.
  - `webhookService › enqueueEvent creates deliveries only for subscribed, enabled webhooks`.
  - `webhookService › enqueueEvent is idempotent per event id`.
  - `incidentService › createIncident enqueues incident.created`.
  - `status recompute › enqueues component.status_changed with previousStatus`.
- **Acceptance:** `npm test -- src/lib/services`

### - [ ] T7.2 Delivery worker — `src/worker/deliver-webhooks.ts` (+ test)
- **Signatures:** `deliverPendingWebhooks(db, { now, fetcher?, limit = 50 }): Promise<{ delivered; retried; failed }>`.
- **Unit tests (local receiver server):**
  - `deliver › sends headers X-Pulseboard-Event, -Delivery and a verifiable -Signature`.
  - `deliver › marks 2xx as delivered`.
  - `deliver › schedules a retry with backoff on 500 and increments attempts`.
  - `deliver › marks failed after the 6th failed attempt`.
  - `deliver › treats a blocked (private) URL as a failure without making a request`.
- **Acceptance:** `npm test -- src/worker/deliver-webhooks.test.ts`

---

## M8 — CI, scheduled worker and free deployment (4 h)

Free targets verified on 2026-12-15 (see ADR 0001): **Vercel Hobby** (app), **Neon Free** (Postgres),
**GitHub Actions** (CI + 5-minute worker cron; free for public repos). Fly.io has no free tier for new users;
Render Free is a fallback app host but its free Postgres expires after 30 days.

### - [ ] T8.1 CI workflow — `.github/workflows/ci.yml`, `.github/dependabot.yml`
- **Behaviour:** on push and PR: Node 24, `npm ci`, `lint`, `typecheck`, `test:cov` (fails under 80 % on `src/lib/**`), `npm audit --audit-level=high`, `build`. Job `e2e` (needs `build`): `services: postgres:17`, `db:migrate`, `npx playwright install --with-deps chromium`, `test:e2e`, upload report on failure. Concurrency group cancels superseded runs.
- **Acceptance:** push a branch → all jobs green in the Actions tab.

### - [ ] T8.2 Scheduled worker — `.github/workflows/worker.yml`
- **Behaviour:** `schedule: - cron: '*/5 * * * *'` + `workflow_dispatch`; `timeout-minutes: 4`; `concurrency: worker` (no overlap); `npm ci` with the npm cache (tsx is a dev dependency, so dev deps are needed); runs `npm run worker` with `DATABASE_URL` from repository secrets. Document in README that GitHub disables schedules after 60 days without commits and how to re-enable.
- **Acceptance:** trigger with `gh workflow run worker.yml` → run succeeds and the summary line appears in logs; a `check_results` row appears in Neon.

### - [ ] T8.3 Deploy to Vercel + Neon — `vercel.json` (daily cron → `/api/cron/daily`), `src/app/api/cron/daily/route.ts` (+ test), `README.md` deploy section, `next.config.ts` security headers (+ test)
- **Behaviour:** Neon project (free) → set `DATABASE_URL` (pooled), `INGEST_TOKEN`, `CRON_SECRET`, `PUBLIC_BASE_URL` in Vercel env; migrations run from CI on `main` (`db:migrate` step with the Neon URL secret) — never at build time on Vercel.
- **Unit tests:**
  - `cron daily route › 401 without CRON_SECRET; 200 with counts when authorized`.
  - `security headers › next.config headers() include CSP, X-Frame-Options DENY, nosniff, Referrer-Policy`.
- **Acceptance:** `curl -fsS https://<app>.vercel.app/api/health` returns `{"status":"ok","db":"ok",...}`.

### - [ ] T8.4 Self-host bundle — `Dockerfile` (multi-stage, `output: 'standalone'`), `docker-compose.yml` (db + app + worker `--loop`)
- **Acceptance:** `docker compose up -d --build && curl -fsS localhost:3000/api/health`

---

## M9 — End-to-end tests (3 h)

### - [ ] T9.1 Playwright setup and specs — `playwright.config.ts`, `e2e/global-setup.ts` (migrate + create admin `e2e@example.test`), `e2e/*.spec.ts`
- **Behaviour:** `webServer: npm run build && npm run start`; Chromium only; each spec resets tables via a test-only SQL truncate in `beforeEach` (helper in `e2e/db.ts`, never shipped in `src/`).
- **Specs (named tests):**
  - `public.spec › shows "All systems operational" with no incidents`.
  - `admin-auth.spec › rejects wrong password, logs in, logs out`.
  - `admin-auth.spec › /admin redirects to login when signed out`.
  - `incident-flow.spec › admin creates component, opens incident with Markdown, public page shows it, resolves it, history lists it`.
  - `ingest.spec › Alertmanager firing then resolved payload opens and closes an incident visible on /`.
  - `feeds.spec › /feed.atom contains the latest incident update`.
  - `a11y.spec › home page has no serious axe violations` (`@axe-core/playwright`).
- **Acceptance:** `docker compose up -d db && npm run test:e2e`

---

## M10 — Demo and README screenshots (2 h)

### - [ ] T10.1 Demo seed — `scripts/seed-demo.ts` (+ test)
- **Behaviour:** idempotent; creates 2 services, 5 components, monitors pointing at public endpoints (e.g. `https://example.com`), 90 days of synthetic `daily_uptime` rows with a few bad days, 3 resolved incidents and 1 open incident with Markdown updates. Refuses to run when `NODE_ENV=production` unless `--force`.
- **Unit tests:** `seedDemo › running twice leaves the same row counts`; `seedDemo › refuses in production without --force`.
- **Acceptance:** `npm test -- scripts && npm run seed:demo`

### - [ ] T10.2 Screenshots and README — `docs/screenshots/{status-light.png, incident.png, admin-dashboard.png, mobile.png}`, `e2e/screenshots.spec.ts` (tagged `@screenshots`, excluded from CI default), `README.md`
- **Behaviour:** screenshots taken from the seeded app with Playwright at 1280×800 and 390×844; README gets the screenshots, the live demo URL, real quick-start commands that were run, and the status line updated to reflect what is implemented. Only real output; no mock images.
- **Acceptance:** `npx playwright test --grep @screenshots` produces the 4 files; README renders them on GitHub.

---

## Stretch (after MVP; estimate each before starting)
- [ ] S1 TCP + keyword monitors (FR-S1) — ~4 h
- [ ] S2 Scheduled maintenance windows (FR-S2) — ~5 h
- [ ] S3 SVG status badges (FR-S4) — ~2 h
- [ ] S4 Response-time sparkline (FR-S5) — ~3 h
- [ ] S5 Email subscriptions with double opt-in (FR-S3) — ~6 h
- [ ] S6 Roles + audit log (FR-S6) — ~6 h
- [ ] S7 Branding settings + dark mode (FR-S8) — ~3 h

## Decisions needed
- Live demo domain: default `*.vercel.app`; a custom domain is optional and free only if already owned.
- Whether the public demo exposes a read-only "demo admin" login (recommended: no; use screenshots instead).
