# Local Setup

How to get TigerWolves running on your machine.

---

## Prerequisites

- Node.js 18+
- A GitHub account with access to `foulox/tigerwolves`
- A Neon Postgres connection string (ask Lou for the dev `DATABASE_URL`, or provision your own free Neon project and run `scripts/migrate.sql` + `scripts/seed.ts`)
- A Clerk account (or use the existing dev instance keys — ask Lou)
- Access to the TigerWolves Google Sheet is no longer required for local dev as of the #85 DB migration (2026-07-03) — only relevant if working on the legacy Apps Script path pending removal in #86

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

# Legacy — SHEETS_URL is only needed if working on the Apps Script path pending removal in #86;
# no longer required for the app's normal read/write path since the #85 DB migration
SHEETS_URL=https://script.google.com/macros/s/.../exec

# Clerk (dev instance keys — get from Lou or create your own at clerk.com)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

> **Note:** `NEXT_PUBLIC_CLERK_SIGN_IN_URL`/`SIGN_UP_URL` are **not** needed — `signInUrl` is hardcoded in `proxy.ts` (see [ADR-005](Architecture-Decisions#adr-005--clerk-signinurl-belongs-in-proxyts-not-env-vars-2026-07-03)). `DATABASE_URL` is required — `lib/db.ts` throws at import time if it's missing.

---

## Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The Schedule, Library, and Races tabs work without signing in. Sign in with a Clerk test user to access the Plan tab.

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

Schema lives in `scripts/migrate.sql`. Run it against your Neon branch after any change, then re-run `scripts/seed.ts` if you need fresh data.

## Updating the Apps Script (legacy, pending removal in #86)

The Apps Script source lives in `scripts/apps-script.gs`. It's no longer called by the live app — only relevant if you're actively working on #86. To deploy a change:

1. Edit `scripts/apps-script.gs` locally
2. Open the Apps Script editor at [script.google.com](https://script.google.com), find the TigerWolves project
3. Paste the updated source
4. Deploy → Manage deployments → New version

The `SHEETS_URL` does not change between versions.
