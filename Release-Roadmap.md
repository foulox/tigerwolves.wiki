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

---

## In progress / up next

### Pre-DB Sprint — infrastructure
Must complete before DB Sprint begins.

| # | Story | Status |
|---|-------|--------|
| #149 | Investigate and upgrade Clerk tier for staging + MFA | backlog |
| #133 | Add staging environment | backlog, blocked by #149 |
| #148 | Protect Admin page with auth | backlog |

---

### DB Sprint (Epic #82) — next major release
**Goal:** Replace Google Sheets with Vercel Postgres (Neon) before scaling to ~30 runners.

| # | Story | Status |
|---|-------|--------|
| #83 | Provision Vercel Postgres (Neon) and define schema | needs grooming |
| #84 | Seed DB from Google Sheets | needs grooming, blocked by #83 |
| #85 | Replace Apps Script endpoints with DB queries | needs grooming, blocked by #84 |
| #86 | Remove Google Sheets / Apps Script dependencies | needs grooming, blocked by #85 |

See [DB Migration Plan](DB-Migration-Plan) for full strategy.

---

## Planned

### Release 2 — Participant Invite (Epic #101)
**Goal:** Get TigerWolves regulars using the app and collect structured feedback.

| # | Story |
|---|-------|
| #105 | Smart in-app feedback (Claude-powered) |
| #106 | Participant onboarding tour |
| #107 | Schedule training window context (NYC Marathon countdown) |
| #132 | Participants can react to workouts they like |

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
