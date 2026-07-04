# Release Roadmap

Current sprint state and upcoming release intentions for TigerWolves.

---

## Shipped

### Auth Sprint ✓ (2026-06-15)
Clerk authentication, leader-only Plan tab, protected write actions.

### Run Leaders UX Sprint ✓ (2026-06-20)
- Remove Matthew from run leaders (#67)
- Extract postBuilder + Vitest unit tests (#121)
- Select up to two variations in plan picker (#53)
- Store turnaround distance on workout record (#80)
- Playwright E2E regression tests (#120)
- Two-variation Heylo post (#54)
- Override workout type on Plan page (#13)
- Edit existing workout or variation (#70)

### Test Coverage + Wiki ✓ (2026-06-28)
- Strengthen postBuilder fallback assertion + scope vitest to `__tests__/` only (PR #145)
- Add placeholder test + distinct instructions in fallback test (PR #147)
- GitHub Wiki fully built — 8 pages covering both leader and developer personas (#138)

### Pre-DB Sprint — infrastructure ✓ (2026-06-30)
- #149 Investigate and upgrade Clerk tier for staging + MFA — closed
- #133 Add staging environment — closed
- #148 Protect Admin page with auth — closed (PR #150)

### DB Sprint (Epic #82) ✓ (2026-07-04 — epic closed)
**Goal:** Replace Google Sheets with Neon Postgres before scaling to ~30 runners.

| # | Story | Status |
|---|-------|--------|
| #83 | Provision Neon Postgres and define schema | done |
| #84 | Seed DB from Google Sheets | done |
| #85 | Replace Apps Script endpoints with DB queries | done — merged as PR #155, six real bugs found and fixed via `/review` (fake DB transaction, broken cache invalidation, lost error handling, duplicated auth checks, dead code) |
| #86 | Remove Google Sheets / Apps Script dependencies | done — merged as PR #164; `lib/sheets.ts` shim and `scripts/apps-script.gs` deleted, `fetchData` now lives in `lib/db.ts`, `SHEETS_URL` removed from all Vercel envs and the Apps Script deployment archived. `/review` caught `scripts/seed.ts` (kept as historical migration record) still hard-requiring the now-removed `SHEETS_URL` — fixed same session with a clear "retired, do not run" error instead of a confusing crash |

Actual implementation uses raw `@neondatabase/serverless` queries, not Prisma as originally planned — see [DB Migration Plan](DB-Migration-Plan) for the corrected strategy.

### Clerk Production Cutover ✓ (2026-07-03)
- #130 Provision Clerk production instance and migrate leaders — closed, all 6 leaders invited
- #157 Bug: sign-in loop, `auth.protect()` fell back to Clerk's Account Portal — closed (PR #158)
- Separately found and fixed: invalid `CLERK_SECRET_KEY` in Vercel Production (not tied to a specific issue — a live secret misconfiguration, not a code bug)
- #160 Bug: turnaround distance doesn't auto-fill on edit — closed as not-a-bug (the tested workout's instructions were freeform, with no `Main:` label for the parser to key off; working as designed)

---

## In progress / up next

### #159 — Redirect foulox.me apex to tigerwolves.foulox.me
Backlog. Quality-of-life improvement so friends have a shorter URL. `foulox.me` currently serves GoDaddy's default parking page — confirmed safe to overwrite, just needs the DNS + Vercel domain config work.

---

## Planned

### Release 2 — Runner Invite (Epic #101)
**Goal:** Give runners three killer features — see upcoming runs in training context, react to workouts they love, download routes/workouts to Garmin. Get TigerWolves regulars using the app and collect structured feedback.

| # | Story |
|---|-------|
| #165 | Runner access request + approval flow (added 2026-07-04 — **most foundational story in this release**, see below) |
| #151 | Usage analytics + error tracking — named events for library cleanup/scheduling/posting, runner joins, PostHog + Sentry |
| #105 | Smart in-app feedback (Claude-powered) |
| #106 | Runner onboarding tour |
| #107 | Schedule training window context (NYC Marathon countdown) |
| #132 | Runners can react to workouts they like |
| #122 | Garmin watch downloads for routes and workouts — full vision written up for a research spike, see issue |
| #162 | Capture submitter identity on in-app feedback issues — likely simplifies once #165 exists |
| #159 | Redirect foulox.me apex to tigerwolves.foulox.me — friendlier invite URL |

**Planning note (2026-07-04):** Lou is rethinking this release with a customer-obsessed lens rather than working the backlog top-down — see the [planning comment on #101](https://github.com/foulox/tigerwolves/issues/101#issuecomment-4878961695).

**Garmin (#122):** Lou's case is a validated pain point, not a guess — some runners already spend real manual time entering TigerWolves workouts (rest/hard-pace cues) or routes (turn-by-turn) into Garmin by hand; the app doing it for them is the same "easier than the spreadsheet" dynamic that drove the original app's adoption. #122 turned out to be at least two, maybe three distinct capabilities — structured workout only (TigerWolves), route only (most other NBR runs), and both combined (Lou's own marathon long runs, with pace changes tied to distance markers along a specific course) — full vision and open research questions are written up on the issue for a dedicated research spike.

**Usage analytics (#151):** refined 2026-07-04 — Lou's actual priority is named events for **library cleanup** (editing, combining/regrouping into families, turnaround setup), **scheduling runs**, and **posting runs** (Heylo copy) — not a vague "key actions" bucket. None of this is automatic: PostHog only gives page views + session replay for free; every specific action needs an explicit `posthog.capture()` call added at the point in the code where it happens (`app/actions.ts` server actions for most of these, but "posting" is client-side only in `PlanClient.tsx` since there's no server round-trip for the copy button). #151's AC now names the exact events and includes building a small `lib/analytics.ts` helper so future stories have an obvious place to add tracking. A mandatory "Analytics" section for the story template (mirroring Testing/Performance impact) is planned as a *follow-up* once that helper exists — not before, since there'd be no mechanism yet to point stories at. (An earlier incident — not being able to tell if Luis used a shared Heylo link or navigated directly — motivated entry-point tracking in an earlier pass; Lou confirmed 2026-07-04 that's a minor nice-to-have, not a driver of this story.) Sentry (error tracking) is unaffected by this refinement.

**Access control (#165) — new, supersedes the old "no accounts" scope note:** NBR's existing practice only shares route/workout detail with team members who've signed a waiver (enforced today via Heylo access) — this is a real privacy/liability requirement, not a nice-to-have. Checked the live app: the Garmin-relevant `mapLink`/route data is already correctly leader-only (only rendered in the leader-gated Plan tab); Lou confirmed the public Library has no live exposure today since it only contains TigerWolves' non-route workouts. But this becomes a real problem once this release's multi-run expansion (Release 3) adds other runs' actual routes to the Library — #165 needs to land before or alongside that work. #165 is now the most foundational story here: #122's route-download cases, #132's reactions, and #105/#162's feedback attribution can all build on whatever identity model comes out of it rather than each inventing their own. The public Schedule stays fully open with zero friction regardless — this is only about the detail layer beneath it.

---

### Release 3 — Run Series Foundation (Epic #102)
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

### Release 4 — Second Run Onboarding (Epic #103)
**Goal:** Onboard MMER (target). Library governance. Run leader pitch tour.
**Depends on:** Release 3.

| # | Story |
|---|-------|
| #112 | Run Series onboarding flow |
| #113 | Library governance — Draft to Run Library |
| #114 | Cross-run workout browsing |
| #115 | Run leader pitch tour |

---

### Release 5 — Training Context (Epic #104)
**Goal:** Participant declares a race goal; workouts shown in training phase context. First trainer_v1 intersection.
**Depends on:** Release 2 (feedback informs this).

| # | Story |
|---|-------|
| #116 | Participant declares a race goal |
| #117 | Training phase display on schedule entries |
| #118 | "Fits my build" filter on the schedule |
| #119 | Training phase filter in the workout library |

---

## Northstar vision

Runs 2–5 are building toward a participant declaring a race goal and the app framing community runs in terms of their training build (Base / Build / Peak / Taper). Full trainer_v1 intersection is Release 5+.

Key features expected to drive fast participant growth (once DB is solid):
- Multi-week schedule view
- React to / vote on upcoming workouts (#132)
- Download workouts to Garmin watch (#122)
