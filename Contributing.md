# Contributing

How work gets done on TigerWolves.

---

## Two entry points: CAPTURE and PUBLISH

Every story starts in one of two ways:

| Entry point | When to use | What it produces | Skips |
|---|---|---|---|
| **CAPTURE** | Mid-brainstorm: you have an idea but not a full spec or plan | Backlog issue with partial cap + Open questions | `writing-plans`, local-review gate |
| **PUBLISH** | Fully groomed: ACs are clear, plan is written and reviewed | Up-next issue with complete cap + plan link (not inline plan) | Nothing |

### CAPTURE in detail

At any point in a brainstorm, "capture what we have" creates a real `backlog` issue:

1. Fill the cap (user story, What "solved" looks like, partial ACs) with what's known.
2. Populate **`## Open questions`** with what isn't — this is the resume state.
3. Label `backlog`. Leave the plan link empty. Do not run `writing-plans`.
4. To resume later: reopen the issue body in the brainstorm session; the Open questions section is the starting point.

**Why a real issue, not a GitHub Project draft?** Drafts have no issue number, can't be linked to an epic, and can't be consumed by the pipeline (`gh issue view` doesn't work on drafts).

### The unified issue shape

Every story uses the same template at every stage — only how much is filled changes:

| Section | Draft (backlog) | Groomed (up-next+) |
|---|---|---|
| User story / cap | Partial (intent known) | Complete |
| Acceptance criteria | Partial or omitted | Complete |
| Open questions | Populated (the unknowns) | Resolved / empty |
| Plan link | Empty | Present |

The plan is never pasted inline — see PUBLISH below.

### PUBLISH in detail

At the end of grooming:

1. Run `writing-plans` → output is saved to `docs/superpowers/plans/YYYY-MM-DD-story-N-slug.md` as a local file.
2. Lou reviews the local plan file (and spec, if the story has one) — this is GATE 2.
3. Update or create the GitHub issue:
   - **Body**: complete cap (user story, What "solved" looks like, full ACs, Out of scope, Performance impact, resolved Open questions) + plan link: `Plan: docs/superpowers/plans/YYYY-MM-DD-story-N-slug.md @ <SHA placeholder>` — the link is a forward reference; it resolves once the story branch merges.
   - **Spec**: paste into the `## Design` section of the epic issue (or the story body if no epic). Sections, not comments. Spec is architectural-only.
   - Label `up-next`.

**Commit-timing rule:** the plan file travels with the story's build branch. The build branch's *first commit* is the plan file; implementation commits follow. Plan + code merge together; the plan link in the issue resolves permanently at merge. The plan is not committed to `main` directly before the build branch — that would require a PR-per-plan, which is overhead without benefit.

---

## Story-first workflow

No code is written without an approved story. Every piece of work starts as a GitHub issue filed via **CAPTURE** (lightweight, mid-brainstorm) or **PUBLISH** (fully groomed) — see entry points above.

**From CAPTURE to build:**
1. **CAPTURE** — backlog issue: partial cap + Open questions + `backlog` label. No plan yet.
2. **Grooming** — resolve Open questions, complete ACs, run `writing-plans`. Review the local plan.
3. **PUBLISH** — update the issue body: complete cap + plan link + `up-next` label.
4. **Lou applies `ready-to-build`** — the only valid signal to start building. Claude never adds this label.
5. **Branch created** — `story/N-short-slug` where N is the issue number
6. **Build** — first commit on the branch is the plan file, then implementation. TDD for any `lib/*.ts` changes; UI components verified by running the app. If the story has been sitting on `ready-to-build` for a while, do a quick "does this plan still match current `main`" sanity check before writing code.
7. **Self-review** — see checklist below
8. **PR opened** — `closes #N` in the body (or auto-injected by the `pr-story-link` Action); Lou reviews, then merges via: `gh pr merge <N> --squash --delete-branch`

---

## Superpowers-first workflow

No code is written without an approved story. Every piece of work runs through a superpowers-first pipeline — a sequence of skills and conventions that takes a raw idea through design, planning, review, and build without any step overrunning a context window or skipping Lou's gates.

### The pipeline

```
idea
  → brainstorming (design)
  → writing-plans (plan) + PUBLISH convention (→ GitHub issue at up-next)
  → [Lou reviews; applies ready-to-build]
  → CONSUME convention (pull issue body to local plan file) + subagent-driven-development (build)
  → PR → Lou merges
```

### Entry points

Where you enter depends on whether a plan already exists:

1. **Raw idea** — "let's build X" enters at brainstorming. PUBLISH creates a new issue.
2. **`backlog` issue #N** (parked idea, no plan yet) — enters at brainstorming using the issue body as the seed. PUBLISH updates the existing issue (adds the plan, moves it to `up-next`).
3. **`ready-to-build` issue #N** — skip brainstorming and planning entirely; enter directly at subagent-driven-development via CONSUME.

### The two seams

These are conventions, not skills — executed with `gh`:

- **PUBLISH**: after writing-plans, create or update a GitHub issue whose body contains the acceptance criteria and plan verbatim; move to `up-next`. Full rigor is required — `writing-plans` must run and produce its per-task TDD breakdown; a grooming sketch is not acceptable as the story body. Before touching GitHub, Lou reviews and approves the local files under `docs/superpowers/` (plan always; spec for architectural stories only). Artifact mapping: plan → story body; spec → a `## Design` section in the epic (or the story body when there is no epic).
- **CONSUME**: at build start, pull the issue body back down to a local plan file; run subagent-driven-development against it.

### Gate discipline

Three gates; none auto-advance:

- **Gate 1**: brainstorming ends waiting for design approval. No plan is written until the approach is approved.
- **Gate 2**: `up-next` is the review state. Three approvals in sequence: Lou approves the design (Gate 1 exit), Lou approves the local plan files in `docs/superpowers/` (local-review gate, before PUBLISH), then Lou applies `ready-to-build` (his label alone, after reading the issue). Each approval is explicit — none auto-advance. Lou either applies `ready-to-build` or sends it back. A plan-level issue re-runs writing-plans; a design-level problem bounces to brainstorming.

### Build execution

subagent-driven-development dispatches a fresh subagent per task — each runs in its own clean context, so the build can't overrun a context window the way inline execution does.

Bugs during a build: systematic-debugging.

After the build: self-review (see checklist below), then open a PR. Lou reviews and merges.

### Code review — three tools at three layers

| Tool | Layer | When |
|---|---|---|
| `receiving-code-review` (superpowers) | Behavior: how to act on feedback | Whenever any review findings land |
| `requesting-code-review` (superpowers) | In-build per-task review | Comes free with subagent-driven-development |
| `/code-review` (Claude Code) | PR gate engine | Pre-merge, every PR |

### If you're driving Claude Code, the skills are…

- **brainstorming** — `superpowers:brainstorming`
- **writing-plans** — `superpowers:writing-plans`
- **subagent-driven-development** — `superpowers:subagent-driven-development`
- **systematic-debugging** — `superpowers:systematic-debugging`
- **receiving-code-review** — `superpowers:receiving-code-review`
- **requesting-code-review** — `superpowers:requesting-code-review`
- **code-review (PR gate)** — `/code-review` slash command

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
| `backlog` | Filed, not yet planned |
| `up-next` | Plan written and posted in the issue body; awaiting Lou's review |
| `ready-to-build` | Lou has approved — build can start |
| `run-ux` | Feature-area tag: run-facing UX |
| `library` | Feature-area tag: Workout Library |
| `multi-run` | Feature-area tag: work toward supporting other NBR run groups |

**Label lifecycle:** `backlog` → `up-next` → `ready-to-build`

Moving a story to `up-next` means the plan is written and in the issue body — it's the review state, not "done." Lou reads the plan and either applies `ready-to-build` (his label alone) or sends it back for revision. A plan-level issue re-runs the planning step; a design-level problem bounces to brainstorming.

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

E2E tests run against known fixture rows, not whatever happens to be live. `scripts/seed-e2e.ts` wipes and reseeds the **`test-data`** Neon branch before every run — via Playwright's `globalSetup`, locally and in CI alike. Treat `test-data` as resettable at will; it holds no durable content.

Local setup: copy `.env.test.example` to `.env.test` and fill in the `test-data` branch's `DATABASE_URL` (Neon REST API pattern in CLAUDE.md), the Clerk test-leader creds, and the Clerk API key pair (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` + `CLERK_SECRET_KEY`) for whichever Clerk instance that leader account lives on — without the key pair the dev server falls back to a generic Clerk demo instance and sign-in fails with a misleading "Couldn't find your account." `.env.test` is gitignored and never touches `.env.local` (production).

Specs assert on the actual fixture content (workout names, leader names, category counts, race names) — no regex fallbacks, no silent no-ops when a locator comes back empty. If you add a spec, seed whatever it needs in `scripts/seed-e2e.ts` rather than reaching for a vague assertion.

The seed script writes with raw SQL, which `fetchData`'s cache (`lib/db.ts`) has no way to know about — `e2e/auth.setup.ts` calls `app/api/e2e-revalidate` right after seeding to invalidate it explicitly. See CLAUDE.md's cache-invalidation guardrail if you're touching either file.

### CI

`.github/workflows/ci.yml` is the first GitHub Actions workflow in this repo — runs `test:unit` and `test:e2e` on every PR, using `DATABASE_URL`, `PLAYWRIGHT_TEST_EMAIL`, `PLAYWRIGHT_TEST_PASSWORD`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, and `CLERK_SECRET_KEY` repo secrets (same values as local `.env.test`).

---

## Migrations

Schema changes live in `scripts/migrate*.sql` (base `migrate.sql` + numbered `migrate-*.sql`), applied in order and idempotently by `scripts/run-migrate.ts`. Every migration must be replay-safe (`IF NOT EXISTS`, `ON CONFLICT`, `DROP … IF EXISTS`) — running the whole set twice is a no-op, and there is no migration-tracking table. A migration reaches **four** branches over its life: Preview (the PR URL), the `test-data` branch (where CI runs `test:unit`/`test:e2e`), production (at merge), and `demo-data` (backing demo.tigerwolves.foulox.me).

### The demo is a hybrid guardrail (#428)

`demo-data` holds durable, divergent demo content that is never overwritten, so a migration hits it differently than a fresh DB. Two workflows split the work:

- **Auto-apply (safe):** `sync-demo-schema.yml` replays the full merged migration set against `demo-data` on every push to `main`. Additive/idempotent changes need nothing else.
- **Flag (risky):** `data-model-flag.yml` runs on every PR — if the diff adds or changes any `scripts/migrate*.sql`, it stamps the `data-model-change` label and posts a checklist comment (both retract automatically if a later push drops the migration). It only flags; it never blocks merge.

Before merging a flagged PR, decide how the migration reaches `demo-data`:

- **Safe — additive / idempotent** (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN`, `ON CONFLICT`): auto-apply handles it. Nothing to do.
- **Risky — drop / rename / destructive backfill:** auto-apply is *not* safe against demo's divergent data. Apply manually with care, or do a full `scripts/refresh-demo.ts` re-fork from production.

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

## Merging

**Always merge via CLI — never via the GitHub website:**

```bash
gh pr merge <N> --squash --delete-branch
```

Why CLI, not the website: `--delete-branch` removes **both** the remote and the local branch in one command, and it handles squash-merged branches that `git branch --merged` can't detect. Website merges delete the remote branch (via `delete_branch_on_merge = true`) but leave the local branch behind — those pile up.

`delete_branch_on_merge = true` is set on both repos, so the remote branch is always cleaned up on merge regardless. The `--delete-branch` flag in the CLI command is what cleans the local branch.

### Periodic backstop

When local branches accumulate from other sources (stale worktrees, branches merged from a different machine), run:

```bash
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d
```

`git fetch --prune` removes remote-tracking refs for deleted remote branches. `grep ': gone]'` finds local branches whose upstream is gone (merged/deleted remotely). `-d` (not `-D`) is safe — it only deletes if the branch is fully merged.

If `-d` refuses because git thinks the branch isn't merged (common with squash merges), use `-D` only after confirming the PR was actually merged:

```bash
gh pr list --state merged --head <branch-name>
```

---

## Stacked PRs

When stories are code-dependent, branch each from the previous: `main ← A ← B`. After merging A with squash merge, rebase B:

```bash
git checkout story/B-slug
git rebase origin/main
git push --force-with-lease origin story/B-slug
```

Check for duplicate files after rebase — squash merges can cause conflicts where both versions of a file appear.
