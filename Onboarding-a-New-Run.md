# Onboarding a New Run

How a brand-new NBR run (e.g. Mourning Doves, MMER, Helkatz) gets added to the
app, end to end. This is the current reality as of the multi-run work. Since
#413 the identity/set-up steps have an admin UI on **All Runs**; since **#444
set-up is leaderless** — standing a run up no longer assigns a leader, and a
leader is added later via the per-run Roster tab. But
**the workout-library side is still largely raw SQL or a hand-edited script.**
The gaps listed at the bottom are what the onboarding-tooling epic is meant to close.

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
Create the group that *owns* — and now **scopes** — the run's workouts. In the admin
UI (#413) the group is reconciled at **set-up**, not at add: **+ Add run** on All
Runs (`addDirectoryRun`, `app/admin/actions.ts`) inserts a `status='unclaimed'` stub with
**no** `run_group` (an unclaimed stub has no library yet), and **👤 Set up →**
(`setUpRun`) reconciles the run to a `run_group` named after the run
(`resolveOrCreateRunGroup`) and flips `unclaimed → draft` — in **one click, with no
leader** (#444). So `runs.run_group_id` is NULL for an unclaimed stub and set from
set-up onward. Hand-SQL onboarding must create/reuse this row itself.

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
Since **#444, set-up and leader assignment are decoupled** — a `draft` run can sit
leaderless until a leader is recruited. Adding a leader happens later, three ways:
- **By email, in-app (#444, preferred).** From the per-run manage page
  `/admin/runs/[runId]` → **Roster tab**, an admin (or the owning leader) adds a leader
  by email (`addRunLeaderByEmail`). This is the primary path for the *first* leader too,
  now that set-up no longer assigns one.
- **By email, in-app (co-leaders).** An existing leader signs in, goes to
  `/run-config` → Rotation, and adds co-leaders by email (`addRunLeaderByEmail`).
- **Bulk, by SQL.** Insert `run_leaders` rows with `clerk_user_id = NULL` and
  backfill the IDs later (or let each leader self-link via the email flow).

The in-app paths share `assignLeaderByEmail` (`lib/runLeaders.ts`): it looks the email
up in Clerk, links `clerk_user_id`, and grants the Clerk leader role. **The email must
already have a Clerk account** — i.e. that person has signed in at least once. *(The "be
a runner first" step: they create an account by signing in, then you add them.)*

> **Go-live guard (#444).** A `draft` run with **zero active leaders cannot be published**
> — `setRunStatus(runId, 'live')` returns *"Add a leader before this run can go live."*
> and the manage page's **Publish run** button surfaces it. Attach a leader via the Roster
> tab first. Unpublishing (`live → draft`) is always allowed.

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

- **Adding a run via the admin UI (#413) creates an `unclaimed` stub with no
  `run_group`; the group is reconciled at set-up** (`setUpRun` →
  `resolveOrCreateRunGroup`, #444). Hand-SQL onboarding still has **no UI to create a
  `run_group` row directly** — raw SQL or a hand-edited script.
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
- `app/admin/actions.ts` — admin directory CRUD (#413): `addDirectoryRun`, `editDirectoryRun`, `removeDirectoryRun`, `setUpRun` (leaderless set-up, #444)
- `app/run-config/actions.ts` — `setRunStatus` (carries the #444 go-live guard), `addRunLeaderByEmail`, run-config mutations
- `components/RunEditorDrawer.tsx` — shared add/edit drawer; `components/AllRunsClient.tsx` + `lib/allRuns.ts` (`adminCardControls`, `canSetUp`) — the inline admin controls on All Runs
- `lib/runLeaders.ts` — `assignLeaderByEmail` (the Roster / run-config leader-add path; no longer called by set-up since #444)
- `app/actions.ts` — `requireAuth` (the global leader gate), `toggleRunFollow`
