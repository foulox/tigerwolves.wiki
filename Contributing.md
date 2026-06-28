# Contributing

How work gets done on TigerWolves.

---

## Story-first workflow

No code is written without an approved story. Every piece of work starts as a GitHub issue.

1. **Story filed** — Goal, Background, Acceptance Criteria, Implementation Plan
2. **Lou applies `ready-to-build`** — this is the only valid signal to start building. Claude never adds this label.
3. **Branch created** — `story/N-short-slug` where N is the issue number
4. **Build** — TDD for any `lib/*.ts` changes; UI components verified by running the app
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

| Label | Meaning |
|-------|---------|
| `epic` | A release-level container for stories |
| `story` | A single shippable unit of work |
| `bug` | A defect in a shipped story — linked to the parent story |
| `backlog` | Filed, not yet groomed |
| `up-next` | Groomed and prioritized, awaiting Lou's review |
| `ready-to-build` | Lou has approved — build can start |

**Label lifecycle:** `backlog` → `up-next` → `ready-to-build`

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
Run E2E tests: `npm run test:e2e` (requires running dev server)

---

## Bug workflow

Bugs are filed as separate issues linked to the parent story (`Part of #N` in the body). When a bug is closed after merging:

1. Update the parent story's Acceptance Criteria in the issue body to reflect the fix
2. The story body is the source of truth for what's live — a comment is not enough

---

## PR rule

After opening a PR touching more than one file, run `/review` in Claude before merging.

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
