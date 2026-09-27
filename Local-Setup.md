# Local Setup

How to set up TigerWolves locally. Note up front: the **dev server itself doesn't run locally** (see [Run the app](#run-the-app) — secrets aren't provisioned for Development, by design). This setup is what you need for the **e2e suite and the maintenance scripts** (migrations, seeding); day-to-day change testing happens on per-PR Vercel Preview URLs.

---

## Prerequisites

- Node.js 18+
- A GitHub account with access to `foulox/tigerwolves`
- A Neon Postgres connection string (ask Lou for the dev `DATABASE_URL`, or provision your own free Neon project and run `scripts/migrate.sql` against it — this gives you the schema, not sample data; there is no working local-seed script, see below)
- A Clerk account (or use the existing dev instance keys — ask Lou)

---

## Clone and install

```bash
git clone git@github.com:foulox/tigerwolves.git
cd tigerwolves
npm install
```

---

## Environment variables

Create `.env.local` in the project root:

```bash
# Neon Postgres connection string (get from Lou, or provision your own free Neon project)
DATABASE_URL=postgresql://...

# Clerk (dev instance keys — get from Lou or create your own at clerk.com)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Anthropic API key — powers AI-assisted workout metadata (app/api/workout/infer). Use your own key, not Lou's.
ANTHROPIC_API_KEY=sk-ant-...
```

> **Note:** `NEXT_PUBLIC_CLERK_SIGN_IN_URL`/`SIGN_UP_URL` are **not** needed — `signInUrl` is hardcoded in `proxy.ts` (see [ADR-005](Architecture-Decisions#adr-005--clerk-signinurl-belongs-in-proxyts-not-env-vars-2026-07-03)). `DATABASE_URL` is required — `lib/db.ts` throws at import time if it's missing. `ANTHROPIC_API_KEY` is only required for the "add workout" form's AI-assist button — the rest of the app works without it.

---

## Run the app

**Local `next dev`/`next build` don't work in this project — by design.** `DATABASE_URL` and the other secrets were only ever provisioned in Vercel for Preview and Production, never Development, so `npm run dev` can't reach a database (`lib/db.ts` throws at import if `DATABASE_URL` is missing). This is a deliberate choice, not a bug: testing happens against **Vercel Preview URLs**, one auto-generated per PR, plus the e2e suite (below) — not local dev.

To see your change running, open a PR and use its Preview URL. On the deployed app, the All Runs, Library, and Races tabs (and any run's Group Run page) work without signing in; sign in with a Clerk leader account to reach the leader-only Schedule tab.

---

## Run tests

```bash
# Unit tests (Vitest — pure logic in lib/)
npm run test:unit

# E2E tests (Playwright — auto-spawns its own server)
npm run test:e2e
```

Unit tests run against `__tests__/` only and have no external dependencies.

E2E tests are the one thing that runs locally despite the missing Development secrets: `npm run test:e2e` reads its own `.env.test` (the **test-data** Neon branch `DATABASE_URL` + Clerk test creds — see `.env.test.example`), not `.env.local`. Playwright's `webServer` config auto-spawns the server for you (`npm run dev` locally, `npm run build && npm run start` in CI) — no manual server start. See `playwright.config.ts` for configuration.

---

## Updating the database schema

Schema lives in `scripts/migrate.sql`. Run it against your Neon branch after any change. There is no working script for seeding sample data on a personal branch — `scripts/seed.ts` (the original one-time Google Sheets ETL) was deleted in #278; it had been permanently inert since #86 removed `SHEETS_URL`, and `scripts/seed-e2e.ts` refuses to run against anything but the shared **test-data** Neon branch (renamed from `staging` in #429). Ask Lou for the dev `DATABASE_URL` if you need real data to work against.
