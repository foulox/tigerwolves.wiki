# Release Roadmap

Current sprint state and upcoming release intentions for TigerWolves.

---

<!-- App roadmap cards — parsed by /roadmap page. Use [live], [upcoming], or [vision] prefix on each ## heading. -->

## [live] Now — TigerWolves Participants
You can see the upcoming schedule, browse the full workout library, and react to workouts you love.

## [upcoming] Next — A Second NBR Run
Bring the app to a second NBR run, with its own name, meeting spot, and leaders.

## [upcoming] Growing — More Runs, More Context
As more runs join, help runners who do more than one see how their week fits together.

## [vision] Horizon
Longer term: more running clubs, training-aware plans, and coach-athlete tools.

---

### Shipped

#### Auth Sprint ✓ (2026-06-15)
Clerk authentication, leader-only Plan tab, protected write actions.

#### Run Leaders UX Sprint ✓ (2026-06-20)
- Remove Matthew from run leaders (#67)
- Extract postBuilder + Vitest unit tests (#121)
- Select up to two variations in plan picker (#53)
- Store turnaround distance on workout record (#80)
- Playwright E2E regression tests (#120)
- Two-variation Heylo post (#54)
- Override workout type on Plan page (#13)
- Edit existing workout or variation (#70)

#### Test Coverage + Wiki ✓ (2026-06-28)
- Strengthen postBuilder fallback assertion + scope vitest to `__tests__/` only (PR #145)
- Add placeholder test + distinct instructions in fallback test (PR #147)
- GitHub Wiki fully built — 8 pages covering both leader and developer personas (#138)

#### Pre-DB Sprint — infrastructure ✓ (2026-06-30)
- #149 Investigate and upgrade Clerk tier for staging + MFA — closed
- #133 Add staging environment — closed
- #148 Protect Admin page with auth — closed (PR #150)

#### DB Sprint (Epic #82) ✓ (2026-07-04 — epic closed)
**Goal:** Replace Google Sheets with Neon Postgres before scaling to ~30 runners.

| # | Story | Status |
|---|-------|--------|
| #83 | Provision Neon Postgres and define schema | done |
| #84 | Seed DB from Google Sheets | done |
| #85 | Replace Apps Script endpoints with DB queries | done — merged as PR #155, six real bugs found and fixed via `/review` (fake DB transaction, broken cache invalidation, lost error handling, duplicated auth checks, dead code) |
| #86 | Remove Google Sheets / Apps Script dependencies | done — merged as PR #164; `lib/sheets.ts` shim and `scripts/apps-script.gs` deleted, `fetchData` now lives in `lib/db.ts`, `SHEETS_URL` removed from all Vercel envs and the Apps Script deployment archived. `/review` caught `scripts/seed.ts` (kept as historical migration record) still hard-requiring the now-removed `SHEETS_URL` — fixed same session with a clear "retired, do not run" error instead of a confusing crash |

Actual implementation uses raw `@neondatabase/serverless` queries, not Prisma as originally planned — see [DB Migration Plan](DB-Migration-Plan) for the corrected strategy.

#### Clerk Production Cutover ✓ (2026-07-03)
- #130 Provision Clerk production instance and migrate leaders — closed, all 6 leaders invited
- #157 Bug: sign-in loop, `auth.protect()` fell back to Clerk's Account Portal — closed (PR #158)
- Separately found and fixed: invalid `CLERK_SECRET_KEY` in Vercel Production (not tied to a specific issue — a live secret misconfiguration, not a code bug)
- #160 Bug: turnaround distance doesn't auto-fill on edit — closed as not-a-bug (the tested workout's instructions were freeform, with no `Main:` label for the parser to key off; working as designed)

---

### In progress / up next

#### #159 — Redirect foulox.me apex to tigerwolves.foulox.me
Backlog. Quality-of-life improvement so friends have a shorter URL. `foulox.me` currently serves GoDaddy's default parking page — confirmed safe to overwrite, just needs the DNS + Vercel domain config work.

---

### Planned

#### Release 2 — Runner Invite (Epic #101)
**Goal:** Give runners two killer features — see upcoming runs in training context, and react to workouts they love. Get TigerWolves regulars using the app and collect structured feedback. (Garmin was a planned third feature — dropped 2026-07-04, see below; resolved without any app code.)

| # | Story |
|---|-------|
| #151 | Usage analytics + error tracking — **active v1, shipped 2026-07-06 (PR #168).** Anonymous unique-visitor count + named event tracking (PostHog) and error tracking (Sentry). Deliberately no `posthog.identify()` — stays anonymous even after #162 ships. |
| #162 | Capture submitter identity on in-app feedback issues — **active v1, shipped 2026-07-07 (PR #173).** Clerk identity for signed-in leaders, optional Name/Email fields on the form for anonymous visitors. No accounts, no approval flow, no link to #151. Along the way, found and fixed #179 (feedback issues were never linked to the Running Apps project board — PR #180, merged 2026-07-07). |
| #201 | Store chosen variation(s) when setting a plan — **prerequisite for #170, filed + built 2026-07-10 (PR #202).** Adds `selected_variations TEXT[]` to the schedule table so #170 can do an exact lookup and show two options when the leader chose both Standard + Longer. See ADR-007. |
| #170 | Expand workout details from Schedule tab — **active v1, blocked by #201.** Groomed 2026-07-10: fields list locked (reason, distTime, instructions, lapStructure, energySystem, hrZone, rpe, trainingPhases, raceTypes, author); button renamed "Plan week →" (see ADR-008); tests spec'd (Vitest unit + Playwright E2E). Ready to branch once #201 merges. |
| #132 | Runners can react to workouts they like — **active v1, ships after #170.** Moved from paused into active sequence 2026-07-10 — reactions need the expanded detail view (#170) to be in place first. Ships before #106 (onboarding tour). |
| #106 | Runner onboarding tour — **active v1, ships last.** Already fully groomed with an implementation plan from an earlier session; confirmed 2026-07-05 it matches the goal as-is. |
| #165 | Runner access request + approval flow — **deferred, not abandoned.** See planning resolution below. |
| #105 | Smart in-app feedback (Claude-powered) — paused, not being groomed further right now |
| #107 | Schedule training window context (NYC Marathon countdown) — paused, not being groomed further right now |
| ~~#122~~ | ~~Garmin watch downloads~~ — **closed 2026-07-04, split into #166/#167, both closed, no app code needed for either.** |
| #159 | Redirect foulox.me apex to tigerwolves.foulox.me — friendlier invite URL, paused with the rest of the backlog above |

**Planning note (2026-07-04) — resolved 2026-07-05:** Lou was rethinking this release with a customer-obsessed lens after Garmin dropped out as a weekly-engagement hook, questioning whether "Runner Invite" was even the right release to pursue — see the [original planning comment on #101](https://github.com/foulox/tigerwolves/issues/101#issuecomment-4878961695). **Resolution:** rather than building the full #165 access/approval model first, Lou is shipping a lightweight v1 — tell participants the app exists for seeing upcoming runs, collect feedback in-app, and watch actual usage (#151) before investing further. #165's heavier access-control model is deferred until there's real signal that it's needed, not shelved indefinitely. See [ADR-006](Architecture-Decisions#adr-006-release-2-narrowed-to-a-lightweight-v1-before-the-full-access-model-2026-07-05) for the full reasoning.

**Garmin (#122, closed) — resolved without building anything:** split into #166 (routes) and #167 (structured workouts), both closed 2026-07-04 after a real research spike. Routes: Strava's existing Garmin course sync already does this end-to-end (confirmed on a real device) — each runner opts in individually, zero app code. Structured workouts: no viable automated push exists without a Garmin Developer Program approval (closed to new applicants, business-only when open); every workaround (FIT file + USB, Connect IQ custom app, reverse-engineered API requiring the runner's raw password) was tested and rejected for concrete reasons — see #122's comment history for the full trail. Release Goal above updated to drop Garmin as a planned feature.

**Usage analytics (#151):** refined 2026-07-04 — Lou's actual priority is named events for **library cleanup** (editing, combining/regrouping into families, turnaround setup), **scheduling runs**, and **posting runs** (Heylo copy) — not a vague "key actions" bucket. None of this is automatic: PostHog only gives page views + session replay for free; every specific action needs an explicit `posthog.capture()` call added at the point in the code where it happens (`app/actions.ts` server actions for most of these, but "posting" is client-side only in `PlanClient.tsx` since there's no server round-trip for the copy button). #151's AC now names the exact events and includes building a small `lib/analytics.ts` helper so future stories have an obvious place to add tracking. A mandatory "Analytics" section for the story template (mirroring Testing/Performance impact) is planned as a *follow-up* once that helper exists — not before, since there'd be no mechanism yet to point stories at. (An earlier incident — not being able to tell if Luis used a shared Heylo link or navigated directly — motivated entry-point tracking in an earlier pass; Lou confirmed 2026-07-04 that's a minor nice-to-have, not a driver of this story.) Sentry (error tracking) is unaffected by this refinement.

**Access control (#165) — new, supersedes the old "no accounts" scope note:** NBR's existing practice only shares route/workout detail with team members who've signed a waiver (enforced today via Heylo access) — this is a real privacy/liability requirement, not a nice-to-have. Checked the live app: the Garmin-relevant `mapLink`/route data is already correctly leader-only (only rendered in the leader-gated Plan tab); Lou confirmed the public Library has no live exposure today since it only contains TigerWolves' non-route workouts. But this becomes a real problem once this release's multi-run expansion (Release 3) adds other runs' actual routes to the Library — #165 needs to land before or alongside that work. #165 is now the most foundational story here: #122's route-download cases, #132's reactions, and #105/#162's feedback attribution can all build on whatever identity model comes out of it rather than each inventing their own. The public Schedule stays fully open with zero friction regardless — this is only about the detail layer beneath it.

---

#### Release 3 — Run Series Foundation (Epic #102)
**Goal:** Everything hardcoded to TigerWolves becomes per-run-series config.
**Depends on:** DB Sprint.

| # | Story |
|---|-------|
| #108 | Run Series entity and config |
| #109 | Flexible Heylo post template |
| #110 | Per-event location, route, and bag drop override |
| #111 | Leader rotation schedule |
| #87 | Configurable run leader roster per run |

**Privacy dependency (noted 2026-07-04):** once other NBR runs' actual routes/locations get added to the shared Workout Library as part of this release, the public `/library` view's currently-unrestricted `Instructions` text field becomes a real privacy problem (see Release 2's #165). Confirm #165 has shipped before adding route-revealing content for non-TigerWolves runs to the Library.

---

#### Release 4 — Second Run Onboarding (Epic #103)
**Goal:** Onboard MMER (target). Library governance. Run leader pitch tour.
**Depends on:** Release 3.

| # | Story |
|---|-------|
| #112 | Run Series onboarding flow |
| #113 | Library governance — Draft to Run Library |
| #114 | Cross-run workout browsing |
| #115 | Run leader pitch tour |

---

#### Release 5 — Training Context (Epic #104)
**Goal:** Participant declares a race goal; workouts shown in training phase context. First trainer_v1 intersection.
**Depends on:** Release 2 (feedback informs this).

| # | Story |
|---|-------|
| #116 | Participant declares a race goal |
| #117 | Training phase display on schedule entries |
| #118 | "Fits my build" filter on the schedule |
| #119 | Training phase filter in the workout library |

---

### Northstar vision

Runs 2–5 are building toward a participant declaring a race goal and the app framing community runs in terms of their training build (Base / Build / Peak / Taper). Full trainer_v1 intersection is Release 5+.

Key features expected to drive fast participant growth (once DB is solid):
- Multi-week schedule view
- React to / vote on upcoming workouts (#132)
- ~~Download workouts to Garmin watch (#122)~~ — resolved 2026-07-04 without app code (Strava course sync for routes; workout push blocked on Garmin's Developer Program)
