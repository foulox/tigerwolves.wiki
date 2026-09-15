# Release Roadmap

Current sprint state and upcoming release intentions for TigerWolves.

**Mission:** an app designed to support NBR runs — for the run leaders who plan them and the runners across all of them.

---

<!-- App roadmap cards — parsed by /roadmap page. Use [live], [upcoming], or [vision] prefix on each ## heading. -->

## [live] Now — TigerWolves Participants
You can see the upcoming schedule, browse the full workout library, and react to workouts you love.

## [upcoming] Next — A Second NBR Run
Bring the app to a second NBR run — targeting one focused on getting runners ready for the NYC Marathon. Which specific run is still open.

## [upcoming] Growing — More Runs, More Context
As more runs join, help runners who do more than one see how their week fits together.

## [vision] Horizon
Longer term: more running clubs, training-aware plans, and coach-athlete tools.

---

### Release 3 — Cleanup & Hardening (Epic #231)

Before grooming Release 4's genericization stories, resolving a batch of small-but-real issues so that work starts from a clean state.

| # | Item | Why it's here |
|---|------|----------------|
| #172 | Unified header across all pages, Admin folded into person icon | Auth/leader-badge UI is currently three slightly different implementations (`HeaderAuth`, `LeaderBadge`) across Schedule/Library/Races — unify now so Release 4 only has to make one header multi-run-aware, not three. Full implementation plan in the issue body since 2026-07-06; `ready-to-build` applied, dispatched to build 2026-08-02 |
| ~~#143~~ | ~~Controlled test data for all E2E tests~~ | shipped 2026-08-02 (PR #261) — first GitHub Actions workflow in the repo, `scripts/seed-e2e.ts` fixture data against the staging Neon branch, `.env.test` for local creds. Also fixed `staging` being 44 commits behind `main` (force-pushed to parity) and set up `demo.tigerwolves.foulox.me` as a friendlier public demo path with Restricted mode now enabled on the Development Clerk instance |
| #209 | Visible flag + inline fix for flagged workouts | Groomed 2026-08-02 — full implementation plan in the issue body, mirrors #238's shipped shape (`flagWorkoutIssue`/`fixWorkoutAndClearFlag`, `dbFlagWorkout`/`dbFixWorkoutAndClearFlag`) but keyed by `(name, variation)` not a numeric id, and a 2-state model (flagged/not) instead of races' 3-state (unverified/flagged/verified) since workouts are always leader-authored. `ready-to-build` applied |
| #226 | RPE field data quality audit | #221 flagged one instance of a date/timestamp value where a 1-10 rating belongs — Lou believes this is systemic, not isolated; possibly a Sheets→Postgres migration artifact |
| ~~#227~~ | ~~Fix PostHog instrumentation — reactions + bot filtering, tour funnel~~ | closed 2026-07-28 — Tigerwolves Dashboard built 2026-07-26, Lou confirmed it answers the original questions after checking it throughout the day 2026-07-28. See [PostHog-Events](PostHog-Events#usage-dashboard) |
| ~~#228~~ | ~~Track onboarding tour step-level funnel~~ | closed 2026-07-26, superseded — folded into #227 above rather than tracked separately |
| ~~#229~~ | ~~Remove standalone demo-mode code~~ | shipped 2026-07-28 (PR #252) — deleted the flag, `DemoBanner`, localStorage vote shim, fake vote seeding; CLAUDE.md's stale `Demo:` line removed too. Manual follow-up still open: delete the `demo` git branch/Vercel deployment and its env vars |
| ~~#230~~ | ~~Add app-usage nudge + reaction CTA to Heylo post~~ | shipped 2026-07-21 (PR #232) — wiki previously didn't reflect this, corrected 2026-07-28 |
| ~~#146~~ | ~~Plan-time turnaround prompt~~ | **Closed 2026-08-03, won't-do.** Groomed, then killed: the proposed Plan-time confirm UI turned out redundant with #209's existing "Full edit →" path plus the `[add before posting]` fallback already visible at post time, and the real problem (0 of 51 relevant workouts had turnaround set) is a data-model problem, not a UI gap — became the direct motivation for Epic #271 below instead. Also spun off #279 (bug: 4 workouts post literally the word "Longer" etc. as their entire content — unrelated to turnaround, found during the same audit) |
| #259 | Review which CLAUDE.md/skill tasks should become GitHub Actions | Spawned by #143's grooming 2026-08-01, now that the repo has its first GitHub Actions workflow — not yet groomed (ACs are just "TBD") |
| #234 | Make "How to use this" tour button easier to see | Was already milestone-assigned to Release 3 but missing from this table — added 2026-07-28. Once #233 (tour no longer auto-launches) shipped, this button became the only way anyone finds the tour, so its current low-contrast text-link styling isn't good enough anymore |
| #241 | Surface popular/well-liked workouts during planning | Reactions data (already anonymous, already collected) currently never reaches leaders when they're deciding what to plan next — came out of #227 grooming, ruled out of PostHog scope as a product feature, not an analytics one. Leader-facing only (Schedule tab), no runner-side auth implications |
| ~~#253~~ | ~~Let runners explain why they reacted; leaders can see the notes~~ | **Moved to Data Foundation Sprint 2026-08-03** — grew into Epic #267 (Runner Comments) with child stories #253/#268/#269/#270, big enough to warrant its own milestone rather than living inside Release 3's cleanup batch. See below. |
| ~~#238~~ | ~~Runner-added races with priority classification (A/B/C)~~ | shipped 2026-07-31 (PR #256) — add-a-race, tap-to-tag Target/Tune-Up/Fun priority (KV tally, mirrors `lib/votes.ts`), flag→verify/fix flow. Migration applied to preview/staging/production. Spawned #255 (Claude-assisted verification) as a follow-on and resolved #172's header icon count via its design work |
| #254 | In-app workout preference surveys | Split from #238 2026-07-28 — structurally different data shape/purpose (general preference survey, not tied to race data). Not yet groomed: recurring vs. one-off, who sees results, anonymous vs. login, question format |
| #255 | Claude-assisted race verification & enrichment | Follow-on spawned by #238's build session 2026-07-31 — not yet groomed |
| ~~#257~~ | ~~Track the two missing server events — workout deletion, feedback submission~~ | shipped 2026-08-01 (PR #258) — `workout_deleted` and `feedback_submitted` now fire; also documented the `race_*` events from #238 and fixed the stale #240 bug note on PostHog-Events, all in the same pass |

