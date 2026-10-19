# Architecture Overview

TigerWolves is a mobile-first Next.js web app serving the TigerWolves Tuesday run group, part of North Brooklyn Runners (NBR). The long-term goal is to expand to all NBR run groups.

If you're a developer joining the project, read this page top to bottom first — it's meant to get you from zero to "I understand what's built and why" in one sitting. Then see [Local Setup](Local-Setup) to actually run it, [Contributing](Contributing) for the branching/PR workflow, and [Architecture Decisions](Architecture-Decisions) for the reasoning behind specific non-obvious choices (each referenced inline below as ADR-00N).

---

## Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Styling | Tailwind CSS v4 |
| Auth | Clerk v7 (`@clerk/nextjs`) — separate Development/Production instances |
| Hosting | Vercel (free tier, auto-deploys from `main`) |
| Database | Neon Postgres, queried directly via `@neondatabase/serverless` (raw SQL, no ORM) |
| Analytics | PostHog (`posthog-js` client-side, `posthog-node` server-side) — anonymous only, no PII, no `posthog.identify()` |
| Error tracking | Sentry (`@sentry/nextjs`) |
| Unit tests | Vitest (`npm run test:unit`) |
| E2E tests | Playwright (`npm run test:e2e`) |

> PostHog's env vars are `NEXT_PUBLIC_NEXT_PUBLIC_POSTHOG_POSTHOG_PROJECT_TOKEN` / `..._HOST` — the doubled prefix happens because the Vercel Marketplace integration's own variable names already started with `NEXT_PUBLIC_POSTHOG_` before a custom prefix was applied on top. Cosmetic only, not worth fixing.

---

## Design system (NBR tokens)

A small set of **semantic color tokens** is defined once in `app/globals.css` under Tailwind v4's `@theme` and consumed as utilities everywhere. Values are hardcoded to NBR; per-tenant theming is backlogged (#486).

**Epic #510 (NBR v2) is the current source of truth.** #466's first reskin introduced an *invented* red (`#f0523d`) that was never an NBR color; #510 corrects the brand to NBR's real design system, reverse-engineered from northbrooklynrunners.org: **monochrome** base, **cyan for links only**, **square** corners, and **Jost / Mulish** type (free stand-ins for Adobe Futura PT / Europa).

| Token (`app/globals.css`) | Utility | Role |
|---|---|---|
| `--color-chrome` `#000000` | `bg-chrome` | black app bars — header, bottom nav |
| `--color-chrome-text` `#ffffff` / `--color-chrome-muted` `#9aa0a6` | `text-chrome-text` / `text-chrome-muted` | text on chrome |
| `--color-warm` `#201a16` | `bg-warm` | warm near-black for photo scrims / panels |
| `--color-surface` `#ffffff` | `bg-surface` | page / section background |
| `--color-card` `#ffffff` | `bg-card` | cards, inputs, raised surfaces |
| `--color-line` `#e6e5e5` | `border-line` | all neutral hairline borders |
| `--color-ink` `#1f1f1f` | `text-ink` | body text / primary emphasis |
| `--color-muted` `#747474` | `text-muted` | secondary text, uppercase labels |
| `--color-link` `#00c3eb` | `text-link` | **cyan — links only, never decoration** |
| `--color-accent` `#1f1f1f` | `bg-accent` / `text-accent` / `border-accent` | **deprecated** — red→ink shim so not-yet-migrated components stay monochrome; removed in the epic's final story |
| `--font-display` (Jost) | `font-display` | headings, nav, labels, buttons — Jost 400 title-case for names; Jost 500 UPPERCASE + wide tracking for labels/links/buttons |
| `--font-sans` (Mulish) | default `font-sans` | body text |

