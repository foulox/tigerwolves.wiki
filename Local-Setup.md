# Local Setup

How to get TigerWolves running on your machine.

---

## Prerequisites

- Node.js 18+
- A GitHub account with access to `foulox/tigerwolves`
- Access to the TigerWolves Google Sheet (ask Lou)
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
# Apps Script endpoint (get from Lou — points to the dev/prod sheet)
SHEETS_URL=https://script.google.com/macros/s/.../exec

# Clerk (dev instance keys — get from Lou or create your own at clerk.com)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
```

> **Note:** `SHEETS_URL` points to the live Apps Script deployment. There is currently no separate dev sheet — reads are safe, but be careful with write operations locally.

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

## Updating the Apps Script

The Apps Script source lives in `scripts/apps-script.gs`. To deploy a change:

1. Edit `scripts/apps-script.gs` locally
2. Open the Apps Script editor at [script.google.com](https://script.google.com), find the TigerWolves project
3. Paste the updated source
4. Deploy → Manage deployments → New version

The `SHEETS_URL` does not change between versions.
