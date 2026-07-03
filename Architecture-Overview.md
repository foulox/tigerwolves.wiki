# Architecture Overview

TigerWolves is a mobile-first Next.js web app serving the TigerWolves Tuesday run group, part of North Brooklyn Runners (NBR). The long-term goal is to expand to all NBR run groups.

---

## Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Styling | Tailwind CSS v4 |
| Auth | Clerk v7 (`@clerk/nextjs`) — separate Development/Production instances |
| Hosting | Vercel (free tier, auto-deploys from `main`) |
| Database | Neon Postgres, queried directly via `@neondatabase/serverless` (raw SQL, no ORM) |
| Legacy data source | Google Sheets via Apps Script — no longer in the live read/write path as of #85 (2026-07-03); pending full removal in #86 |
| Unit tests | Vitest (`npm run test:unit`) |
| E2E tests | Playwright (`npm run test:e2e`) |

---

## Data flow

```
Neon Postgres (workouts, schedule, races, run_leaders tables)
        ↓
  lib/db.ts  (raw SQL queries via @neondatabase/serverless)
        ↓
  lib/sheets.ts  fetchData()  — unstable_cache wrapper, tag: 'tigerwolves-data', revalidate: 300s
        ↓
  Server Components  (fetch at request time)
        ↓
  Client Components  (props passed down, no direct fetching)

Writes: app/actions.ts → requireAuth() → lib/db.ts mutation → updateTag('tigerwolves-data') + revalidatePath
```

**Migrated from Google Sheets (#85, 2026-07-03):** the app used to read/write via a Google Apps Script JSON endpoint across two spreadsheets. That path is fully replaced — see [DB Migration Plan](DB-Migration-Plan) for the migration history and [ADR-003 amendment](Architecture-Decisions#adr-003-amendment-2026-07-03--prisma-was-never-adopted) for why the actual implementation (raw SQL) differs from what was originally planned (Prisma, a fully normalized schema).

---

## Key files

| File | Purpose |
|------|---------|
| `lib/db.ts` | Raw SQL queries/mutations against Neon (`@neondatabase/serverless`); row-to-type mapping |
| `lib/sheets.ts` | Thin `unstable_cache` wrapper around `lib/db.ts`'s reads — name is legacy, kept so page imports didn't need to change during the migration |
| `lib/data.ts` | TypeScript types, constants (`RUN_LEADERS`, workout categories) |
| `lib/postBuilder.ts` | Pure functions: `buildPost`, `computeTurnaround`, interval parsers |
| `lib/workoutForm.ts` | Shared UI constants for add/edit forms |
| `app/actions.ts` | Server actions — `requireAuth()` guard + `lib/db.ts` mutations + `updateTag`/`revalidatePath` |
| `scripts/migrate.sql` | Neon schema definition |
| `scripts/seed.ts` | One-time ETL from Google Sheets into Neon; owns the Sheets-column mapping functions (`mapWorkout` etc.) now that `lib/sheets.ts` no longer needs them |
| `scripts/apps-script.gs` | Legacy Apps Script source — no longer called by the live app; pending removal in #86 |
| `proxy.ts` | Clerk middleware (renamed from `middleware.ts` to avoid Next.js 16 warning); hardcodes `signInUrl: '/sign-in'` (see ADR-005) |

---

## Auth model

- **Visitors** — read-only access to Schedule, Library, Races. No sign-in required.
- **Leaders** — sign in via `/sign-in` (custom in-app page, not Clerk's Account Portal — see ADR-005). Plan tab appears after sign-in.
- Server components call `auth()` from `@clerk/nextjs/server`, pass `isLeader={!!userId}` down as props.
- All write actions in `app/actions.ts` go through a shared `requireAuth()` helper that throws `Unauthorized` if no `userId`.
- Clerk keys in `.env.local` (not committed) and Vercel environment variables.

**Important:** `isLeader` is literally `!!userId` — there is no independent role or allowlist check anywhere in the code. Anyone with a valid session is treated as a leader with full write access. This is only safe because the **Production Clerk instance has Restricted mode enabled** (Configure → Protect → Restrictions) — self sign-up is disabled, so a session can only exist for someone Lou explicitly invited. **Restricted mode must stay on** for this security model to hold; if it's ever turned off, self-registered strangers would get full write access with no code-level gate to stop them. Worth hardening with a real role check if/when the app opens up to public participant accounts (see Release 2 in the [Release Roadmap](Release-Roadmap)).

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

- `fetchData()` is wrapped in `unstable_cache` with a `tigerwolves-data` tag and `revalidate: 300` (5-minute natural expiry)
- On-demand revalidation after every write action uses **`updateTag('tigerwolves-data')`**, not `revalidateTag` — Next.js 16 requires `revalidateTag` to take a second cache-life-profile argument, while `updateTag` is the single-argument primitive specifically meant for "read-your-own-writes" inside a Server Action, which is what every write action here is
- `revalidatePath('/', 'layout')` also fires alongside `updateTag`, to bust the Next.js route cache in addition to the tagged data cache entry
- Getting this wrong (e.g. tagging the cache but never calling anything to invalidate it) was a real bug found in #85's `/review` pass — writes appeared to succeed but the UI kept showing stale data for up to 5 minutes

---

## Multi-run future

Currently everything is hardcoded to TigerWolves (location, leaders, Heylo template). Release 3 introduces a `RunSeries` entity that makes all of this configurable per run group. See [Release Roadmap](Release-Roadmap) and [ADR-001](Architecture-Decisions).