**#238 does not pull #165 forward — resolved 2026-07-28.** #238's grooming confirmed anonymous, no-login, aggregate-only submission (Lou: "i don't think we need to know it's sam"). #165 (login/approval-gated access) stays deferred to Release 4, justified purely by route/location privacy (see below) — #238 doesn't need it. #254 (in-app surveys, split from #238) still has its own open question about whether it needs login — same anonymity preference applies there by default until its grooming says otherwise.

---

#### Data Foundation Sprint (Epic #271, Epic #267)
**Goal:** Two structurally-similar efforts — the workout library's data model and runner feedback's data model — split out from Release 3's cleanup batch into their own milestone 2026-08-03, since both grew past "small cleanup item" scope.

| # | Item | Why it's here |
|---|------|----------------|
| #271 | Epic: Workout Data Model Rebuild — Structured Family/Variant/Segments | Filed 2026-08-03 during #146 grooming — replaces prose-based `instructions`/`variation` with a normalized `workout_families` → `workout_variants` → `workout_segments` schema plus a semantic layer definition. Motivated directly by #146's turnaround audit (0 of 51 workouts had turnaround set; only 13 of 51 auto-parseable; found `computeTurnaround` reads the wrong field, and 4 rows have label-only `variation` text that breaks posted content) and by #6 (closed) already finding this exact bug class in July, fixed only by hand in the sheet, which didn't survive the Postgres migration. 7 sequenced stories, broken out as issues same day. |
| #267 | Epic: Runner Comments | Filed 2026-08-03 — was tracked under Release 3 via child story #253 alone; moved here once the full epic (#253 foundation → #269 inbox → #268 badges → #270 categorization) made clear this is its own real data-model effort (`reaction_comments`/`comment_archives` tables), not a small Release 3 addition. Companion to #241 (stays in Release 3) — neither blocks the other. |

