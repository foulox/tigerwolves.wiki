# Contributing

How work gets done on TigerWolves.

---

## Story-first workflow

No code is written without an approved story. Every piece of work starts as a GitHub issue.

1. **Story filed** — Goal, Background, Acceptance Criteria, Implementation Plan
2. **Lou applies `ready-to-build`** — this is the only valid signal to start building. Claude never adds this label.
3. **Branch created** — `story/N-short-slug` where N is the issue number
4. **Build** — TDD for any `lib/*.ts` changes; UI components verified by running the app. If the story has been sitting on `ready-to-build` for a while, do a quick "does this plan still match current `main`" sanity check before writing code — #172 (filed 2026-07-06, built 2026-08-02) had a plan that referenced a tour architecture #233 had since replaced, making part of the plan unnecessary and one AC moot. Caught by reading the current codebase, not by anything else in the process.
5. **Self-review** — see checklist below
6. **PR opened** — `closes #N` in the body; Lou reviews and merges

---

## Branch naming

```
story/42-add-race-countdown
```

Format: `story/` + issue number + short kebab-case description.

---

## Labels

Issues are tracked in **@foulox's Running Apps** GitHub Project (shared with trainer_v1).

| Label | Meaning |
|-------|---------|
| `epic` | A release-level container for stories |
| `story` | A single shippable unit of work |
| `bug` | A defect in a shipped story — linked to the parent story |
| `backlog` | Filed, not yet groomed |
| `up-next` | Groomed and prioritized, awaiting Lou's review |
| `ready-to-build` | Lou has approved — build can start |
| `run-ux` | Feature-area tag: run-facing UX |
| `library` | Feature-area tag: Workout Library |
| `multi-run` | Feature-area tag: work toward supporting other NBR run groups |

**Label lifecycle:** `backlog` → `up-next` → `ready-to-build`

A grooming session may move a story `backlog` → `up-next` itself once ACs and an implementation plan are finalized — that's just reflecting "grooming is done," not approving a build. Only `ready-to-build` is Lou's call; see the guardrail in CLAUDE.md.

---

## Epic tracking

Epics track their stories via GitHub's native **sub-issues** (parent/child linking), not markdown checklists — checklists can't show real progress and silently drift from actual state.

Link a story to its epic:
```bash
gh api repos/foulox/tigerwolves/issues/{epic}/sub_issues -F sub_issue_id={story's numeric id}
```
Note: this needs the issue's internal `id`, not its `number` — look it up via `gh issue view {number} --json id`.

When a story closes, check whether it was the last open sub-issue on its epic — if so, close the epic too. Don't assume this happens automatically.

New releases get a matching GitHub milestone at creation, not retrofitted later — lets the Project board's milestone filter work for browsing by release from day one.

---

## Self-review checklist

Before opening a PR:

- [ ] Does the implementation match every AC in the story?
- [ ] Tests written and passing — `npm run test:unit` exits 0
- [ ] Edge cases covered?
- [ ] Security — unvalidated input, exposed secrets, injection risks?
- [ ] Consistent with conventions: server components, Tailwind, `touch-manipulation` on interactive elements
- [ ] TypeScript clean — `npx tsc --noEmit` zero errors
- [ ] No dead code, debug logs, or temporary hacks

---

## Testing standard

| Code | Requirement |
|------|------------|
| `lib/*.ts` changes | Vitest unit tests required — TDD |
| UI components | No unit tests — verify by running the app |
| Critical user flows | Playwright E2E tests in `e2e/` |

Run unit tests: `npm run test:unit`
Run E2E tests: `npm run test:e2e` — Playwright starts the dev server itself, no separate `npm run dev` needed.

### E2E fixture data (#143)

E2E tests run against known fixture rows, not whatever happens to be live. `scripts/seed-e2e.ts` wipes and reseeds the **staging** Neon branch before every run — via Playwright's `globalSetup`, locally and in CI alike. Treat staging as resettable at will; it's no longer stable demo content.

Local setup: copy `.env.test.example` to `.env.test` and fill in staging's `DATABASE_URL` (Neon REST API pattern in CLAUDE.md), the Clerk test-leader creds, and the Clerk API key pair (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` + `CLERK_SECRET_KEY`) for whichever Clerk instance that leader account lives on — without the key pair the dev server falls back to a generic Clerk demo instance and sign-in fails with a misleading "Couldn't find your account." `.env.test` is gitignored and never touches `.env.local` (production).

Specs assert on the actual fixture content (workout names, leader names, category counts, race names) — no regex fallbacks, no silent no-ops when a locator comes back empty. If you add a spec, seed whatever it needs in `scripts/seed-e2e.ts` rather than reaching for a vague assertion.

The seed script writes with raw SQL, which `fetchData`'s cache (`lib/db.ts`) has no way to know about — `e2e/auth.setup.ts` calls `app/api/e2e-revalidate` right after seeding to invalidate it explicitly. See CLAUDE.md's cache-invalidation guardrail if you're touching either file.

### CI

`.github/workflows/ci.yml` is the first GitHub Actions workflow in this repo — runs `test:unit` and `test:e2e` on every PR, using `DATABASE_URL`, `PLAYWRIGHT_TEST_EMAIL`, `PLAYWRIGHT_TEST_PASSWORD`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, and `CLERK_SECRET_KEY` repo secrets (same values as local `.env.test`).

---

## Bug workflow

Bugs are filed as separate issues linked to the parent story (`Part of #N` in the body). When a bug is closed after merging:

1. Update the parent story's Acceptance Criteria in the issue body to reflect the fix
2. The story body is the source of truth for what's live — a comment is not enough

---

## PR rule

After opening a PR touching more than one file, run `/review` in Claude before merging.

---

## PR test plan: split Claude's tests from Lou's

Every PR's Test plan section must be two clearly labeled subsections, not one merged checklist:

- **`### Verified by Claude (automated)`** — `tsc`, lint, unit tests, e2e tests, Preview health checks. Checked off, with results.
- **`### Please verify manually (Lou)`** — a checklist of specific screens/flows to click through as a signed-in leader on the Preview URL. **Left unchecked.** This is an independent second confirmation, not a duplicate of e2e coverage — write it even when e2e already covers the same flow, and even if Claude also did a live Preview pass itself (e.g. via Playwright with the test-leader account). Only skip this section for changes with no user-facing surface (pure refactor, docs-only).

`.github/PULL_REQUEST_TEMPLATE.md` has the skeleton — use it as the starting structure for `gh pr create --body-file`, don't freehand a single list.

**Why this is called out explicitly, not left implicit:** this exact split existed in early PRs (#204, #211, #232) and silently disappeared for about a month (#235 through #285) because it was only ever established via an in-conversation instruction, never written down anywhere persistent — so it evaporated the moment a new session started. Discovered and fixed on #286 (2026-08-19). A convention that only lives in one conversation's context is not a convention.

---

## Never commit directly to main

All code changes go through a PR. `CLAUDE.md` updates are the only exception.

---

## Stacked PRs

When stories are code-dependent, branch each from the previous: `main ← A ← B`. After merging A with squash merge, rebase B:

```bash
git checkout story/B-slug
git rebase origin/main
git push --force-with-lease origin story/B-slug
```

Check for duplicate files after rebase — squash merges can cause conflicts where both versions of a file appear.
