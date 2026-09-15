# Onboarding a New Run

How a brand-new NBR run (e.g. Mourning Doves, MMER, Helkatz) gets added to the
app, end to end. This is the current reality as of the multi-run work — **most
of it is raw SQL or a hand-edited script, not UI.** The gaps listed at the
bottom are what the onboarding-tooling epic is meant to close.

> **Scope note:** this documents *how it works today*, so a future session (or a
> future tool) has an accurate map. If you've just built onboarding tooling and
> this page is now wrong, fix it in the same PR.

## The data model (what a run is made of)

A run is not one row — it's a small constellation of tables:

| Table | Role | Key columns |
|---|---|---|
| `run_groups` | Groups a run's *owned* workouts. **Dormant for library visibility since #347** (see callout below) | `id`, `name`, `venue`, `default_location` |
| `runs` | The run's identity + Heylo-post template | `id` (slug), `name`, `emoji`, `day_of_week`, `meeting_time`, `meeting_location`, `post_header`, `closing_notes`, `leader_intro`, `kind`, `workout_types`, `run_group_id`, `cycle_mode`, `cycle` |
| `workout_families` / `workout_variants` | The **shared** workout library | `category` **drives what a run sees**; `type`; `map_link` (route URL); `run_group_id` records ownership only (`NULL` = global) |
| `run_leaders` | Who leads, rotation order, availability | `run_id`, `name`, `sort_order`, `clerk_user_id`, `email`, `away_periods`, `active` |
| `runner_follows` | Which runners follow the run | `(clerk_user_id, run_id)` |
| `schedule` | Per-run dated entries | composite PK `(date, run_id)`; auto-generated |

Leadership is **run-scoped via `run_leaders.clerk_user_id`**, but the write-access
*gate* is **global**: a user can write only if their Clerk `publicMetadata.role`
is `'leader'` (enforced by `requireAuth()`). The `run_leaders` row is what ties
that leader to a specific run.

> **⚠️ Library visibility model (#347) — read this before loading a run's workouts.**
> The workout library is **one shared catalog**. `fetchWorkoutVariants` (`lib/db.ts`)
> returns *all* families/variants with **no `run_group_id` filter** — the `runId`
> param is informational only. What a given run sees is filtered **client-side by
> `category`** in `LibraryClient`/`ScheduleClient`, via kind→category:
> `Workout→Quality`, `Long→Long`, `Easy`/`Beginner-Friendly→Easy`, `Food→(none)`.
>
> **So to make a run's workouts appear in its picker, set each family's `category`
> to the run's kind-category. `run_group_id` has no effect on visibility** — it only
> records ownership (dormant since #347). Older docs/scripts that say "run_groups
> scope the library" describe the pre-#347 model and are wrong.

## The sequence

### 1. `run_groups` row
Create the group that *owns* the run's workouts. SQL only — no UI. (Ownership
bookkeeping only; it does **not** scope library visibility — see the #347 callout.)

### 2. `runs` row
The run's identity and its Heylo-post template (`post_header`, `leader_intro`,
`closing_notes`, `warmup_description`). **Set `kind`** — that (via kind→category)
is what makes the right workouts show in this run's picker. Also set
`workout_types` + `cycle_mode` / `cycle` if the run uses type cadence. You *may*
set `run_group_id` for ownership, but it has no effect on what the library shows.

### 3. Workout library
`workout_families` + `workout_variants` with **`category` set to the run's
kind-category** — that (not `run_group_id`) is what makes them visible in the
run's picker. Route-based runs (Long/Easy) also need **`map_link`** (the route
URL) on each family and `dist_time` on each variant, so the card renders
"distance + View route ↗".

> **Steps 1–3 are partly automated by `scripts/import-run.ts`** — edit its
> `RUN_CONFIG` constant and run it once against **production**
> (`DATABASE_URL=<prod> npx tsx scripts/import-run.ts`). It's idempotent and
> host-guarded against the staging E2E DB. **But it's incomplete against the
> current schema** — see Gaps below. What it does *not* do, you still do by hand.

### 4. `run_leaders` roster
Two ways:
- **By email, in-app (preferred).** The primary leader signs in, goes to
  `/run-config` → Rotation, and adds co-leaders by email. `addRunLeaderByEmail`
  looks the email up in Clerk and links `clerk_user_id`. **The email must
  already have a Clerk account** — i.e. that person has signed in at least once.
  *(This is the "be a runner first" step: they create an account by signing in,
  then you add them.)*
- **Bulk, by SQL.** Insert `run_leaders` rows with `clerk_user_id = NULL` and
  backfill the IDs later (or let each leader self-link via the email flow).

### 5. `schedule` — automatic
`generateScheduleHorizon()` fills ~24 weeks on the first leader visit, assigning
leaders in `sort_order` rotation and respecting `away_periods`. Idempotent; no
action needed.

### 6. Clerk `publicMetadata.role = 'leader'` — manual
Set this in the Clerk dashboard for each leader. **This is the only thing that
grants write access.** No automation — Claude does not have Clerk Backend API
access in-session.

## Gaps (what has no tooling today)

These are why onboarding is slow and error-prone, and what the tooling epic targets:

- **No UI to create a `run_group` or `runs` row.** Raw SQL or a hand-edited script.
- **`import-run.ts` is stale against the schema.** It seeds **no `run_leaders`**,
  never sets `kind`, `workout_types`, `leader_intro`, or `cycle`, and **doesn't set
  `map_link`** on families — so route-based runs (Long/Easy) import with no route
  link. It also leaves `runs.run_group_id` NULL, which is now harmless (run_group
  doesn't affect visibility post-#347), but the missing `kind`/`map_link` do matter.
  Those must be patched in by hand after running it. (For a one-off bespoke load,
  `scripts/load-mourning-doves.ts` is a worked example that sets `category` +
  `map_link` + `dist_time` correctly.)
- **No bulk roster import UI.** Seeding multiple leaders at once is SQL.
- **Clerk role assignment is fully manual** and easy to forget — the symptom is a
  leader who can read everything but gets `Unauthorized` on every write.
- **Direct SQL writes don't invalidate the app cache.** After any raw-SQL
  onboarding, stale data can serve for up to ~5 min unless you hit the
  cache-revalidation path (`/api/e2e-revalidate` exists for exactly this).

## Key files

- `scripts/import-run.ts` — partial onboarding automation (prod only)
- `scripts/migrate.sql` — schema DDL; shows how TigerWolves was first seeded
- `lib/db.ts` — `getLeaderRun`, `generateScheduleHorizon`, `getFollowedRunIds`
- `app/run-config/actions.ts` — `addRunLeaderByEmail`, run-config mutations
- `app/actions.ts` — `requireAuth` (the global leader gate), `toggleRunFollow`
