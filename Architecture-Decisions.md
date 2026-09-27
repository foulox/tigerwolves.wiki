# Architecture Decisions

## ADR-001 — Database Migration Strategy (2026-06-20)

**Context:** TigerWolves currently uses Google Sheets via Apps Script as its data store. Scaling to ~30 runners requires a proper database. The existing Sheets data has inconsistencies: missing turnaround points, abbreviation variations, workouts that should be merged, incomplete variations.

**Decision:** Three-phase migration approach:

1. **Pre-migration schema cleanup** — targeted normalization to answer schema design questions (canonical field names, abbreviations → enums, variation model). Done in Sheets before migration.
2. **ETL seed script** — the seed script (issue #84) doubles as the cleanup layer. Remaining normalization happens here as data is imported into Postgres.
3. **Post-migration review tooling** — full workout merge/review UI built as an in-app feature after DB is live. The DB gives better tooling for this than Sheets ever could.

**Consequences:**
- Schema is designed around clean data — avoids locking in messy Sheets structure
- Seed script (#84) is more complex but eliminates a separate cleanup pass
- Review/merge workflow becomes a product feature, not a one-time ops task

---

## ADR-003 — Database: Neon directly, free tier (2026-06-28)

**Context:** The DB Sprint requires a Postgres database. Vercel offers a database integration that routes to Neon under the hood. Lou is on the lowest Vercel paid tier.

**Decision:** Use Neon (neon.tech) directly rather than through the Vercel integration. Start on Neon's free tier (1 project, 0.5 GB storage, 10 compute hours/month). Upgrade if usage exceeds free tier limits as participant count grows.

**Consequences:**
- Simpler billing — Neon's free tier is separate from Vercel spend
- No lock-in to Vercel's database abstraction layer
- Free tier is expected to be sufficient at ~30 users; monitor after launch
- ~~Prisma connects directly to Neon's connection string — no Vercel-specific SDK needed~~ **Superseded, see amendment below.**

### ADR-003 amendment (2026-07-03) — Prisma was never adopted

**Context:** #85 (replace Apps Script endpoints with DB queries) shipped using `@neondatabase/serverless`'s raw tagged-template SQL directly in `lib/db.ts`, not Prisma.

**Decision:** Keep the direct-SQL approach rather than retrofitting Prisma. It's a small, well-understood query surface (4 tables, no complex joins), and Prisma would add a build step and generated-client dependency for limited benefit at this scale.

**Consequences:**
- No ORM — queries are raw SQL strings via tagged templates, type safety comes from manually-written row-mapping functions in `lib/db.ts`
- `dbRegroupFamily`'s multi-statement update must use the driver's `sql.transaction([...])` API for real atomicity — a hand-rolled `BEGIN`/`UPDATE`/`COMMIT` across separate `sql\`...\`` calls does **not** work, because Neon's serverless HTTP driver executes each tagged-template call as an independent one-shot request with no shared session (found and fixed during `/review` of PR #155)
- The originally-planned normalized schema (`RunSeries`, `WorkoutVariation` as separate tables) was also not built — see [DB Migration Plan](DB-Migration-Plan#schema-as-shipped-2026-07-03) for what actually shipped and its implications for Release 3

---

## ADR-002 — Staging Environment (2026-06-20, implemented 2026-06-30)

**Context:** Merging to `main` auto-deploys to production (tigerwolves.vercel.app). At 6 users this is acceptable; at 30+ it creates risk.

**Decision:** Add a `staging` branch connected to a Vercel preview deployment before user count reaches ~30. Tracked in issue #133 (closed).

**Consequences:** PRs can be smoke-tested on staging before promoting to `main`. See ADR-004 for how database isolation on staging actually works.

**Superseded by epic #422 / #429 (2026-09-19):** the standalone `staging` environment was retired. Over time "staging" became three fused things — a demo host, the `staging` git branch that fed it, and the auto-provisioned E2E-wipe Neon branch — the root cause behind #346/#376/#415. #422 gave the demo its own first-class Vercel project (deploying from `main`) and #429 tore down the `staging` git branch, its Vercel deployment, and `ff-staging.yml`. Per-PR Preview deployments (ADR-004's real isolation mechanism) remain the way PRs are smoke-tested; there is no separate `staging` deployment anymore.

---

## ADR-004 — Staging database isolation via Neon's Vercel integration (2026-07-03)

**Context:** Before smoke-testing PR #155's write paths (add/edit/delete workout) on staging, it looked like `DATABASE_URL` was a single shared value across Preview and Production in `vercel env ls` — raising a real concern that testing on staging could corrupt production data.

**Decision:** No action needed — Neon's native Vercel integration already auto-provisions an isolated database branch per git branch for Preview deployments, named `preview/<branch-name>` (e.g. `preview/staging`). `vercel env ls` shows one `DATABASE_URL` *name* because the integration dynamically resolves it to a different actual connection string per deployment; this isn't visible via a simple env var listing.

**Verified, not assumed:** inserted a uniquely-named row directly into the `preview/staging` Neon branch, confirmed it did not appear in `main`, then deleted it. Confirmed genuinely separate databases before trusting the assumption.

**Consequences:**
- Staging is safe to test destructive operations against (add/edit/delete/regroup) without risk to production data
- Don't infer database isolation (or lack of it) from `vercel env ls` alone — check actual Neon branches (`neonctl branches list --project-id <id>`) if this matters again
- This pattern will matter again for any future preview/branch database work — the isolation is automatic and free, no manual per-branch provisioning needed

**Superseded by #429 (2026-09-19):** the `preview/staging` Neon branch this ADR describes was renamed **`test-data`** (same branch `br-tiny-darkness-at3q6q1y`, host `ep-fragrant-sunset` — a Neon branch rename doesn't change the compute host) and now serves only the automated E2E/CI wipe-and-reseed, not a `staging` deployment. Per-PR Preview branches are still auto-provisioned and isolated exactly as described here; the durable demo is no longer served via a `gitBranch=staging` `DEMO_DATABASE_URL` override (retired) but by its own Vercel project reading `demo-data` directly. See Architecture-Overview → databases.

---

## ADR-005 — Clerk `signInUrl` belongs in `proxy.ts`, not env vars (2026-07-03)

**Context:** #157 — `auth.protect()` in `proxy.ts` was redirecting unauthenticated visits to protected routes (`/plan`, `/admin`) to Clerk's hosted Account Portal instead of the app's own `/sign-in` page, causing a sign-in loop. The app already had a custom `/sign-in` page; `auth.protect()` just didn't know about it.

**Decision:** Hardcode `signInUrl: '/sign-in'` as a `clerkMiddleware()` option in `proxy.ts`, rather than setting `NEXT_PUBLIC_CLERK_SIGN_IN_URL` as a Vercel environment variable (which was the first fix attempted and technically works, since `<ClerkProvider>` and `clerkMiddleware()` both fall back to that env var — but only `clerkMiddleware()`'s own config, read server-side via `proxy.ts`, actually matters for this specific bug).

**Consequences:**
- Single source of truth lives in git, not in a manually-managed Vercel dashboard value — removes the exact class of failure that caused this bug (a value that was supposed to exist but didn't)
- `<ClerkProvider>` in `app/layout.tsx` needs no `signInUrl` prop at all — nothing in the codebase uses `useClerk`/`redirectToSignIn`/`<SignInButton>`, so it was never actually consuming that config
- `/sign-in` is a fixed, unchanging app route — there's no reason for it to vary by environment, so it doesn't need to be an env var in the first place
- **Separately found in the same investigation:** an invalid `CLERK_SECRET_KEY` in Vercel Production was also blocking sign-in completion — a live secret misconfiguration, unrelated to this architectural fix. Worth remembering these can compound: fixing the redirect bug alone wasn't sufficient to restore working sign-in.

---

## ADR-006 — Release 2 narrowed to a lightweight v1 before the full access model (2026-07-05)

**Context:** Losing Garmin as a concrete weekly-engagement hook (#122, resolved 2026-07-04 without app code) led Lou to question the core premise of Release 2 — is there even a point to letting participants/runners join the app, given real usage today is roughly one leader per week on their rotation turn? This was raised as an open strategic question at the end of the 2026-07-04 session, gating further grooming of #105/#106/#107/#132/#159/#162.

**Decision:** Rather than resolving the question by building #165's full runner-access-request-and-approval model first, ship a lightweight v1 instead: tell TigerWolves regulars the app exists for seeing upcoming runs, collect feedback in-app, and watch actual usage before investing further. The v1 is three stories:
- #151 — usage analytics (PostHog, anonymous unique-visitor counts only) + error tracking (Sentry)
- #106 — runner-first onboarding tour so participants know what the app is for
- #162 — lightweight, optional name/email capture on feedback submissions (not a login, not an account)

#165 (full access-request/approval flow, gating route/workout detail behind leader-approved membership) is **deferred, not abandoned** — it remains the right answer for the real privacy/liability requirement it addresses (NBR's waiver-gated route sharing), but that need only bites once Release 3 adds other runs' actual routes to the shared Library. There's no reason to build it before then just to unblock a release-scope debate. #105, #107, #132, and #159 are paused (not being groomed further) until the v1 ships and Lou has real usage signal to decide whether to keep pushing on runner-facing features at all.

**Consequences:**
- #151 and #162 are deliberately decoupled — no `posthog.identify()`, no linking a feedback submitter's name/email into analytics. Anonymous usage counts stay anonymous even after #162 ships; a real name only ever surfaces as a one-off attribution line on that specific GitHub issue.
- The "is Runner Invite the right release" question isn't answered yet — it's deferred to real data. Once #151/#106/#162 have been live long enough to show actual participant usage, that data (not more debate) should settle whether to keep building toward #165, #105, #107, #132, #159, or reshape the release.
- Release 3's dependency on #165 (noted in that release's section above) still holds — #165 must ship before other runs' real routes reach the shared Library, regardless of how the Release 2 question resolves.

---

## ADR-007 — `selected_variations TEXT[]` for schedule variation storage (2026-07-10)

**Context:** The `schedule` table stored only `workout_name TEXT` when a leader set the weekly plan. The chosen variation was discarded at save time. This meant any downstream view (e.g. Schedule detail expansion, #170) had to guess which variation was scheduled — by convention `.find()` on name, returning the base/Standard row regardless of what the leader actually picked. For two-selection cases (Standard + Longer), participants had no way to know two options existed.

Two schema approaches were considered:
- Numbered columns: `workout_variation TEXT`, `workout_variation_2 TEXT` — simple but bakes a cap (2) into the schema; requires a second migration if the UI ever allows 3 selections
- Array: `selected_variations TEXT[] NOT NULL DEFAULT '{""}'` — naturally expresses "zero or more chosen variations from this workout family"; no cap; maps directly to `sorted.map(w => w.variation)` in `handleSetPlan`

**Decision:** Use `selected_variations TEXT[]`. Encoding: `['']` = standalone or base-only (empty string is the base row's `variation` field), `['', 'Longer — 6×4min @ LT']` = Standard + Longer both selected. The UI already enforces at most 2 selections from the same family (`handleSelect` in `PlanClient.tsx`) so the array won't grow unboundedly in practice, but the schema doesn't need to care.

**Consequences:**
- `ScheduleEntry` type gains `selectedVariations: string[]`; `fetchSchedule`, `dbSetScheduleWorkout`, `setPlanWorkout`, and `handleSetPlan` all updated in #201 (PR #202)
- Existing rows default to `['']` via `DEFAULT '{""}' ` on the migration — safe; no backfill needed
- #170 (Schedule detail expansion) can now do an exact lookup: `workouts.find(w => w.name === entry.workoutName && w.selectedVariations.includes(w.variation))`, and can show a two-panel split when `selectedVariations.length === 2`
- If the UI ever allows 3+ selections, the schema handles it without migration

---

## ADR-008 — "Plan week →" as the schedule card action label (2026-07-10)

> **UPDATE (#356, 2026-09-14):** the label is now **"Edit schedule →"** targeting **`/schedule?week=N`** — see the "Superseded in part" amendment at the end of this ADR. The original decision below is retained for context; don't read it in isolation.

**Context:** #170 (Schedule detail expansion) adds two distinct interactions to each Schedule card: (1) tap the card body to expand inline workout detail, and (2) a button to navigate to the weekly planner for that specific week. The existing codebase uses "Edit" as a label in two different places with different destinations — `WorkoutDetail` in `PlanClient.tsx` uses "Edit" to go to `/library/edit` (the workout definition editor), while the new Schedule card button goes to `/plan?week={i}` (the weekly planner).

**Decision:** Label the Schedule card's planner navigation button **"Plan week →"**, not "Edit". Shown to all users (signed-in and signed-out) since there's no reliable way to detect leaders before auth. Signed-out users hit the Clerk redirect and return to the right week after authenticating.

**Consequences:**
- Removes ambiguity between two "Edit" destinations at a glance
- The label communicates the action (plan this week's run) rather than a generic CRUD operation
- `WorkoutDetail` inside `PlanClient.tsx` retains its own "Edit" label to `/library/edit` — the two are now visually and semantically distinct

**Superseded in part by #356 (2026-09-14):** the schedule card's planner-navigation label is now **"Edit schedule →"** (not "Plan week →"), and its target is `/schedule?week=N` (not `/plan?week=N`). The three-surface rename retired the leader "Plan" tab in favor of "Schedule", which made "Plan week →" ambiguous. Code identities in this ADR were also renamed: the per-run card `ScheduleCard.tsx` → `GroupRunCard.tsx`, and the leader authoring component `PlanClient.tsx` → `ScheduleClient.tsx`. The original decision (distinct label, shown to all users, survives the Clerk redirect) still holds; only the wording and route changed.

