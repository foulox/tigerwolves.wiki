# PostHog Events

Analytics are anonymous only — no PII, no `posthog.identify()` (#151, 2026-07-06). Both capture paths gracefully no-op if the PostHog key isn't set, so local/preview environments without the env var configured just don't send anything.

There are two capture paths, split because `posthog-node` can't be bundled into client components without breaking the browser build:

| | `lib/analytics.ts` | `lib/analyticsClient.ts` |
|---|---|---|
| Runs | Server (server actions, route handlers) | Browser |
| SDK | `posthog-node` | `posthog-js` |
| Helper | `captureServerEvent(event, properties?)` | `captureClientEvent(event, properties?)` |
| `isLeader` tagging | Always `isLeader: true` — these only fire from `requireAuth()`-gated write actions | `posthog.register({ isLeader })` super-property, re-registered on every `initAnalytics()` call so it can't get stuck stale after sign-in |

---

## Server-side events

Fired from `app/actions.ts` / `app/api/vote/route.ts`, after the DB mutation succeeds.

| Event | Fired when | Properties |
|---|---|---|
| `schedule_workout_set` | A leader assigns a workout to a Tuesday on the Plan tab | — |
| `workouts_combined` | Admin regroups standalone workouts into a family | — |
| `workout_added` | New workout or variation created in the Library | `isVariation: boolean` |
| `workout_edited` | Existing workout updated | `turnaroundChanged: boolean` |
| `reaction_cast` | A participant votes/reacts on a workout (1–5 rating) | `workoutId`, `workoutName`, `rating`, `emoji`, `is_change` (true if this replaces a prior vote) |

**Not tracked:** deleting a workout (`deleteWorkout` in `app/actions.ts`) fires no event. Submitting flag-a-workout feedback (`createFeedbackIssue`) also fires no PostHog event — it only creates a GitHub issue.

## Client-side events

Fired from components, browser-only.

| Event | Fired when | Properties |
|---|---|---|
| `runner_joined` | First-ever page load for a non-leader visitor. Gated by a `tw_visited` localStorage flag so it fires once per browser, ever | — |
| `schedule_card_expanded` | A schedule card is tapped open (not on collapse) | `workoutName`, `workoutType`, `card_index` |
| `heylo_post_copied` | Leader taps "copy" on the generated Heylo post in Plan | — |

---

## Why this shape

The goal is lightweight behavioral/funnel data — who's using Schedule vs. Plan, whether people expand cards, whether votes get cast — without identifying anyone. `isLeader` is the only dimension events are segmented by, and it comes from Clerk auth state, not from any submitted personal data.

## Adding a new event

1. Server action/route: call `captureServerEvent('event_name', { ...properties })` after the mutation succeeds (see `app/actions.ts` for the pattern — capture goes after `revalidateAll()`, not before).
2. Client component: call `captureClientEvent('event_name', { ...properties })`; it's a no-op until `initAnalytics()` has run (happens once, from `PostHogInit.tsx`).
3. Keep properties to non-PII primitives (`string | number | boolean`) — that's the type `captureServerEvent`/`captureClientEvent` accept.
4. Document the new event in the tables above.

See also: [Architecture Overview](Architecture-Overview) for where PostHog fits in the stack, and the project's `CLAUDE.md` for the env var naming quirk (`NEXT_PUBLIC_NEXT_PUBLIC_POSTHOG_POSTHOG_PROJECT_TOKEN`).
