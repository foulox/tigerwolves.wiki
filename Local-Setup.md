# Local Setup

How to get TigerWolves running on your machine.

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

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The All Runs, Library, and Races tabs (and any run's Group Run page) work without signing in. Sign in with a Clerk test user to access the leader-only Schedule tab.

---

## Run tests

```bash
# Unit tests (Vitest — pure logic in lib/)
npm run test:unit

# E2E tests (Playwright — requires the app to be running)
npm run test:e2e
```

Unit tests run against `__tests__/` only and have no external dependencies.

E2E tests require a running local server (`npm run dev`) and test against it. See `playwright.config.ts` for configuration.

---

## Updating the database schema

Schema lives in `scripts/migrate.sql`. Run it against your Neon branch after any change. There is no working script for seeding sample data on a personal branch — `scripts/seed.ts` (the original one-time Google Sheets ETL) was deleted in #278; it had been permanently inert since #86 removed `SHEETS_URL`, and `scripts/seed-e2e.ts` refuses to run against anything but the shared staging Neon branch. Ask Lou for the dev `DATABASE_URL` if you need real data to work against.