Conventions:
- **Monochrome base; cyan (`text-link`) for links only** — inline text links (View route ↗, Map ↗, Show details) are cyan; button-shaped controls (Edit schedule/Edit in library) are **ink outline**, not cyan, not filled.
- **Workout type = bare uppercase label**, not a rounded pill (Jost 500, `text-muted`, wide tracking).
- **Square corners** — cards are flat hairline-bordered (no `rounded-*`, no shadow); the soonest run's card gets a 3px ink **left-rule** ("NEXT UP") instead of a colored border.
- **Flag / "Issue reported" state is monochrome** (ink outline) — red was removed as a brand color. Green (`bg-green-500`, save-success) remains the one state signal outside the palette.
- **Card-skin constants live in [`lib/cardStyles.ts`](#key-files)** — `CARD_LINK`, `TYPE_LABEL`, `SQUARE_LABEL(+_BASE)`, `NEXT_UP_LABEL`, `OUTLINE_BTN`, `CARD_NAME` — the single source so the card styling can't drift across the shared body + each screen's card frame.

**Shipped so far (epic #510):** Story 1 — tokens + fonts + chrome (Header, BottomNav), PR #518; Story 2 — shared workout-card reskin across My Plan / Schedule / Library (one shared renderer, test-locked by an e2e characterization spec), PR #519. Still pending: hero mastheads + B&W photography (Story 3), browse screens Library/Races polish (Story 4), the card-layout config screen (Story 5). The earlier #466 reskin (merged via PR #490, 2026-10-10) established the chrome/content split this epic keeps.

---

## Notable feature libraries

These don't show up in the Stack table above because they're scoped to one specific feature rather than the app as a whole — easy to miss on a first read of the codebase, so called out explicitly here:

| Feature | Library | Where | Why |
|---|---|---|---|
| Reaction/vote counts on workouts | `@vercel/kv` | `lib/votes.ts` | Actually Upstash Redis under the hood (Vercel KV migrated to Upstash; package name and API stayed the same). High-write, low-relational-value counters fit a key-value store better than adding write-heavy churn to the Postgres tables. |
| Race priority tags (Target/Tune-Up/Fun) | `@vercel/kv` | `lib/raceTags.ts` | Same reasoning as votes: an aggregate per-race tally across anonymous runners, not a single value the `races` row could hold. Client remembers its own tag in `localStorage` (`tw_race_tags`) and sends `previousTier` on every change — same honor-system delta as `lib/votes.ts`, no server-side visitor identity. |
| AI-assisted workout metadata | `@anthropic-ai/sdk` | `app/api/workout/infer/route.ts` | See [AI-assisted workout metadata](#ai-assisted-workout-metadata) below. |
| Onboarding tour | `driver.js` | `components/OnboardingTour.tsx` | See [Onboarding tour and What's New](#onboarding-tour-and-whats-new) below. |
| Icons | `lucide-react` | throughout `components/` | Standard tree-shakeable SVG icon set. |

"What's New" (the changelog overlay) is **not** a library — it's hand-rolled. See below.

---

## Environments & databases

The app runs across three distinct environments, each with its own Neon database branch. These have different durability contracts — do not treat them as interchangeable.

| Environment | URL | Neon branch | Host prefix | Purpose |
|---|---|---|---|---|
| **Production** | `tigerwolves.foulox.me` | `br-square-river-atjn0mzq` | (production endpoint) | Live club data |
| **E2E / CI wipe** | `test-data` Neon branch | `br-tiny-darkness-at3q6q1y` | `ep-fragrant-sunset` | Wiped and reseeded on every `npm run test:e2e` run (renamed from `preview/staging` in #429) |
| **Durable demo** | `demo.tigerwolves.foulox.me` | `br-little-rice-at9l08ja` | `ep-ancient-math-atvtz5p9` | Stable demo content, copy-on-write from production |

### How the demo deployment reads the durable demo branch

The demo is its **own** Vercel project (`tigerwolves-demo`), deploying from `main`, with its own Clerk instance and PostHog project (#427). It reads the durable `demo-data` branch (`br-little-rice-at9l08ja`) directly via a **manually-set `DATABASE_URL`** — the demo project deliberately does **not** install the Neon–Vercel integration, because the integration (deploying from `main`) would resolve `DATABASE_URL` to production. `lib/db.ts` reads plain `process.env.DATABASE_URL` in every environment (prod / per-PR preview branch / demo-data / test-data); there is no `DEMO_DATABASE_URL` override anymore.

This replaced the pre-#429 graft, where the demo rode on the `staging`-branch Vercel deployment and a `gitBranch=staging`-scoped `DEMO_DATABASE_URL` override pinned it to `demo-data` (the root cause behind #346/#376/#415). Epic #422 gave the demo its own environment and #429 tore the graft down.

**Do not install the Neon integration on the `tigerwolves-demo` project, and do not change its `DATABASE_URL` away from the `demo-data` connection string** — either would silently redirect the demo to the wrong branch (the #376 failure mode, now caught red by the `verify-demo-datasource` check below).

### Demo login and leader-link

The demo account is `foulox+demo@gmail.com`, a real Clerk **demo-instance** account (the demo has its own Clerk instance since #427). It has a `run_leaders` row in the demo database that grants leader access to the TigerWolves run, plus a self-follow so the run appears on its home screen.

**This link is not in production.** Whenever `demo-data` is reset from production, the `run_leaders` row and self-follow are dropped. Re-apply them by running:

```bash
DATABASE_URL=<demo-data-connection-string> \
NEON_API_KEY=<key> \
CLERK_SECRET_KEY=<demo-instance-key> \
npx tsx scripts/refresh-demo.ts
```

`scripts/refresh-demo.ts` is host-guarded — it refuses to run against any database other than `ep-ancient-math-atvtz5p9`, then re-inserts the leader row + self-follow, and finally hits the demo app's revalidate endpoint to flush the Next.js cache.

### Keeping the demo in sync with `main`

The demo has two independent sync paths — **code** and **schema** — kept separate on purpose:

- **Code** — the `tigerwolves-demo` Vercel project deploys from `main` on every push, so the demo runs current code with no branch-management workflow. (Pre-#429 this was `ff-staging.yml` fast-forwarding a `staging` branch that the demo deployment rode on; both are gone.)
- **Schema** — `.github/workflows/sync-demo-schema.yml` applies the full merged migration set (`scripts/run-migrate.ts` — `migrate.sql` then every `migrate-*.sql`, in order) to the `demo-data` branch on every push to `main`. This is a lightweight, idempotent, **schema-only** apply — it never re-forks or wipes data. It is host-guarded to `ep-ancient-math` (`MIGRATE_ONLY_HOST`), so it can never touch production or the `test-data` branch, and it fails **red** if a migration errors or `NEON_API_KEY` is missing. Before #415 the schema had no auto-sync at all, so `demo-data` silently missed merged migrations (e.g. #404's `run_workouts` table) until someone re-ran `refresh-demo` by hand.

`scripts/refresh-demo.ts` is now for **on-demand data resets only** (re-forking `demo-data` from production and re-linking the demo leader) — not schema upkeep, which is automatic.

**Every migration must stay replay-safe.** `run-migrate.ts` has no migration-tracking table — it replays the whole set on every merge — so each statement must be idempotent (`IF NOT EXISTS`, `DROP CONSTRAINT IF EXISTS` then `ADD`, `WHERE NOT EXISTS` / `ON CONFLICT` seeds, constant `UPDATE`s). A non-idempotent migration turns the auto-sync red on the next merge.

### Observability: which database is the demo reading?

`GET /api/health` returns `{ dbHost, ok }` — the connected DB **host** only (never the connection secret), resolved from `DATABASE_URL` (the single source `lib/db.ts` reads; the `DEMO_DATABASE_URL` precedence was retired in #429). `sync-demo-schema.yml`'s `verify-demo-datasource` job hits `demo.tigerwolves.foulox.me/api/health` after each schema apply (on push to `main`) and fails **red** if the demo isn't reading `demo-data` (host doesn't contain `ep-ancient-math`) — the loud catch for the #376 silent mis-point, where the demo served the wrong branch with nothing surfacing it.

---

## Data flow

```
Neon Postgres (workout_families, workout_variants, run_groups, run_workouts, routes, schedule, races, run_leaders tables; workouts_legacy is a frozen #278 rollback net, unread by any code path)
        ↓
  lib/db.ts  (raw SQL queries via @neondatabase/serverless)
        ↓
  lib/db.ts  fetchData()  — unstable_cache-wrapped aggregate read, tag: 'tigerwolves-data', revalidate: 300s
        ↓
  Server Components  (fetch at request time)
        ↓
  Client Components  (props passed down, no direct fetching)

Writes: app/actions.ts → requireAuth() → lib/db.ts mutation → updateTag('tigerwolves-data') + revalidatePath
```

**Migrated from Google Sheets (#85, 2026-07-03):** the app used to read/write via a Google Apps Script JSON endpoint across two spreadsheets. That path was fully replaced in #85, and the Apps Script/Sheets glue itself was removed entirely in #86 — there is no Sheets code left in the live app. See [DB Migration Plan](DB-Migration-Plan) for the migration history and [ADR-003 amendment](Architecture-Decisions#adr-003-amendment-2026-07-03--prisma-was-never-adopted) for why the actual implementation (raw SQL) differs from what was originally planned (Prisma, a fully normalized schema).

**Workout data model migration complete (epic #271, stories #274-#278, 2026-07-09 through 2026-08-21):** every read and write path — `fetchData`, Library, Schedule, `buildPost`, `AddWorkoutForm`/`EditWorkoutForm` — now runs entirely through `workout_families`/`workout_variants`/`routes`, via `dbInsertWorkoutVariant`/`dbUpdateWorkoutVariant`/`dbAddWorkoutVariant`/`dbDeleteWorkoutVariant`/`dbRegroupVariants` in `lib/db.ts`. The old `workouts` table (and every function that only ever talked to it — `fetchWorkouts`, `dbInsertWorkout`, `dbUpdateWorkout`, `dbDeleteWorkout`, `dbFlagWorkout`, `dbFixWorkoutAndClearFlag`, `dbRegroupFamily`, and the `Workout`/`resolveWorkout` types in `lib/data.ts`/`lib/scheduleUtils.ts`) was retired in #278: the table was renamed to `workouts_legacy` (kept as a frozen rollback net, not dropped) and the dead code deleted outright.

---

## Key files

| File | Purpose |
|------|---------|
| `lib/db.ts` | Raw SQL queries/mutations against Neon (`@neondatabase/serverless`); row-to-type mapping; also exports `fetchData`, the cached aggregate read pages import directly. `fetchRunGroups`, `dbInsertWorkoutVariant`, `dbUpdateWorkoutVariant`, `dbAddWorkoutVariant`, `dbDeleteWorkoutVariant`, `dbRegroupVariants` (#274-#277) are the sole workout write path — the legacy `workouts`-table functions were deleted in #278 |
| `lib/data.ts` | TypeScript types + constants (workout categories, `RunGroup`/`RunConfig`/`RunLeader` types). Leaders are **not** a constant here — they live in the `run_leaders` DB table, read via `getRunRoster(runId)` / `getLeaderRun()` in `lib/db.ts`. Also home to the per-run card-layout types (`CardFieldKey`, `CardTemplate`, `CardRow`, `CardFieldPlacement`) and `RunConfig.cardTemplate` (#423) |
| `lib/cardLayout.ts` | Per-run card layout — pure resolver (#423). `resolveCardLayout(workout, layout)` turns a `CardTemplate` (or `null` → `DEFAULT_CARD_TEMPLATE`) into `ResolvedCard` (upfront/expanded rows, left/right groups), skipping fields with no value and dropping empty rows via the `hasValue` presence registry. `parseCardTemplate(raw)` safely validates the JSONB column (malformed/wrong-version → `null` → default, never throws). DOM-agnostic, node-tested. See [Per-run card layout](#per-run-card-layout-epic-423) |
| `lib/cardFields.ts` | Pure per-field formatters for the card layout (#423) — `describeField(workout, key)` returns a `FieldContent` descriptor (text/inline/link/image/pills/detail/author) carrying the exact strings/labels the live card shows. Node-tested; keeps all rendering logic out of the React layer |
| `lib/cardStyles.ts` | NBR card-skin class-string constants (#512, epic #510 Story 2) — `CARD_LINK` (cyan inline link), `TYPE_LABEL` (bare uppercase type label), `SQUARE_LABEL`/`SQUARE_LABEL_BASE` (square phase/race chip), `NEXT_UP_LABEL` (ink eyebrow), `OUTLINE_BTN` (ink-outline button), `CARD_NAME` (Jost 400 name). Single source consumed by `WorkoutCardBody` + each screen's card frame so the card skin can't drift. Presentation-only; asserted via Preview, not unit tests (see [Design system](#design-system-nbr-tokens)) |
| `lib/libraryFilters.ts` | Pure Library filter model (#530, Story 1A) — `LibraryFilters` state + `EMPTY_FILTERS`, `activeFilterCount`/`activeFilterSummary` (the Filters-button summary), `matchesQuery`, `applyLibraryFilters` (the category/type/race/search pipeline; the rating filter was removed in #532 — rating is sort-only), and the reset reducers `withCategory` (clears type) / `withScope` (clears category + type). Extracted from `LibraryClient` so the logic is node-unit-tested and reusable by the Schedule picker (Story 1B). See [Picker surface → Model C](#multi-run-future) |
| `lib/scheduleFilters.ts` | Pure Schedule-picker filter-summary model (#532, Story 1B) — `ScheduleFilters` state + `scheduleFilterCount`/`scheduleFilterSummary` (the Filters-button count + summary), mirroring `libraryFilters.ts`. Display-only (the Schedule filtering itself stays in `lib/schedulePicker.ts`); `typeLabel` is the *effective browse type* in Your-run workout mode (the committed week type — the full compound label on a multi-type "Hills or Tempo" week — or `null` when cleared to all types / non-workout), and in All-runs mode `browseCategory`/`browseType` carry the narrowing instead. Node-unit-tested. See [Picker surface → Model C](#multi-run-future) |
| `lib/allRuns.ts` / `lib/allRunsData.ts` | All Runs directory — `allRuns.ts` maps a `runs` row to a directory card (`directoryRunToCard`) and computes viewer/admin affordances; `allRunsData.ts` holds the static `NBRRun` shape/seed for the club-wide run list |
| `lib/runIdentity.ts` / `lib/runProfile.ts` | Per-run identity + profile — `runIdentity.ts` validates a run's day/time/name; `runProfile.ts` is the single source of truth for a run's `kind` and workout-type allowlist (`isWorkoutKind`, `RUN_KINDS`, `WORKOUT_TYPE_OPTIONS`), shared by the config editor and its server action |
| `lib/runLeaders.ts` | Leader grant/revoke + Clerk-user resolution — the Clerk role grant/revoke `addRunLeaderByEmail`/`removeRunLeader` perform when a leader is provisioned or removed |
| `lib/cycle.ts` | Per-run week-of-month workout-type cycle (#319) — `resolveWorkoutType`, the pure resolver `generateScheduleHorizon` uses to fill each generated week's type |
| `lib/roadmap.ts` | Roadmap data — parses the Release Roadmap wiki markdown into `RoadmapCard`s for the Roadmap page |
| `lib/myPlan.ts` | My Plan cross-run feed — dependency-free helpers shared by the server page, `MyPlanClient`, and `GroupRunCard`'s compact body |
| `lib/schema-semantics.yml` | Human-readable description + implicit business rules for every table/field in the workout schema (`run_groups`, `workout_families`, `workout_variants`, `routes`) — the single source of truth for what a column *means*, not just its SQL type. Read by `lib/schemaSemantics.ts`; enforced to stay complete by `__tests__/schemaSemantics.test.ts` against `scripts/migrate.sql` (#273) |
| `lib/schemaSemantics.ts` | `fieldDescription(table, field)` — reads `lib/schema-semantics.yml` at runtime, throws on an unknown table/field. Used anywhere prose needs to reason about what a workout field means (currently `app/api/workout/infer/route.ts`'s AI prompt) instead of hand-copying descriptions |
| `lib/workoutInference.ts` | `InferredFieldsSchema` (Zod) + `parseInferredFields()` — validates the AI's JSON reply from `app/api/workout/infer/route.ts` instead of a raw `JSON.parse()` (#274) |
| `lib/workoutVariant.ts` | `WorkoutVariantInputSchema` (Zod) + `buildWorkoutVariantInput()` — validates/shapes `AddWorkoutForm`'s submitted `FormData` before it reaches `dbInsertWorkoutVariant`; enforces `category`/`type` against `lib/workoutForm.ts`'s known values (#271's "zod enum on write path" decision for `workout_families.type`) |
| `lib/postBuilder.ts` | Pure functions: `buildPost`, the merge-field template renderer, and `Main:`/interval formatting helpers. Turnaround is read from the stored `hasTurnaround`/`turnaround` fields (set at write time), not computed here |
| `lib/workoutForm.ts` | Shared UI constants for add/edit forms — `FORM_CATEGORIES`/`FORM_TYPES` are `as const` so `lib/workoutVariant.ts` can build a Zod enum from them |
| `lib/votes.ts` | Reaction/vote counting against `@vercel/kv` (Upstash Redis) |
| `lib/raceTags.ts` | Race priority tally (Target/Tune-Up/Fun) against `@vercel/kv` — same pattern as `lib/votes.ts` |
| `lib/analytics.ts` / `lib/analyticsClient.ts` | Server/client PostHog capture helpers — split into two files because `posthog-node` can't bundle into client components without breaking the browser build. Full event list: [PostHog Events](PostHog-Events) |
| `lib/feedbackUtils.ts` | Pure helpers for the flag-a-workout feedback flow (label/title/body formatting) |
| `lib/demo.ts` | Demo-mode helpers (`isDemoMode`, `demoVoteData`) — suppress DB writes on the long-lived `demo` branch deployment |
| `lib/tourSteps.ts` | Step definitions for the onboarding tour (`VISITOR_STEPS`, `LEADER_STEPS`) |
| `lib/whatsNew.ts` | `CURRENT_VERSION` + `WHATS_NEW` array driving the What's New overlay |
| `app/actions.ts` | Server actions — `requireAuth()` guard + `lib/db.ts` mutations + `updateTag`/`revalidatePath` |
| `app/api/vote/route.ts` | Real REST route (not a Server Action) for casting reactions — needs to be callable independent of the demo-mode short-circuit; see [Server Actions vs REST](#server-actions-vs-rest-endpoints) below |
| `app/api/race-tag/route.ts` | Real REST route for casting a race priority tag, same shape as `app/api/vote/route.ts` |
| `components/RacesClient.tsx` | Client component for the Races page (#238) — add-a-race, tap-to-tag priority pills, flag→fix flow. Anyone can add a race and flag a data issue; only signed-in leaders can mark a race verified or fix flagged data (`requireAuth()` in the underlying Server Actions) |
| `components/WorkoutCardBody.tsx` | Shared, presentational, resolver-driven card body (#423, Story 2a) — calls `resolveCardLayout` + `describeField` and maps each descriptor to the existing card markup by `kind`. No data logic. Now adopted by **Library, My Plan (#503), and Schedule/per-run (#516/#517)** — one renderer across all three. NBR-reskinned in #512 via the `lib/cardStyles.ts` constants (cyan links, square uppercase chips, Jost); the card *frames* (wrapper, name, type label, flag state) live in each screen's component and were reskinned alongside |
| `components/WorkoutFlagSheet.tsx` | Shared flag badge + view/fix bottom sheet for workouts (#209), used by both `GroupRunCard.tsx` (the per-run Group Run card, renamed from `ScheduleCard.tsx` in #356) and `LibraryClient.tsx` so a flagged workout looks the same everywhere it appears. Unlike races (3-state: unverified/flagged/verified), workouts are always leader-authored, so this is 2-state (flagged/not) — no verification step. Also exports `FlagWorkoutDrawer`, a small dedicated "what's wrong?" sheet mirroring `RacesClient.tsx`'s own flag sheet exactly — DB-only, no GitHub issue (unlike the pre-#209 `FeedbackDrawer` "workout-data" report, which is no longer involved in workout flagging at all after live review on #209's Preview deployment). Only signed-in leaders can edit reason/distance-time/instructions inline and clear the flag, or route to `/library/edit` for every other field, or to `/admin`'s existing regroup flow if the real fix is combining it with another workout |
| `components/SortControl.tsx` / `components/FiltersButton.tsx` / `components/FilterSheet.tsx` | The three generic "Model C" picker primitives (#530, Story 1A) — a sort field dropdown (`SortControl<T>`, trigger labelled "Change sort order" + popover menu), the Filters button carrying the active-facet summary + count badge, and the bottom-sheet container for the facets (`role="dialog"`, `aria-modal`, Escape/scrim close, `Clear all` / `Show results`). Presentational, no business logic; the filter state they drive lives in `lib/libraryFilters.ts` (Library) / `lib/scheduleFilters.ts` (Schedule). Now consumed by **both** the Library (Story 1A) and the Schedule picker (Story 1B, #532) — same frame/button/sort control, only the facets differ. Verified via Preview + Playwright, not unit tests. See [Picker surface → Model C](#multi-run-future) |
| `app/api/workout/infer/route.ts` | AI-assisted workout metadata inference (Claude via `@anthropic-ai/sdk`); 401s if unauthenticated |
| `components/OnboardingTour.tsx` | Onboarding tour, powered by `driver.js` |
| `components/WhatsNewOverlay.tsx` | Hand-rolled changelog overlay, version-gated via `localStorage` |
| `scripts/migrate.sql` | Neon schema definition |
| `instrumentation.ts` / `instrumentation-client.ts` / `sentry.server.config.ts` / `sentry.edge.config.ts` / `app/global-error.tsx` | Sentry wiring, scaffolded by hand (`@sentry/wizard` needs an interactive TTY/browser login, unavailable in an agent session) |
| `proxy.ts` | Clerk middleware (renamed from `middleware.ts` to avoid Next.js 16 warning); hardcodes `signInUrl: '/sign-in'` (see ADR-005) |
| `lib/requireAdminPage.ts` | Page-level **admin** gate (#349) — redirects a signed-in non-admin (`publicMetadata.admin !== true`) away from admin pages. Distinct from `requireLeaderPage.ts`'s leader gate: `admin` is a separate, higher role than `leader` |
| `app/admin/**` | Admin dashboard + per-run config (`app/admin/page.tsx`, `app/admin/runs/[runId]/page.tsx`, `app/admin/actions.ts`) — gated on `publicMetadata.admin === true`, distinct from the `leader` role |

---

## Per-run card layout (Epic #423)

A per-run, leader-configurable layout for how a run's **workout cards** display — modeled on the per-run Heylo post template (`runs.post_template`). The config is a single **surface-agnostic** `runs.card_template JSONB` column (nullable; `NULL` = the code default, no backfill), read into `RunConfig.cardTemplate`. Every **placeable field** (description, coaching notes, distance+elevation, last-ran, map link, race types, map image, route directions, energy system, HR zone, RPE, turnaround, reason, training phases, author) is positioned on three axes: **visibility** (upfront / expanded / hidden), **rows** (ordered groups within a section), and **alignment** (left / right within a row). Workout **name / type / category** and all screen chrome stay app-controlled — not placeable.

The pipeline is three pure layers under a thin React component, so rendering logic is node-tested and the component is verified by visual parity on Preview:

```
runs.card_template (JSONB) ──parseCardTemplate──▶ RunConfig.cardTemplate: CardTemplate | null
                                                          │
WorkoutVariantRow + cardTemplate ──resolveCardLayout──▶ ResolvedCard {upfront, expanded rows; left/right}
                                                          │   (null layout → DEFAULT_CARD_TEMPLATE; empty-value fields skipped; empty rows dropped)
                          per field ──describeField──▶ FieldContent descriptor (text/inline/link/image/pills/detail/author)
                                                          │
                                   <WorkoutCardBody> maps each descriptor to the existing card markup by kind
```

**Key invariants:** the default template reproduces today's card (merging the data model alone is a visual no-op); a configured-but-valueless field renders nothing (so "map image upfront" is safe for MapMyRun routes with no image); the compound **distance** field counts as present when **any** of `distanceMiles` / `elevationGainFeet` / `distTime` is set (a workout can carry only a free-text `distTime`). **Adoption is progressive:** Story 2a wires the **Library** screen through `WorkoutCardBody` from the default layout; the editor + live preview (2b) and the Schedule / My Plan screens (3/4) adopt the same config and renderer in later stories. Full design: spec `docs/superpowers/specs/2026-10-10-configurable-card-layout-design.md`.

## Entry routing & navigation (R4a #332, part of #311)

The runner-experience redesign (R1–R4, epic #311) flipped the home surface from a single hardcoded Schedule page to a personalized, role-aware model. As of R4a (#332):

- **`/` is a pure router, not a page** (`app/page.tsx`). It reads auth + follow count and redirects; the decision is the dependency-free helper `entryTarget(isSignedIn, followCount)` in `lib/entryRouting.ts`:
  - logged out → `/all-runs`
  - signed in, 0 follows → `/all-runs` (the first-login picker prompt)
  - signed in, ≥1 follow → `/my-plan`
  - `/` stays a **public** route so the logged-out branch can run before `auth.protect()` would bounce it.
- **My Plan (`/my-plan`)** is the home for followers — a cross-run feed over the runs a user follows (`runner_follows`), assembled by `getMyPlan` (#331; renamed from My Week / `getMyWeek` in #356). Auth-required.
- **Per-run pages (`/runs/[id]`)** are the **Group Run page** (#329, view `GroupRunClient`/`GroupRunCard`) — the run-scoped schedule the old `/` Schedule page retired into. Anyone can read; only the owning leader (matched via `getLeaderRun`) sees edit affordances (the "Edit schedule →" link to `/schedule?week=N`). Signed-in users get a follow toggle. The route string stays `/runs/…`; "Group Run page" is its code/conceptual identity, not a visible label (the visible title is the run's name).
- **All Runs (`/all-runs`)** is the real, personalized run directory + join/leave (#330).
- **Leader auto-follow (#332):** on `/my-plan` load, a leader idempotently self-follows the run they lead (`ensureLeaderSelfFollow` in `lib/db.ts` — `INSERT … ON CONFLICT DO NOTHING`, a write-on-load mirroring `generateScheduleHorizon`'s precedent), so their run always appears without manually joining.
- **Unified `BottomNav`** — one nav for everyone: **My Plan · Schedule *(leader-only)* · All Runs · Library · Races · Roadmap.** (Renamed in #356: "My Week"→"My Plan"; the leader "Plan" authoring tab→"Schedule".) The old global `/` Schedule page was retired into the per-run Group Run pages during the R1–R4 redesign, and the `/runner` prototype and its separate `RunnerNav` were fully removed. The **leader Schedule tab (`/schedule`, was `/plan`) is gated on the server-computed `isLeader` prop** (threaded from `app/layout.tsx` → `ConditionalBottomNav` → `BottomNav`), **not** client `useAuth()`/`isSignedIn` — a signed-in runner must not see it.

## Auth model

- **Visitors** — read-only access to All Runs, per-run schedule pages (`/runs/[id]`), Library, Races, Roadmap. No sign-in required.
- **Leaders** — sign in via `/sign-in` (custom in-app page, not Clerk's Account Portal — see ADR-005). The Schedule tab appears only for `role === 'leader'` (role-gated on the server, not merely signed-in — see Entry routing & navigation above).
- `proxy.ts` uses `clerkMiddleware` + `createRouteMatcher`; public routes (no auth required): `/`, `/all-runs`, `/library`, `/races`, `/roadmap(.*)`, `/runs(.*)`, `/sign-in(.*)`, `/sign-up(.*)`, `/api/vote`, `/api/e2e-revalidate`, `/api/preview-seed`. **`/my-plan` is deliberately NOT public** (auth-required home).
- Server components read the user via `currentUser()`/`auth()` from `@clerk/nextjs/server`, and pass `isLeader` (see below) down as props. `isLeader` is computed once in `app/layout.tsx` and threaded to `BottomNav` — the Schedule tab is gated on that server value, not on client `useAuth()`.
- `HeaderAuth` shows a "Sign in" link for visitors, `<UserButton />` for leaders. `LeaderBadge` (also a `UserButton`) appears top-right on Library and Races when signed in.
- All write actions in `app/actions.ts` go through a shared `requireAuth()` helper that throws `Unauthorized` for any user without `publicMetadata.role === 'leader'`.
- **Page-level route gating (#337):** the leader-only *pages* — `/schedule` (was `/plan`), `/library/add`, `/library/edit` (via `requireLeaderPage()` in `lib/requireLeaderPage.ts`) and `/run-config` (via `runConfigGate`) — redirect a signed-in non-leader to `/`. This is defense-in-depth *in front of* the `requireAuth()` action guards: before #337 those pages rendered for any signed-in user and only their write actions refused, so a runner who typed the URL got a working-looking page whose every save silently failed.
- Clerk keys in `.env.local` (not committed) and Vercel environment variables.

**Important — role-based gate (updated #309/#310):** Write access requires `publicMetadata.role === 'leader'` on the Clerk user — `isLeader` is `user?.publicMetadata?.role === 'leader'`, **not** `!!userId`. Both the Production and Development Clerk instances run in **Open mode** (anyone can sign up), so a valid session alone is *not* enough — the role assignment in Clerk is the only gate. To grant leader access, set `publicMetadata: { role: 'leader' }` on the Clerk user. **Never remove or bypass the `publicMetadata.role` check in `requireAuth()`** — it's the only thing preventing a self-signed-up account from getting write access.

**Which run a leader manages (#310):** identity → run is resolved by `getLeaderRun(clerkUserId)`, which joins `run_leaders → runs` on `clerk_user_id`. A leader is only recognized for a run if a `run_leaders` row carries their exact Clerk id. Adding a leader (`addRunLeaderByEmail`) looks the email up via the Clerk backend API and stores the resolved `clerk_user_id` at add-time; an unrecognized email is rejected.

### Testing the leader experience on Preview deployments (Clerk instance mismatch)

Vercel **Preview** deployments authenticate against the **Development/test** Clerk instance (`pk_test_…`); **Production** uses the **Production** instance (`pk_live_…`). They're separate instances, so **the same person has a different `user_…` id in each** (and may even have more than one dev-instance account across browsers).

Because leader identity is matched by `clerk_user_id` (above), and a Preview Neon branch is a **copy of production** (so it holds *production* Clerk ids), signing into a Preview URL as a leader lands you on the runner home (My Plan / All Runs) rather than any leader surface — `/run-config` and other leader surfaces redirect because `getLeaderRun(your-dev-instance-id)` finds no matching row. This is **not** a code bug; production works because its data and its auth are both the production instance.

To click through the leader experience on a Preview URL:
1. Sign in on the Preview URL, open the browser console, run `window.Clerk.user.id` — that's your dev-instance id.
2. Point a `run_leaders` row on that Preview Neon branch at it:
   `UPDATE run_leaders SET clerk_user_id = '<dev-id>' WHERE run_id = '…' AND name = '…';`
   (Fetch the Preview branch connection string via the Neon REST API — see [Local Setup](Local-Setup) / CLAUDE.md.)

This link is Preview-branch-only and resets whenever the branch is recreated.

---

## Server Actions vs REST endpoints

Almost every write in this app goes through a **Server Action** in `app/actions.ts` (`'use server'` at the top of the file) — a client component calls it like a normal async function (`await deleteWorkout(name, variation)`), and Next.js handles the network call, argument serialization, and response under the hood. No URL to define, no `fetch`/`JSON.stringify` to write by hand, and full end-to-end TypeScript checking between the call site and the function signature.

The one exception is `app/api/vote/route.ts`, a genuine REST-style route handler called via `fetch('/api/vote', ...)` from `components/ReactionPicker.tsx`. It's a real HTTP endpoint on purpose: it needs its own demo-mode short-circuit and isn't tightly bound to being called only from within this app's rendered pages, which is the trade-off Server Actions make (they can't be called from outside this Next.js app — no external API, no mobile client, no webhook target).

---

## Observability: error tracking and analytics

**Sentry** (`@sentry/nextjs`) handles error tracking, installed via the Vercel Marketplace integration. Three Next.js runtimes, each with its own init:

- `instrumentation.ts` — server boot hook; dynamically imports `sentry.server.config.ts` (Node runtime) or `sentry.edge.config.ts` (Edge runtime) based on `NEXT_RUNTIME`. Also exports `onRequestError = Sentry.captureRequestError`, which auto-reports any uncaught error thrown in a Server Component, route handler, or Server Action — no manual `try/catch` needed per-route.
- `instrumentation-client.ts` — browser-side init.
- All three call `Sentry.init({ dsn, tracesSampleRate: 0 })` — tracing is off on purpose; a no-budget volunteer app shouldn't burn Sentry's separate (smaller) trace quota when only error capture matters.

Automatic capture covers server errors (via `onRequestError`), React render errors (`app/global-error.tsx`, the root error boundary — calls `Sentry.captureException` and shows a generic fallback screen), and unhandled browser exceptions (standard SDK behavior once initialized). Two manual capture calls exist in `app/actions.ts`, inside `createFeedbackIssue`'s GitHub-project-board-linking step — added in #179 so a failed link is visible instead of silently orphaning a feedback issue.

**PostHog** (`posthog-js` / `posthog-node`) handles usage analytics — anonymous only, no PII, no `posthog.identify()` (#151). Both were added together as part of ADR-006's lightweight Release 2 v1 (usage data + error visibility, before investing in a full runner-access model). Full event list and the reasoning behind what is/isn't tracked: **[PostHog Events](PostHog-Events)**.

---

## Onboarding tour and What's New

Two related but distinct pieces of first-run UX, both gated by `localStorage` flags (no server state):

- **Onboarding tour** (`components/OnboardingTour.tsx`) — powered by `driver.js`, lazy-loaded (`await import('driver.js')`) so it never adds to the initial bundle. Auto-launches once per browser, gated by a `tw_tour_seen` flag; steps come from `lib/tourSteps.ts`, split into `VISITOR_STEPS` (always shown) and `LEADER_STEPS` (appended for signed-in leaders).
- **What's New** (`components/WhatsNewOverlay.tsx`) — **not** a library, hand-rolled. `lib/whatsNew.ts` holds a `CURRENT_VERSION` number and a `WHATS_NEW` array of `{ version, title, description }` entries a developer edits by hand when shipping something worth announcing. On mount, compares `CURRENT_VERSION` against a `tw_version` localStorage value; if stale, shows an overlay filtered to the current version's items, then bumps localStorage on dismiss. Also offers a "See full tour" button that re-launches the onboarding tour.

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

- App-usage CTA (#230): right after the opening header line, a fixed block — the app URL flanked by 👉👈, then a line pointing at the upcoming-schedule view, then a line asking runners to react to workouts. Static text, no per-post toggle. Ships as plain text via `navigator.clipboard.writeText` — the app has no control over whether Heylo actually renders the URL as a tappable link, that depends entirely on Heylo's own auto-linking behavior.
- Location block is TigerWolves-specific (Da Bins, Kent Ave Speedway, Marsha P. Johnson) — will become per-run-series config in Release 3
- Turnaround point: read from the workout's stored `hasTurnaround`/`turnaround` fields, not computed at post time. The turnaround text is suggested by the AI when the workout form is submitted (`app/api/workout/infer/route.ts`) and saved on the `workout_variants` row; `buildPost` just renders it (`↩️ TURN AROUND: …`) when both `hasTurnaround` is true and `turnaround` text exists, and silently omits the line otherwise — a leader reviews the post before it goes out either way
- Two-variation posts: sorted by `progression` field, rendered as Standard/Longer sections
- The leader roster comes from the `run_leaders` DB table (read via `getRunRoster(runId)` in `lib/db.ts`), managed per-run through the Roster editor in run config — not a code constant (see [Leader Guide](Leader-Guide#the-schedule-schedule-tab))

---

## AI-assisted workout metadata

`app/api/workout/infer/route.ts` calls Claude (`claude-sonnet-4-6`, via `@anthropic-ai/sdk`) to help fill out the harder fields on the "add workout" form, from just the workout's name, category, type, instructions, and (since #274) the selected run group's `venue`. Auth-gated (401 without a Clerk session), returns JSON parsed and validated by `lib/workoutInference.ts`'s `InferredFieldsSchema` (Zod) — replacing a raw `JSON.parse()` (#274). This is a convenience for the leader filling out the form, not something that runs automatically or without a human in the loop — the inferred fields land in the form for the leader to review/edit before saving, same as anything else they'd type in by hand.

The prompt sent to Claude pulls its field-by-field descriptions from `lib/schema-semantics.yml` via `lib/schemaSemantics.ts`'s `fieldDescription()`, rather than hardcoding them inline — see that file for what each field actually means and what implicit business rules govern it. This keeps field meaning defined in one place instead of re-guessed independently by every reader (#273).

**Turnaround suggestion (#274):** the same call also suggests `hasTurnaround` (boolean) and `turnaround` (text, e.g. "After the 2nd 5-min tempo rep") from the workout's `instructions` and the run group's `venue` — track venues default toward no turnaround, but the model weighs the instructions themselves too, since road workouts can legitimately have `hasTurnaround = false`. Both land pre-filled on `AddWorkoutForm`'s review step as an editable toggle + text field, same "AI drafts, human confirms" pattern as everything else here.

---

## Caching

- `fetchData()` is wrapped in `unstable_cache` with a `tigerwolves-data` tag and `revalidate: 300` (5-minute natural expiry)
- On-demand revalidation after every write action uses **`updateTag('tigerwolves-data')`**, not `revalidateTag` — Next.js 16 requires `revalidateTag` to take a second cache-life-profile argument, while `updateTag` is the single-argument primitive specifically meant for "read-your-own-writes" inside a Server Action, which is what every write action here is
- `revalidatePath('/', 'layout')` also fires alongside `updateTag`, to bust the Next.js route cache in addition to the tagged data cache entry
- Getting this wrong (e.g. tagging the cache but never calling anything to invalidate it) was a real bug found in #85's `/review` pass — writes appeared to succeed but the UI kept showing stale data for up to 5 minutes

---

## Multi-run future

Currently everything is hardcoded to TigerWolves (location, leaders, Heylo template). Release 3 introduces a `RunSeries` entity that makes all of this configurable per run group. See [Release Roadmap](Release-Roadmap) and [ADR-001](Architecture-Decisions).

**Epic #271 was the schema half of that work, completed 2026-08-21 (#274-#278).** `run_groups` exists as a real table (#272) with one seeded row — `TigerWolves` (`venue: 'road'`, `default_location: 'Tom Stofka Garden, aka "Da Bins"'`) — inserted idempotently by `scripts/migrate.sql` (#274), since #272 created the table without seeding it. Nothing yet uses `run_groups.venue`/`default_location` for anything other than the AI turnaround prompt's context (above) — Heylo template/location text is still hardcoded in `lib/postBuilder.ts`.

**Per-run libraries (#401, Story A of Epic #400).** `run_group_id` is the library's visibility scope: `fetchWorkoutVariants(runId)` filters to the run's group, and the Library **"Your run"** tab + the Schedule picker scope to it. The Library **"All runs"** tab (`fetchWorkoutVariants()` with no arg) is the escape hatch to the full catalog. `AddWorkoutForm`/`EditWorkoutForm` carry an owner picker that offers **only the leader's authorized groups** (`getLeaderRunGroups` — the groups of runs they lead), never a global list — the guard against #347's regression of surfacing unrelated runs' groups. Admin **set-up** reconciles a run to a group (`setUpRun` → `resolveOrCreateRunGroup`, #413/#444; the pre-set-up `unclaimed` stub created by `addDirectoryRun` has no group yet — since #444 set-up is leaderless, so the group is created without assigning any leader), and `scripts/migrate-401.sql` backfilled every pre-existing family to the TigerWolves group. This reverses the interim #347 model (one shared catalog filtered client-side by `category`); a run with no reconciled group falls back to the full catalog so its library is never empty.

**Shared collaborative catalog (#404, Epic #400).** #401's single-source `run_group_id` visibility check is superseded by a **membership junction, `run_workouts(run_id, family_id)`** — a run's library is now the routes it **created** *plus* the ones it **adopted** from another run, and `run_group_id` is demoted to **creator credit only** (the "adopted from &lt;creator&gt;" label). The Library **"Your run"** tab, the Schedule picker, and `pickerRecordsForRun` all scope by `getRunLibraryFamilyIds(runId)` (membership) instead of `run_group_id`; a run with no reconciled group still falls back to the full catalog. Key pieces in `lib/db.ts`/`app/actions.ts`: `getRunLibraryFamilyIds`, `dbAdoptRoute`/`dbUnadoptRoute` + the `adoptRoute`/`unadoptRoute` server actions (guarded by `requireAuth` **and** `leaderLeadsRun` — a leader may only change a run they lead), `getLeaderRuns`/`leaderLeadsRun`. **Every path that creates a new family must add membership** — `addWorkout` adds a row for the creating run, and `dbRegroupVariants` copies membership from its source families to the merged one — otherwise a new/merged route would be invisible in "Your run." The UI (`AdoptRouteControls` + `LibraryClient`) offers **"+ Add to my run"** on "All runs" cards (with a "which run?" picker for multi-run leaders) and **"Remove from my run"** (per-run un-adopt) on adopted cards. **Route Delete is global** (drops the canonical `workout_families` row for every run) and is now **admin-only** (`requireAdmin`, `publicMetadata.admin === true`) — kept distinct from per-run un-adopt so a leader can't global-delete when they meant to remove. `run_workouts` FKs both cascade on delete; `scripts/migrate-404.sql` created it and backfilled a membership row for every route each run already owned.

**Cross-run borrow on Schedule (#405, Epic #400).** The Schedule "change workout" picker gains the same **"Your run" / "All runs"** toggle the Library has. **"All runs"** drops every run-scope and type restriction — it offers *every* run's workouts of *every* type, browsable by its own category/type pills (`lib/schedulePicker.ts`: `schedulePickerScope`, `schedulePickerSuggestions`, `allRunsCategories`/`allRunsTypes`), independent of the week's nominal type. Each "All runs" card offers two distinct actions: **"Schedule for this week"** (the relabeled save button — a one-time *borrow*) and **"+ Add to my run"** (permanent *adopt*, reusing #404's `AdoptRouteControls`). A borrow needs **no new code path** — `setPlanWorkout`/`dbSetScheduleWorkout` already write `workout_name` by string with no membership check, so scheduling any run's workout creates only a `schedule` row, never a `run_workouts` row. Because #402's recency/rotation recommendation is library-scoped (`getRunLibraryFamilyIds`), a borrowed workout stays out of rotation for free. `app/schedule/page.tsx` now also passes `getLeaderRuns`/`fetchRunGroups` (as on the Library page) to drive the adopt affordance.

**Per-run last-run recency (#402, Epic #400).** Recency is a property of the **(run, workout)** pair — a shared route's last-run differs by run — so it lives as a nullable **`last_ran DATE` on the `run_workouts` junction**, one date per (run, family), *not* a single column on the workout. `fetchWorkoutVariants(runId, recencyRunId)` reads it via `LEFT JOIN run_workouts` keyed on the **recency run** (`recencyRunId ?? runId`); the Library **"All runs"** view passes the viewer's `runId` as `recencyRunId` so a card's "Last ran" is the **viewer's** run's date even while browsing another run's route (`app/library/page.tsx`). No recency run → `lastRan` is null everywhere (unchanged aggregate/anonymous paths). The value is normalized to a `YYYY-MM-DD` string; the pre-existing recency **sort** (stalest-first, NULL/"Never" on top — `lib/schedulePicker.ts`, `LibraryClient`, `ScheduleClient`) and "Last ran"/"Never" labels were inert until this fed them. **Kept fresh automatically:** `dbSetScheduleWorkout` advances `last_ran = GREATEST(existing, D)` on a **past/today** schedule save (future dates don't count — not run yet). This is deliberately an **UPDATE of existing membership rows only, not an upsert** — a #405 one-time borrow schedules a non-member route, and UPDATE-only leaves it without a `run_workouts` row so the borrow never silently joins the library (every route a run can schedule from its own library already has a membership row via `addWorkout`→`dbAdoptRoute`/`adoptRoute`). `scripts/migrate-402.sql` adds the column and backfills each run's recency from its **own** `schedule` history (`MAX(date ≤ today)` matched by `workout_name` against an in-library route), so TigerWolves lit up from history with no manual import.

**Rating → "Top rated" sort (#241, Epic #104; filter removed #532).** Runner reactions drive a **sort only** on both the Schedule browse picker and the Library. `rankByRating(rows, voteData)` (in `lib/rating.ts`, shared) ranks by a confidence-weighted ("Bayesian") score `(v/(v+m))·R + (m/(v+m))·C`, `m = 5`, `C` = mean average across every variant with votes — so few votes can't beat many (a 1-vote 🥳 sits below a well-voted 😃 whenever the rated population's mean is below the 😃 level, the normal case) and an unrated row parks at the neutral prior `C`. The read-only `voteData: Record<string, VoteData|null>` both pages already fetch (keyed by `workoutVoteId(name, label)`) is the only vote input — no change to the votes store, write path, `VoteBadge`, or `ReactionPicker`. **The rating *filter* (threshold dropdown `😐/😃/🥳 & up`) was removed in #532** — rating was represented twice (a drawer filter *and* this sort) while recency was sort-only, an inconsistent axis split; collapsing it to sort-only on both pickers made the drawer purely "which workouts" and the sort dropdown purely "what order." `passesRatingThreshold`/`RATING_THRESHOLD_MIN` and `components/RatingFilter.tsx` are gone; `rankByRating`/`ratingScore`/`meanOfRatedAverages` stay. Sort state is local `useState` in each client and **resets with the other browse filters** on a Schedule week change / scope toggle. **Axis-aware picker:** the Schedule browse primary axis is run-kind-specific — the committed week **type** stays the single source of truth (the top commit card + its type pills), and in "Your run" mode the browse area shows it only as a **derived, removable chip** (clearing it passes empty `weekTypes` to `schedulePickerSuggestions`, which widens to the full library); a non-workout run has no type control (distance is a future sibling story). No schema migration.

**Picker surface → "Model C" (#530, Story 1A, axis-aware picker redesign).** The Library's flat stack of filter controls is reorganized into a **slim top bar** (search + a **sort dropdown** — field selector only; the asc/desc toggle is a later story), a **Filters button** that carries the active facets inline (`Filters` when nothing is active; `Filters · Quality · Hills · 😃 & up` with a count badge when they are — no separate chip row, the summary truncates on a phone), and a **bottom sheet** holding the facets (scope / category / type / race; the rating *filter* facet was later removed in #532, leaving rating as a sort only). The filter *state* and everything derived from it — what's active, how to summarize it, how resets cascade (category change clears type; scope toggle clears category + type), and the filter pipeline — moved out of `LibraryClient` into a pure, unit-tested `lib/libraryFilters.ts`. Three generic presentational primitives — `SortControl`, `FiltersButton`, `FilterSheet` — render the chrome and carry no business logic, built so **Story 1B reuses them for the Schedule picker**. Behaviour (which workouts show, the two sort options, the count-line text, the resets) is unchanged — a surface reorganization. No schema migration. Spec: `docs/superpowers/specs/2026-10-18-axis-aware-picker-redesign-design.md`.

**Schedule picker → Model C + NBR reskin (#532, Story 1B).** The Schedule "Change workout" picker now adopts the **same** Model C surface verbatim (`SortControl`/`FiltersButton`/`FilterSheet` from 1A — identical chrome to the Library page; only the facets differ) and is **reskinned to the NBR square token system in the same story**, so there's no mixed-skin seam (`components/ScheduleClient.tsx` is grep-clean of `rounded-*`/`bg-accent`/`shadow-sm`). Scope, the type facet, and the All-runs browse pills + borrow explainer moved into the shared bottom sheet; search + sort sit on the slim top bar. (The rating *filter* was dropped from both drawers in the same PR — rating is **sort-only** now, see "Rating → Top rated sort" above.) The **"WORKOUT TYPE" commit box stays at the top** — it sets the week's type for the post, not a filter. The sheet's Type facet is a **browse-only picker** (`All types` + a pill per the run's `availableTypes`): it defaults to the committed week type (marked "(this week)") but lets the leader narrow the browse list to any single type — **without** re-committing the week's post type (`activeType` is untouched; `yourRunBrowseType` is a separate browse-only state reset in lockstep with the other filters). The Filters-button count/summary come from the pure, unit-tested `lib/scheduleFilters.ts`. Behaviour is otherwise unchanged (which workouts are offered, the two sorts, the Currently-planned card, Post/Browse tabs, the All-runs borrow — "Schedule for this week" vs "+ Add to my run", #405/#412 — and the post editor/verify/copy flow). "Clear all" in the sheet matches Library — resets the facets (scope → Your run, category/type) and **preserves** the top-bar sort + search (and leaves the WORKOUT TYPE commit untouched). No schema migration. Out of scope (later stories): the distance slider / Distance sort (#461), the sort-model direction/never-ran changes (Story 2), the Beginner-Friendly → Easy merge (Story 3).

**Beginner-Friendly → Easy merge (#534, Story 3, axis-aware picker redesign).** `Beginner-Friendly` was a redundant run **kind**: `kindToCategory` already mapped both it and `Easy` to the `Easy` library category, so library/picker behaviour was identical — the split survived only at the run level (`runs.kind`) and as a copied NBR-directory category. This story collapses it into `Easy`. **Data:** `scripts/migrate-501.sql` is an idempotent constant `UPDATE runs SET kind='Easy' WHERE kind='Beginner-Friendly'`, and the four previously-`Beginner-Friendly` seed rows in `migrate-446.sql` now seed `Easy` directly (so a fresh replay never reintroduces the kind; 446 runs before 501 and its `WHERE NOT EXISTS` INSERTs no-op on an already-seeded DB). **Vocabulary:** `Beginner-Friendly` dropped from `RUN_KINDS`, `KIND_TO_CATEGORY_MAP`, the `NBRCategory` union, `KIND_TO_NBR_CATEGORY`, and `NBR_CATEGORY_TO_KIND` (`lib/runProfile.ts`). **UI:** removed from the directory category chips (`AllRunsClient`), the run-editor kind list (`RunEditorDrawer`), and `NBRRun.category` (`lib/allRunsData.ts`); those runs now list under **Easy Runs**. No behaviour change beyond the merge — `kindToCategory('Easy')` stays `'Easy'`, `KIND_TO_NBR_CATEGORY['Easy']` stays `'Easy Runs'` — and it touches no picker/library code. The migration is a safe constant UPDATE, so it auto-applies to production + `demo-data` at merge via `sync-demo-schema.yml` (no `refresh-demo.ts` re-fork). Spec: `docs/superpowers/specs/2026-10-18-axis-aware-picker-redesign-design.md`.

**#275** backfilled the pre-existing library into `workout_families`/`workout_variants` via a one-time generate-then-apply script pair with a Lou-reviewed JSON file in between (70/70 rows verified in production); those scripts (`scripts/backfill-generate-review.ts`/`scripts/backfill-apply.ts`) and `lib/backfillGrouping.ts` were deleted in #278 once the backfill was done and confirmed. **#276/#277** rewired every read and write path onto the new schema, and **#278** renamed the now-fully-superseded `workouts` table to `workouts_legacy` (frozen rollback net) and deleted the dead legacy code — see the Data flow section above.
