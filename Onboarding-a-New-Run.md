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
| `run_groups` | Groups a run's *owned* workouts. **Scopes each run's library since #401** (see callout below) | `id`, `name`, `venue`, `default_location` |
| `runs` | The run's identity + Heylo-post template | `id` (slug), `name`, `emoji`, `day_of_week`, `meeting_time`, `meeting_location`, `post_header`, `closing_notes`, `leader_intro`, `kind`, `workout_types`, `run_group_id`, `cycle_mode`, `cycle` |
| `workout_families` / `workout_variants` | The workout library (per-run pools + a full-catalog "All runs" view) | `run_group_id` **drives what a run sees**; `category`/`type` are within-library filters; `map_link` (route URL) |
| `run_leaders` | Who leads, rotation order, availability | `run_id`, `name`, `sort_order`, `clerk_user_id`, `email`, `away_periods`, `active` |
| `runner_follows` | Which runners follow the run | `(clerk_user_id, run_id)` |
| `schedule` | Per-run dated entries | composite PK `(date, run_id)`; auto-generated |

Leadership is **run-scoped via `run_leaders.clerk_user_id`**, but the write-access
*gate* is **global**: a user can write only if their Clerk `publicMetadata.role`
is `'leader'` (enforced by `requireAuth()`). The `run_leaders` row is what ties
that leader to a specific run.

> **⚠️ Library visibility model (#401) — read this before loading a run's workouts.**
> Each run has its **own** library, scoped by `run_group_id`. `fetchWorkoutVariants(runId)`
> (`lib/db.ts`) filters to the run's group; called with **no arg** it returns the full
> shared catalog. The Library's **"Your run"** tab filters by `run_group_id`; **"All runs"**
> is the escape hatch that browses everything. The Schedule picker defaults to the run's
> own library but, since #405, has its **own "All runs" toggle** — a one-time cross-run
> *borrow* (schedule another run's workout for a single week without adopting it; no
> `run_workouts` row, so it never joins the library or rotation). A run with **no** reconciled group (legacy
> `run_group_id IS NULL`) falls back to the full catalog so its library is never empty.
>
> **So to make a run's workouts appear in its picker, set each family's `run_group_id`
> to the run's group.** `category`/`type` are secondary filters *within* a run's own pool,
> not what scopes it. History: #272–#318 built `run_group_id` as the ownership FK; #347
> made it dormant (shared catalog filtered client-side by `category`); **#401 reactivated
> it as the per-run library scope** and backfilled every existing family to the TigerWolves
> group. Docs/scripts that say "the library is one shared catalog filtered by category"
> describe the retired #347 model and are wrong.

## The sequence

### 1. `run_groups` row
Create the group that *owns* — and now **scopes** — the run's workouts. The admin
**Create run** flow (`createRun`, `app/admin/actions.ts`) does this automatically:
it reconciles the new run to a `run_group` named after the run (`resolveOrCreateRunGroup`),
so `runs.run_group_id` is never NULL for app-created runs. Hand-SQL onboarding must
create/reuse this row itself.

### 2. `runs` row
The run's identity and its Heylo-post template (`post_header`, `leader_intro`,
`closing_notes`, `warmup_description`). **Set `run_group_id`** — that is what scopes
the run's library (its "Your run" view + Schedule picker). Also set `kind` (drives
post/library shape and the type-filter chips), `workout_types`, and `cycle_mode` /
`cycle` if the run uses type cadence.

### 3. Workout library
`workout_families` + `workout_variants` with **`run_group_id` set to the run's group**
— that (not `category`) is what makes them visible in the run's "Your run" library and
Schedule picker. `category`/`type` still classify each workout and drive the in-library
filters. Route-based runs (Long/Easy) also need **`map_link`** (the route URL) on each
family and `dist_time` on each variant, so the card renders "distance + View route ↗".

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

- **Creating a run via the admin UI now reconciles a `run_group` automatically**
  (`createRun` → `resolveOrCreateRunGroup`, #401). Hand-SQL onboarding still has **no
  UI to create a `run_group` row directly** — raw SQL or a hand-edited script.
- **`import-run.ts` is stale against the schema.** It seeds **no `run_leaders`**,
  never sets `kind`, `workout_types`, `leader_intro`, or `cycle`, and **doesn't set
  `map_link`** on families — so route-based runs (Long/Easy) import with no route
  link. Post-#401 it must also set `runs.run_group_id` **and** each family's
  `run_group_id` to that group — otherwise the run's workouts won't appear in its
  own "Your run" library or Schedule picker (a NULL-owned family now shows only in
  the Library's "All runs" tab). Those must be patched in by hand after running it.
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
