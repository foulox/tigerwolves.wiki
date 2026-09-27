# DB Migration Plan

> **⚠️ ARCHIVED — historical reference only.** This was a one-time plan to migrate TigerWolves off Google Sheets to Neon Postgres; all phases (1–4) shipped, including the full Apps Script / `SHEETS_URL` / `doPost()` removal — there is no Sheets code left in the app. For the current data model see [[Architecture-Overview]] and `scripts/migrate*.sql`. The body below is preserved unchanged as a record of the migration, not as current documentation.

Strategy for migrating TigerWolves from Google Sheets to Neon Postgres.

**Status:** Shipped (2026-07-03) — #83, #84, #85 complete, tracked in Epic #82. #86 (remove Sheets dependency entirely) is next, now unblocked.

**Implementation deviated from this plan in one significant way:** reads and writes use raw `@neondatabase/serverless` tagged-template SQL (`lib/db.ts`), not Prisma. Prisma was the original plan (see ADR-003) but wasn't actually adopted — the lighter-weight direct-SQL approach was used instead. The schema below and the phase breakdown are otherwise accurate to what shipped. See [ADR-003 amendment](Architecture-Decisions#adr-003-amendment) for why.

---

## Infrastructure decisions

**Database: Neon (directly, not via Vercel integration)**
We'll use [Neon](https://neon.tech) directly rather than through Vercel's database integration. Same underlying database, simpler billing, and avoids lock-in to Vercel's abstraction layer.

Neon free tier limits: 1 project, 0.5 GB storage, 10 compute hours/month. Expected to be sufficient for a run club app at 30 users. Monitor usage after launch — upgrade if needed.

**Auth: Clerk**
Currently on the free tier. One known upgrade trigger: E2E tests (Playwright) need to authenticate as a real leader. Clerk's free tier may require upgrading to support test users or MFA bypass in test environments — verify before running authenticated E2E tests at scale.

---

## Why migrate

Google Sheets works at 8 users and ~100 workouts. It breaks down at scale:

- No relational queries — filtering and joins happen in JavaScript after fetching everything
- No transactions — concurrent writes can corrupt data
- Apps Script is a deployment bottleneck — every schema change requires manual copy-paste into the editor
- No audit trail — no way to see who changed what or roll back
- Features like reactions, participant history, and multi-run config require a real database

The target user count (~30 runners) is the right time to migrate — before it becomes painful, not after.

---

## Target schema (draft) — superseded, see "Schema as shipped" below

```
RunSeries      id, name, day_of_week, location, heylo_template, created_at
Leader         id, run_series_id, clerk_user_id, name, active, sort_order
ScheduleEntry  id, run_series_id, date, workout_type, leader_id, workout_id, override_type
Workout        id, name, sport, category, type, reason, instructions, dist_time,
               lap_structure, energy_system, hr_zone, rpe, coaching_notes, map_link,
               has_turnaround, turnaround_distance, author, created_at
WorkoutVariation  id, workout_id, variation_text, progression
Race           id, run_series_id, date, name, distance, location
```

Schema is designed around clean, normalized data — not a 1:1 mirror of the Sheets structure.

## Schema as shipped (2026-07-03)

**Important divergence:** the normalized schema above was never built. What actually shipped (`scripts/migrate.sql`) is much closer to the original Sheets shape:

```
workouts       id, name, sport, category, type, reason, instructions, dist_time,
               lap_structure, energy_system, hr_zone, rpe, last_ran, coaching_notes,
               map_link, variation TEXT, progression INT, author, race_types TEXT[],
               training_phases TEXT[], has_turnaround, turnaround_distance,
               UNIQUE(name, variation)
schedule       date (PK), workout_type, leader, workout_name TEXT
races          date, name, distance, location, PK(date, name)
run_leaders    id, run_id TEXT, name, sort_order, active, UNIQUE(run_id, name)
```

There is **no `RunSeries` table, no `WorkoutVariation` table, and no foreign keys** — `schedule.workout_name` and `workouts.variation` are plain text fields, the same denormalized shape as the Sheets version. `run_leaders.run_id` is a bare string (`'tigerwolves'`) rather than a foreign key to a `RunSeries` row.

**Why this matters for the roadmap:** Release 3 ("Run Series Foundation," Epic #102) explicitly depends on the DB Sprint providing a real `RunSeries` entity. It doesn't exist yet — Release 3 will need its own schema migration before that work can start, not just app-layer changes on top of what #85 shipped. Update Release 3's dependency note accordingly when grooming it.

---

## Migration phases

### Phase 1 — Pre-migration cleanup (in Sheets)
Targeted normalization before migration to answer schema design questions:
- Canonical field names
- Abbreviations → enum values (e.g. "LT" → "Lactate Threshold")
- Identify workouts that should be merged as variation families
- Fill missing `hasTurnaround` flags where possible

### Phase 2 — Provision and seed (#83, #84) ✓ done
- Provision Neon and define schema directly with raw SQL (`scripts/migrate.sql`) — not Prisma, see schema-as-shipped note above (#83)
- Write ETL seed script that imports from Sheets into Postgres (#84)
- Seed script doubles as the final cleanup layer — remaining normalization happens here

### Phase 3 — Migrate reads (#85) ✓ done
- Replaced Apps Script `doGet()` calls with `lib/db.ts` queries (`@neondatabase/serverless`, raw SQL) — not Prisma
- `lib/sheets.ts` now just wraps `lib/db.ts`'s reads in `unstable_cache`; the old Sheets-column mapping functions were relocated to `scripts/seed.ts`, their only remaining consumer
- A `/review` pass on the PR found and fixed 6 real bugs before merge: a hand-rolled DB transaction that wasn't actually atomic (Neon's HTTP driver doesn't support session-based transactions via bare `BEGIN`/`COMMIT`), a cache-tag gap that meant writes didn't invalidate cached reads, a dropped error-handling fallback, and duplicated auth-check logic

### Phase 4 — Migrate writes and cut over (#86) — next, unblocked
- Replace remaining Apps Script `doPost()` references and `SHEETS_URL` env var
- Remove `scripts/apps-script.gs` once cut over is verified
- Sheets becomes a read-only backup, or removed entirely if no longer needed

---

## Data quality decisions

- **Variation model:** One `Workout` record per base workout; variations stored in `WorkoutVariation` with a `progression` integer (1 = Standard, 2 = Longer, etc.)
- **Library ownership:** Shared library with `run_series_id` as owner; workouts can be "adopted" by other run series (browse toggle on the library page)
- **Turnaround:** `has_turnaround` flag stays on the workout; plan-time confirmation flow (#146) will eventually supersede it

---

## Related issues

| Issue | Description |
|-------|-------------|
| #83 | Provision Vercel Postgres (Neon) and define schema |
| #84 | Seed DB from Google Sheets (one-time migration) |
| #85 | Replace Apps Script endpoints with DB queries |
| #86 | Remove Google Sheets / Apps Script dependencies |
| #146 | Plan-time turnaround prompt — save to schedule entry |

See also [ADR-001](Architecture-Decisions#adr-001--database-migration-strategy-2026-06-20).
