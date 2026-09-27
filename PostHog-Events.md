# PostHog Events

Analytics are anonymous only — no PII, no `posthog.identify()` (#151, 2026-07-06).

---

## Usage dashboard

**[Tigerwolves Dashboard](https://us.posthog.com/project/499348/dashboard/1907125)** — built 2026-07-26 (#227), answering "is anyone actually using this, and how." Config-only, no code changes. Five Insights:

| Insight | What it shows |
|---|---|
| Usage: Leader vs. Runner | Pageviews (Unique users), broken down by `isLeader` |
| Pageviews by Page | Pageviews (Unique users), broken down by Path name |
| Actions by Page | Autocapture clicks (Unique users), broken down by Path name |
| Tour: Launched → Completed | Funnel — step 1: clicked "How to use this," step 2: clicked "Done" |
| Friction: Rageclicks by Page | Rageclick events (Total count), broken down by Path name + Element text |

Every Insight (plus the dashboard itself) filters on `Host = tigerwolves.foulox.me`, so preview and demo traffic never pollutes the numbers (the demo now also sends to its own separate PostHog project, #427).

**Findings and gotchas worth knowing if you touch this dashboard:**

- **Cohorts don't work on this project's traffic.** `person_profiles: 'identified_only'` + no `identify()` call means PostHog never creates a Person profile for anonymous visitors — cohorts (including the built-in "Internal / Test users" one) match against Persons and will always show 0 members here. Use event-property filters (like `Host`) instead of cohorts for any filtering need.
- **Bot filtering is automatic** — there's no manual toggle in current PostHog; known bots are filtered at ingestion. Nothing to configure.
- **"Total count" overstates real audience size.** One visitor navigating 3 pages produces 3 pageview events. Use "Unique users" aggregation for anything meant to answer "how many people," not "Total count."
- **`isLeader` reflects sign-in state at that moment, not the human's real role.** A real run leader browsing signed-out reads as a "runner." Read the leader/runner breakdown as signed-in-vs-not, not leader-vs-non-leader-human.
- **The tour funnel's step 2 must be "Done," not "Got it."** "Got it" belongs to the separate What's New overlay (`WhatsNewOverlay.tsx`), a visually distinct fixed-modal component, not the driver.js tour popover — confirmed by inspecting the click event's Elements tab. As of 2026-07-26, real tour completion was 0% over the prior 7 days.
- **The Rageclick insight can tell you *that* friction is happening on a given page/element, not *which tour step*.** driver.js reuses generic button text ("Next →") across every step, so PostHog can't distinguish steps without a code change (e.g. a `data-tour-step` attribute — deliberately not built, see #227). To find the exact step behind a rage-click, open the event in Activity and read the popover content in its Elements tab.
- This dashboard directly led to filing **#239** (rage-click on the tour's "Next →" button, likely caused by a mid-tour page-navigation delay) — a real example of the Rageclick insight catching a genuine bug during the session that built it.

---

## Server-side events

Fired from `app/actions.ts` / `app/api/vote/route.ts`, after the DB mutation succeeds.

| Event | Fired when | Properties |
|---|---|---|
| `schedule_workout_set` | A leader assigns a workout to a Tuesday on the Schedule tab (the leader authoring tab, was "Plan") | — |
| `schedule_leader_changed` | A leader reassigns who's running a scheduled session | `date`, `leader` |
| `workouts_combined` | Admin regroups standalone workouts into a family | — |
| `workout_added` | New workout or variation created in the Library | `isVariation: boolean` |
| `workout_edited` | Existing workout updated | `turnaroundChanged: boolean` |
| `workout_deleted` | A workout is deleted from the Library | — |
| `reaction_cast` | A participant votes/reacts on a workout (1–5 rating) | `workoutId`, `workoutName`, `rating`, `emoji`, `is_change` (true if this replaces a prior vote) |
| `feedback_submitted` | In-app feedback form submitted (bug/feature/workout-data/run-leader) | `type`, `hasScreenshot: boolean`, `isLeader: boolean` |
| `race_added` | A race is added to the Races page (#238) | `isLeader: boolean` |
| `race_flagged` | A race is flagged for a data issue (#238) | `raceId`, `isLeader: boolean` |
| `race_verified` | A leader verifies a flagged race is correct (#238) | `raceId`, `isLeader: true` |
| `race_fixed` | A leader edits a flagged race's fields to resolve it (#238) | `raceId`, `isLeader: true` |
| `race_tag_cast` | A race is tagged with a tier (open to anonymous runners, like reactions) | `raceId`, `tier` (`target`/`tuneup`/`fun`/`none`), `is_change` (true if this replaces a prior tier), `isLeader: boolean` |
| `workout_flagged` | A workout is flagged for a data issue (#209) | `isLeader: boolean` |
| `workout_fixed` | A leader edits a flagged workout's reason/distance-time/instructions to resolve it (#209) | `isLeader: true` |

## Client-side events

Fired from components, browser-only.

| Event | Fired when | Properties |
|---|---|---|
| `runner_joined` | First-ever page load for a non-leader visitor. Gated by a `tw_visited` localStorage flag so it fires once per browser, ever | — |
| `schedule_card_expanded` | A schedule card is tapped open (not on collapse) | `workoutName`, `workoutType`, `card_index` |
| `my_week_card_expanded` | A My Plan week card is tapped open (not on collapse). Name intentionally kept, not renamed to match `schedule_card_expanded` — renaming would split PostHog dashboard continuity (#356) | `runId`, `workoutName`, `kind` |
| `heylo_post_copied` | Leader taps "copy" on the generated Heylo post in Plan | — |

---

## How capture works

Two capture paths, split because `posthog-node` can't be bundled into client components without breaking the browser build. Both gracefully no-op if the PostHog key isn't set, so local/preview environments without the env var configured just don't send anything.

| | `lib/analytics.ts` | `lib/analyticsClient.ts` |
|---|---|---|
| Runs | Server (server actions, route handlers) | Browser |
| SDK | `posthog-node` | `posthog-js` |
| Helper | `captureServerEvent(event, properties?)` | `captureClientEvent(event, properties?)` |
| `isLeader` tagging | `true`/`false` per call, computed from real auth state — see below | `posthog.register({ isLeader })` super-property, re-registered on every `initAnalytics()` call so it can't get stuck stale after sign-in |

**Why this shape:** the goal is lightweight behavioral/funnel data — who's using Schedule vs. Plan, whether people expand cards, whether votes get cast — without identifying anyone. `isLeader` is the only dimension events are segmented by, and it comes from Clerk auth state, not from any submitted personal data.

**Fixed (#240, was a bug):** `captureServerEvent` used to hardcode `distinctId: 'server-actions'` and `isLeader: true` for every server-side event, collapsing all server-fired events into one fake person and mislabeling anonymous actions (like `reaction_cast`) as leader activity. Fixed — `captureServerEvent(event, distinctId, properties?)` now takes a real `distinctId` per call (the actual `userId`, or `'anonymous-runner'` for routes reachable without auth), and `isLeader` is computed per call from real auth state rather than hardcoded.

## Adding a new event

1. Server action/route: call `captureServerEvent('event_name', distinctId, { ...properties })` after the mutation succeeds (see `app/actions.ts` for the pattern — capture goes after `revalidateAll()`, not before). Use the real `userId` from `requireAuth()`/`auth()` as `distinctId`, falling back to `'anonymous-runner'` for actions reachable without sign-in.
2. Client component: call `captureClientEvent('event_name', { ...properties })`; it's a no-op until `initAnalytics()` has run (happens once, from `PostHogInit.tsx`).
3. Keep properties to non-PII primitives (`string | number | boolean`) — that's the type `captureServerEvent`/`captureClientEvent` accept.
4. Document the new event in the tables above.

See also: [Architecture Overview](Architecture-Overview) for where PostHog fits in the stack, and the project's `CLAUDE.md` for the env var naming quirk (`NEXT_PUBLIC_NEXT_PUBLIC_POSTHOG_POSTHOG_PROJECT_TOKEN`).
