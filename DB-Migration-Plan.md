# DB Migration Plan

Strategy for migrating TigerWolves from Google Sheets to Neon Postgres.

**Status:** Planned — tracked in Epic #82. Grooming session pending before any `ready-to-build` labels are applied.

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

## Target schema (draft)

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

---

## Migration phases

### Phase 1 — Pre-migration cleanup (in Sheets)
Targeted normalization before migration to answer schema design questions:
- Canonical field names
- Abbreviations → enum values (e.g. "LT" → "Lactate Threshold")
- Identify workouts that should be merged as variation families
- Fill missing `hasTurnaround` flags where possible

### Phase 2 — Provision and seed (#83, #84)
- Provision Vercel Postgres (Neon) and define schema with Prisma (#83)
- Write ETL seed script that imports from Sheets into Postgres (#84)
- Seed script doubles as the final cleanup layer — remaining normalization happens here

### Phase 3 — Migrate reads (#85)
- Replace Apps Script `doGet()` calls in `lib/sheets.ts` with Prisma queries
- Both data sources run in parallel during transition; verify parity

### Phase 4 — Migrate writes and cut over (#86)
- Replace Apps Script `doPost()` calls in `app/actions.ts` with Prisma mutations
- Remove `lib/sheets.ts` and `scripts/apps-script.gs` once cut over is verified
- Sheets becomes a read-only backup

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
