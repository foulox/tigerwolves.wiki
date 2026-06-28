# Product Roadmap

Where TigerWolves is going and why. This is a living document — updated as priorities shift.

For technical detail on each release, see the [Release Roadmap](Release-Roadmap) (developer-focused, issue-level).

---

## Northstar vision

A run club member opens the app before Tuesday and sees their workout in the context of their full training build — not just "here's the hill workout this week" but "this hill workout fits your peak phase, 6 weeks out from your marathon." Community runs become part of a personal training plan.

Getting there requires a solid foundation first: a real database, configurable run series, and a growing participant base giving feedback.

---

## Current known limitations

These are gaps leaders and participants will hit today. All are on the roadmap.

| Limitation | Status |
|-----------|--------|
| Run leader roster and rotation order are hardcoded in source code — joining, leaving, or reordering requires a code change | Planned — [#87](https://github.com/foulox/tigerwolves/issues/87), Release 3 |
| Turnaround point must be set manually in the library — if not set, the post shows `[add before posting]` with no prompt | Planned — [#146](https://github.com/foulox/tigerwolves/issues/146) |
| Admin page has no login protection — anyone who knows the URL can reach it | Planned — [#148](https://github.com/foulox/tigerwolves/issues/148) |
| No staging environment — every merge goes straight to production | Planned — [#133](https://github.com/foulox/tigerwolves/issues/133), blocked by #149 |
| Data lives in Google Sheets — no relational queries, no history, no concurrent writes | In progress — DB Sprint [#82](https://github.com/foulox/tigerwolves/issues/82) |
| Clerk free tier may not support staging environment + MFA + authenticated E2E tests | Investigating — [#149](https://github.com/foulox/tigerwolves/issues/149) |

---

## What's shipping next

### DB Sprint
Move TigerWolves off Google Sheets and onto Vercel Postgres (Neon). This is the gating release — the features participants actually want (reactions, multi-week view, Garmin downloads) all need a real database to work well.

**Why now:** At ~8 users the Sheets approach is fine. At 30+ runners reacting to workouts and viewing their history, it breaks down.

See [DB Migration Plan](DB-Migration-Plan) for the full strategy.

---

## Planned releases

### Release 2 — Participant Invite
**Goal:** Get TigerWolves regulars using the app and collect structured feedback.

- Smart in-app feedback powered by Claude — ask participants what's working
- Participant onboarding tour — first-visit walkthrough of the app
- NYC Marathon countdown context on the schedule
- Workout reactions — participants can like or vote on workouts

---

### Release 3 — Run Series Foundation
**Goal:** Everything hardcoded to TigerWolves becomes configurable, so other NBR runs (MMER, Mourning Doves, Helkatz) can use the app.

- Run Series entity — name, day, meeting location, Heylo template all per-run
- Configurable run leader roster — editable in the app, no code change needed
- Per-event overrides — location, route, bag drop on a specific date
- Flexible Heylo post template — variables like `{{leader}}`, `{{location}}`, `{{workout_name}}`
- Leader rotation schedule

**Why this matters:** TigerWolves is one of 5+ NBR runs that could benefit from this app. Run Series Foundation is what makes expansion possible without rebuilding anything.

---

### Release 4 — Second Run Onboarding
**Goal:** Onboard MMER (the Monday easy/medium run) as the first second run group.

- Run Series onboarding flow for new run leaders
- Library governance — workout draft state before publishing to the shared library
- Cross-run workout browsing — see what other runs are doing
- Run leader pitch tour — show prospective leaders what the app does

---

### Release 5 — Training Context
**Goal:** A participant declares a race goal and the app frames community workouts in terms of their training build.

- Declare a race goal — distance, date
- Training phase display on the schedule (Base / Build / Peak / Taper)
- "Fits my build" filter — show only workouts relevant to your current phase
- Training phase filter in the workout library

This is the first intersection with [trainer_v1](https://github.com/foulox/trainer_v1) — Lou's personal marathon training app.

---

## Longer-term ideas

These are directional, not committed:

- **Garmin watch downloads** — download a workout directly to your Garmin from the app ([#122](https://github.com/foulox/tigerwolves/issues/122))
- **Multi-week schedule view** — see the next 4–6 weeks of workouts at a glance
- **Discuss upcoming runs** — participants comment or vote on the week's planned workout before Tuesday
- **Coach–athlete integration** — trainer_v1 coach view sees TigerWolves attendance as part of athlete context
