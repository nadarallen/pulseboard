# AGENTS.md — instructions for coding agents

pulseboard is an open-source status page and incident tracker: Next.js (App Router, TypeScript, Tailwind),
PostgreSQL via Drizzle ORM, a scheduled Node worker for uptime checks, Vitest and Playwright.

## Read first, in this order
1. `docs/plans/IMPLEMENTATION_PLAN.md`: the ordered milestones, tasks and checklist. **This is your work queue.**
2. `docs/ARCHITECTURE.md`: components, contracts, data model, security model and directory layout.
3. `docs/REQUIREMENTS.md`: requirement IDs (FR-xx, NFR-xx) that tasks refer to.
4. `docs/decisions/`: accepted decisions. Don't contradict them without writing a new ADR.

## How to work
- Work **milestone by milestone, task by task, in order**. Don't start a milestone before the previous one is done.
- Every change comes with **unit tests**. Implement the named tests listed for the task; add more if useful.
- Before ticking a task's checkbox, run its **acceptance command** and the global checks below; all must pass.
- Tick the checkbox in `docs/plans/IMPLEMENTATION_PLAN.md` in the same commit as the work.
- If a task needs a different contract (type, endpoint, table), update `docs/ARCHITECTURE.md` in the same commit and
  explain why in the commit message. Don't silently diverge from the docs.
- Keep commits small: one task per commit, Conventional Commits style (`feat:`, `fix:`, `test:`, `docs:`, `chore:`).

## Commands
- Setup: `npm ci` (Node 24 LTS, see `.nvmrc`)
- Local database: `docker compose up -d db && npm run db:migrate`
- Dev server: `npm run dev`
- Unit tests: `npm test` · coverage: `npm run test:cov`
- E2E tests: `npm run test:e2e` (needs a disposable Postgres in `DATABASE_URL`)
- Worker (one pass): `npm run worker` · loop: `npm run worker -- --loop`
- Global checks before every commit: `npm run lint && npm run typecheck && npm test`

## Code rules
- TypeScript `strict`; no `any` without a justifying comment.
- Layering: UI/route handlers → `src/lib/services` → `src/lib/domain` (pure) + `src/lib/db/repositories`.
  Domain code never imports the database, Next.js or network code.
- Validate every external input with Zod at the boundary.
- Inject time (`now: Date`) instead of reading the clock inside domain code.
- Outbound HTTP (monitors, webhooks) goes through `safeFetch` only.
- Use the `logger`, not `console.log`, in `src/`.

## Hard limits
- **No secrets** in the repo, tests, fixtures or logs. Configuration comes from environment variables; document
  new ones in `.env.example` with placeholder values only.
- **No personal data or machine-specific paths** (home directories, usernames, emails) anywhere in the repo.
- **Free tiers only:** no paid service, no dependency or service that requires a credit card. Only free and
  open-source dependencies with permissive licenses (MIT, Apache-2.0, BSD, ISC).
- Don't weaken security controls listed in `docs/ARCHITECTURE.md` §6 to make a test pass.
- Don't put fake output, invented benchmarks or mock screenshots in the README.