**Sequencing note:** both epics are motivated by the same instinct — get the underlying data structurally right before Release 4 multiplies how much workout and feedback data exists across more runs. Not formally sequenced against each other yet.

---

#### Release 4 — Run Series Foundation (Epic #102)
**Goal:** Everything hardcoded to TigerWolves becomes per-run-series config.
**Depends on:** DB Sprint (done). **Should wait on:** the Release 3 — Cleanup & Hardening batch above, so these stories are groomed against a complete picture instead of needing a second pass.

| # | Story |
|---|-------|
| #108 | Run Series entity and config |
| #109 | Flexible Heylo post template |
| #110 | Per-event location, route, and bag drop override |
| #111 | Leader rotation schedule |
| #87 | Configurable run leader roster per run |

**Privacy dependency:** once another NBR run's actual routes/locations get added to the shared Workout Library as part of this release, the public `/library` view's currently-unrestricted `Instructions` text field becomes a real privacy problem (see #165, now an unassigned backlog orphan — formerly tracked under Release 2). Confirm #165 has shipped before adding route-revealing content for non-TigerWolves runs to the Library.

---

#### Release 5 — Second Run Onboarding (Epic #103)
**Goal:** Onboard the next NBR run — prioritizing one focused on NYC Marathon training prep. Which specific run fits that isn't decided yet (previously assumed MMER by default; that's no longer settled). Library governance. Run leader pitch tour.
**Depends on:** Release 4.

| # | Story |
|---|-------|
| #112 | Run Series onboarding flow |
| #113 | Library governance — Draft to Run Library |
| #114 | Cross-run workout browsing |
| #115 | Run leader pitch tour |

**Open architecture question — runners who do both runs:** moved here from #231 (2026-08-03) — not accounted for anywhere in this epic as currently scoped (identity across runs, reactions/flags carrying over, whether the onboarding tour repeats per-run). Worth resolving before this epic is groomed in detail, since it's the release where a runner could actually be in two runs at once.

---

#### Release 6 — Training Context (Epic #104)
**Goal:** Participant declares a race goal; workouts shown in training phase context. First trainer_v1 intersection.
**Depends on:** Release 2 (feedback informs this).

| # | Story |
|---|-------|
| #116 | Participant declares a race goal |
| #117 | Training phase display on schedule entries |
| #118 | "Fits my build" filter on the schedule |
| #119 | Training phase filter in the workout library |

---

### Vision

An app designed to support NBR runs — for the run leaders who plan them and the runners across all of them. Releases 2–6 build toward that: one run today, a second run next (picked for NYC Marathon relevance), then more runs with runners who do more than one seeing their whole week in one place, eventually training-aware plans tied to a declared race goal. Also still wanted, not yet tracked as an issue: a multi-week schedule view.

Beyond NBR: other running clubs, full trainer_v1 intersection.

---

### Shipped

#### Release 2 — Runner Invite ✓ (Epic #101, closed 2026-07-26 — active v1 sequence complete 2026-07-12)
**Goal:** Give runners two killer features — see upcoming runs in training context, and react to workouts they love. Get TigerWolves regulars using the app and collect structured feedback. (Garmin was a planned third feature — dropped 2026-07-04, see below; resolved without any app code.)

