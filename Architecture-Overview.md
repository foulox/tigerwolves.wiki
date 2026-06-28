# Architecture Overview

TigerWolves is a mobile-first Next.js web app serving the TigerWolves Tuesday run group, part of North Brooklyn Runners (NBR). The long-term goal is to expand to all NBR run groups.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Styling | Tailwind CSS v4 |
| Auth | Clerk v7 (`@clerk/nextjs`) |
| Hosting | Vercel (free tier, auto-deploys from `main`) |
| Data | Google Sheets via Google Apps Script JSON endpoint |
| Write-back | Apps Script `doPost()` |
| Unit tests | Vitest (`npm run test:unit`) |
| E2E tests | Playwright (`npm run test:e2e`) |

---

## Data flow

```
Google Sheets (Schedule + Workout Library)
        ↓
  Apps Script doGet()  ←→  doPost() (writes)
        ↓
  lib/sheets.ts  (fetch + normalize)
        ↓
  Server Components  (fetch at request time, revalidate: 300s)
        ↓
  Client Components  (props passed down, no direct fetching)
```

**Two spreadsheets:**
- **TigerWolves Schedule sheet** — `Schedule` tab (dates, leaders, workout types), `Races` tab. Contains the Apps Script.
- **Workout Library sheet** (standalone, shared across run groups) — all workout data. Accessed by the Apps Script via `SpreadsheetApp.openById()`.

---

## Key files

| File | Purpose |
|------|---------|
| `lib/sheets.ts` | Fetches from Apps Script, normalizes into typed objects |
| `lib/data.ts` | TypeScript types, constants (`RUN_LEADERS`, workout categories) |
| `lib/postBuilder.ts` | Pure functions: `buildPost`, `computeTurnaround`, interval parsers |
| `lib/workoutForm.ts` | Shared UI constants for add/edit forms |
| `app/actions.ts` | Server actions — all Sheets POSTs go through `sheetsPost()` |
| `scripts/apps-script.gs` | Full Apps Script source — keep in sync with deployed version |
| `proxy.ts` | Clerk middleware (renamed from `middleware.ts` to avoid Next.js 16 warning) |

---

## Auth model

- **Visitors** — read-only access to Schedule, Library, Races. No sign-in required.
- **Leaders** — sign in via `/sign-in` (Clerk-hosted UI). Plan tab appears after sign-in.
- Server components call `auth()` from `@clerk/nextjs/server`, pass `isLeader={!!userId}` down as props.
- All write actions in `app/actions.ts` check `auth()` first and throw `Unauthorized` if no `userId`.
- Clerk keys in `.env.local` (not committed) and Vercel environment variables.

---

## Workout type rotation

The schedule suggests a workout type by week-of-month:

| Week | Type |
|------|------|
| 1st | Hills |
| 2nd | Broken Tempo |
| 3rd | Progression |
| 4th | Ladder or Superset |
| 5th | Straight Tempo or Threshold |

---

## Heylo post generation

`buildPost` in `lib/postBuilder.ts` assembles the post from a `ScheduleEntry` and one or two `Workout` objects:

- Location block is TigerWolves-specific (Da Bins, Kent Ave Speedway, Marsha P. Johnson) — will become per-run-series config in Release 3
- Turnaround point: uses `turnaroundDistance` from the workout record; `computeTurnaround` parses interval instructions to auto-calculate it when not set
- Two-variation posts: sorted by `progression` field, rendered as Standard/Longer sections

---

## Caching

- Server components use `next: { revalidate: 300 }` — data refreshes every 5 minutes
- On-demand revalidation (`revalidatePath`) fires after every write action to keep the UI consistent

---

## Multi-run future

Currently everything is hardcoded to TigerWolves (location, leaders, Heylo template). Release 3 introduces a `RunSeries` entity that makes all of this configurable per run group. See [Release Roadmap](Release-Roadmap) and [ADR-001](Architecture-Decisions).
