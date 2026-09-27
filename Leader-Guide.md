# Leader Guide

Everything a TigerWolves run leader needs to use the app.

---

## What the app does

The TigerWolves app helps run leaders plan Tuesday morning workouts and generate a ready-to-post Heylo message in seconds. Instead of writing the post from scratch each week, you pick a workout, confirm a few details, and copy it straight to Heylo.

---

## Getting a login

Sign-up is invite-only (Restricted mode is on in Clerk — see [Architecture Overview](Architecture-Overview#auth-model)). To get access as a run leader:

1. **Ask Lou** to send you an invite from the Clerk dashboard
2. You'll get an invite email — click the link
3. Set a password, or use **Continue with Google** to skip passwords entirely
4. You're in — go to [tigerwolves.foulox.me](https://tigerwolves.foulox.me)

No password transfer happens between Clerk instances if the app's auth setup ever changes again — if you're ever asked to sign in again from scratch, it means a new invite went out and you'll set a new password then too.

---

## Navigating the app

The app has a bottom navigation bar:

| Tab | Who can see it | What it's for |
|-----|---------------|---------------|
| **My Plan** | Signed in (runners + leaders) | Your cross-run home — the runs you follow and what's on this week |
| **Schedule** | Leaders only (sign in required) | Pick a workout and generate the Heylo post |
| **All Runs** | Everyone | Public NBR schedule — all 24 active runs across every day of the week, filterable by time of day and category. Hardcoded from northbrooklynrunners.org/nbr-schedule; no auth required. |
| **Library** | Everyone (leaders can edit) | Browse, add, edit, and delete workouts |
| **Races** | Everyone | Upcoming races with countdowns; anyone can add a race and tag their own priority for it (Target/Tune-Up/Fun) — see below |

Visibility scales with your role: logged-out visitors see three tabs (All Runs, Library, Races), signed-in runners see four (My Plan added), and leaders see all five (Schedule added).

The **Admin** page is not in the bottom nav. Access it directly at [tigerwolves.foulox.me/admin](https://tigerwolves.foulox.me/admin). It's for structural changes to the workout library (regrouping workouts into families) and is intended for leaders only.

---

## Signing in

Go to [tigerwolves.foulox.me](https://tigerwolves.foulox.me) and tap **Sign in** in the top right corner of the Schedule page. On mobile, your profile button appears in the top right of the Library and Races pages once signed in.

To sign out, tap your profile icon and select **Sign out**.

---

## Planning a workout (Schedule tab)

This is where you generate the weekly Heylo post. It's only visible after signing in. *(This tab was called "Plan" before #356 — it's now "Schedule", since it's literally where a leader sets the run's schedule.)*

1. **Open the Schedule tab** from the bottom nav
2. You'll see the upcoming Tuesday's date and a suggested workout type (based on the week of the month)
3. **Pick a workout** from the suggested list — tap a card to select it
4. If the workout has variations (Standard + Longer), you can select up to two cards
5. **Review the post preview** — the app generates the full Heylo post: header, date, location block, workout description, turnaround point, and the leader/roster footer
6. **Copy and post** — tap the copy button and paste directly into Heylo

### Turnaround point

For interval workouts, the app auto-calculates where runners should turn around based on the workout structure. If the turnaround point isn't filled in yet you'll see `[add before posting]` — replace that before copying.

### Overriding the workout type

On the Schedule tab, tap the workout type chip to change it if you're running something different from the suggestion. The override saves to the schedule.

---

## The Workout Library (Library tab)

The library is the collection of all TigerWolves workouts. Anyone can browse; only signed-in leaders can add, edit, and delete.

### Browsing

Workouts are grouped by **Category** and then **Type**. Use the filter chips at the top to narrow down. Each card shows the workout name, description, distance/time, and coaching notes.

| Category | Types |
|----------|-------|
| **Quality** | Hills, Broken Tempo, Intervals, Progression, Ladder, Superset, Straight Tempo, Threshold |
| **Long** | Long runs |
| **Easy** | Easy runs (type Easy) |

Schedule entries sometimes show a compound type like "Ladder or Superset" — the suggestion filter matches either Type when this happens.

### Adding a workout

Tap the **+** button (bottom right). Fill in:
- **Name** — what you call it (e.g. "Tempo Ladder")
- **Type** — the workout category/type (Hills, Broken Tempo, etc.)
- **Instructions** — the full workout in the standard format: `WU: Xmin. Main: [intervals]. CD: Xmin.`
- **Dist/Time** — approximate total (e.g. "6-7 miles")
- **Reason** — one sentence on why this workout — shown in the Heylo post
- **Turnaround** — does this workout need a turnaround marker? If yes, the app will auto-calculate from the instructions; you can override it

Optional fields: Lap Structure, Energy System, HR Zone, RPE, Coaching Notes, Map Link, Variation text, Race Types, Training Phases.

### Editing a workout

Tap the pencil ✎ icon on any workout card. Same fields as adding. Changes save immediately.

### Deleting a workout

Tap the trash 🗑 icon on any workout card. This is permanent — be sure before deleting.

### Workout families (Standard + Longer)

A workout can have a base version and one or more progressions. The **Progression** field (1, 2, 3…) determines order. When you select two variations on the Schedule tab, the post automatically formats them as Standard and Longer sections.

---

## The run's schedule (Group Run page)

This is a run's own page (`/runs/[id]`) — reached from **All Runs** or **My Plan**, not a bottom-nav tab. *(In code this is the "Group Run page"; before #356 it was informally "the Schedule" — that name now belongs to the leader authoring tab above, so this display was renamed to avoid the collision. Its visible title is just the run's name.)*

Shows upcoming Tuesdays with the assigned workout type, leader, and workout name. Leaders are shown in rotation order.

The view opens scrolled to the next upcoming Tuesday ("NEXT UP"), with a sliver of the last past week peeking above to signal there's history. Scrolling up reveals the last 8 past weeks, styled muted/greyed-out to distinguish them from what's upcoming — this is a hard cap, not paginated; older history isn't shown. Reactions work on past weeks the same as upcoming ones.

Changing *which* workout is scheduled for an upcoming week still only happens on the Schedule tab — the Group Run page itself doesn't let you re-pick a workout (the owning leader gets an **"Edit schedule →"** link on upcoming cards that jumps to `/schedule?week=N`). Past weeks are different: since the run already happened, there's nothing to re-plan, but leaders get an **"Edit in library →"** button instead of "Edit schedule →" on past cards — it jumps straight to that workout's entry in the Library so you can fix its data (RPE, turnaround, instructions, etc.) if something was recorded wrong. That edit updates the shared library entry, so it's corrected everywhere that workout gets used again, not just retroactively for that one past week.

> **Note:** The run leader roster and rotation order are currently hardcoded in the app's source code (`lib/data.ts`). If a leader joins or leaves, or the rotation order changes, a developer needs to update the code. Making the roster editable in the app is planned — see the [Product Roadmap](Product-Roadmap).

---

## The Races page

Anyone — no sign-in required — can tap **+ Add a race** to add an upcoming race: name, date, distance, location, and who's organizing it. A newly-added race shows a gray **Unverified** pill until a leader clears it.

Each race shows three tappable pills — 🎯 **Target**, 🔧 **Tune-Up**, 🎉 **Fun** — with a running count next to each. Tapping one tags *your own* priority for that race (tap the same one again to remove your tag); the counts are anonymous and aggregate across everyone who's tagged that race, so at a glance you can see how many people in the group are building toward it and how hard. This is what informs workout planning — a race with a lot of Target taps in the next few weeks is a signal to plan accordingly.

If something about a race's details looks wrong, anyone can tap **Flag an issue** and describe what's off — the race gets a red flag badge visible to everyone (so nobody flags the same thing twice) until a leader clears it. As a signed-in leader, tapping that flag opens an editable form pre-filled with the race's current details — fix what's wrong and save, which clears the flag and marks the race verified in one step. Leaders can also just tap **✓ Mark as verified** on an unverified race directly, without waiting for someone to report a problem.

---

## The Admin page

The Admin page is not in the bottom nav. To get there: tap your **avatar** in the top right corner (available from any page) and choose **Edit Workouts** from the menu (only shown when signed in as a leader).

Use this page to **regroup standalone workouts into a family**. For example, if you have a "Tempo Ladder" workout and a "Tempo Ladder (Longer)" workout filed separately, Admin lets you link them so they appear together as Standard/Longer variations in the Schedule picker.

This is a structural change to the library — use it carefully and only when you're sure the workouts belong together.

---

## Workout type rotation

The app suggests a workout type based on the Tuesday of the month:

| Week | Type |
|------|------|
| 1st Tuesday | Hills |
| 2nd Tuesday | Broken Tempo |
| 3rd Tuesday | Progression |
| 4th Tuesday | Ladder or Superset |
| 5th Tuesday | Straight Tempo |

This is a suggestion — you can always override it on the Schedule page.

---

## Sending feedback

The app has a built-in feedback button on the **Schedule page** — look for the speech bubble icon in the top right corner. Tap it, write what's on your mind, and submit. Your feedback goes directly to the development team as a GitHub issue.

You don't need to be signed in to send feedback — anyone can use it.

**What to share:**
- Something that felt slow or confusing
- A feature you wish existed
- A bug you hit (describe what you did and what happened)
- Anything that would make Tuesday planning easier

Every piece of feedback is read and considered for the roadmap. The more specific, the more useful.

---

## Tips

- **Plan ahead** — the app works best when you plan a day or two before Tuesday, not the morning of
- **Instructions format matters** — the turnaround auto-calculation relies on the `WU: / Main: / CD:` format. If instructions are freeform, the turnaround falls back to `[add before posting]`
- **Coaching Notes** — these are internal only and never appear in the Heylo post; use them for cues you want to remember at the track
- **Stay signed in** — on mobile, you'll stay signed in between sessions unless you sign out manually