| # | Story | Status |
|---|-------|--------|
| #151 | Usage analytics + error tracking | shipped 2026-07-06 (PR #168) |
| #162 | Capture submitter identity on in-app feedback issues | shipped 2026-07-07 (PR #173); along the way found and fixed #179 (feedback issues never linked to the Running Apps project board — PR #180) |
| #201 | Store chosen variation(s) when setting a plan | shipped 2026-07-10 (PR #202) — prerequisite for #170, see ADR-007 |
| #170 | Expand workout details from Schedule tab | shipped 2026-07-10 (PR #203) — see ADR-008 |
| #132 | Runners can react to workouts they like | shipped 2026-07-12 (PR #204) |
| #205 | Flag a workout for data correction | shipped 2026-07-12 (PR #211) — added to active sequence 2026-07-12, ships before the tour so runners can report bad data before onboarding funnels them in |
| #106 | Runner onboarding tour | shipped 2026-07-12 (PR #214) |
| ~~#210~~ | ~~Demo environment for external beta feedback~~ | shipped 2026-07-12 (PR #217), but never fully set up (Neon branch/env vars/dev Clerk account never done) — now being reversed (#229): staging replaces this instead |
| #218 | Add flag-a-workout to onboarding tour + What's New | shipped 2026-07-12 (PR #219) |
| ~~#122~~ | ~~Garmin watch downloads~~ | closed 2026-07-04, split into #166/#167, both closed, no app code needed for either |
| ~~#159~~ | ~~Redirect foulox.me apex to tigerwolves.foulox.me~~ | closed 2026-07-19, won't-do — when the app expands to other NBR runs, NBR itself may want its own domain rather than continuing under Lou's personal `foulox.me`; not worth building a redirect that likely gets replaced |

**Closed out 2026-07-26** with 3 items still unshipped — rather than leave them parked inside a closed release implying they were part of its scope, they've been unassigned from the milestone and are now unhomed backlog orphans, to be re-groomed into whichever future release fits when picked back up:
- **#165** Runner access request + approval flow — deferred not abandoned, see the access-control note below; must land before/alongside Release 4 adding another run's real routes to the shared Library
- **#105** Smart in-app feedback (Claude-powered) — paused, needs grooming
- **#107** Schedule training window context (NYC Marathon countdown) — paused, needs grooming

**Planning note (2026-07-04) — resolved 2026-07-05:** Lou was rethinking this release with a customer-obsessed lens after Garmin dropped out as a weekly-engagement hook, questioning whether "Runner Invite" was even the right release to pursue — see the [original planning comment on #101](https://github.com/foulox/tigerwolves/issues/101#issuecomment-4878961695). **Resolution:** rather than building the full #165 access/approval model first, Lou shipped a lightweight v1 — tell participants the app exists for seeing upcoming runs, collect feedback in-app, and watch actual usage (#151) before investing further. #165's heavier access-control model stays deferred until there's real signal it's needed. See [ADR-006](Architecture-Decisions#adr-006-release-2-narrowed-to-a-lightweight-v1-before-the-full-access-model-2026-07-05).

**Garmin (#122, closed) — resolved without building anything:** split into #166 (routes) and #167 (structured workouts), both closed 2026-07-04. Routes: Strava's existing Garmin course sync already does this end-to-end — each runner opts in individually, zero app code. Structured workouts: no viable automated push exists without Garmin Developer Program approval (closed to new applicants); every workaround was tested and rejected — see #122's comment history.

**Access control (#165):** NBR's existing practice only shares route/workout detail with waiver-signed team members (enforced today via Heylo access) — a real privacy/liability requirement, not a nice-to-have. The public Library has no live exposure today since it only contains TigerWolves' non-route workouts. This becomes a real problem once Release 4 adds another run's actual routes to the shared Library — **#165 needs to land before or alongside that work.** The public Schedule stays fully open with zero friction regardless — this is only about the detail layer beneath it.

**Usage read after launch (2026-07-19):** first read of PostHog data post-launch is unreliable — pre-announcement baseline showed ~20 "users" against ~7 real humans, and reactions (#132) appear barely used (as far as Lou can tell, he's the only one who's clicked one). Root-caused to real instrumentation gaps, not just low engagement — see #227 (no named reaction event, no bot/internal-traffic filtering) and #228 (no tour-funnel visibility, so "is the tour too heavy" can't be answered from data yet) in the cleanup batch above.

---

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
