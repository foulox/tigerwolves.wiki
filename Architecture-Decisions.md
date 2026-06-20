# Architecture Decisions

## ADR-001 — Database Migration Strategy (2026-06-20)

**Context:** TigerWolves currently uses Google Sheets via Apps Script as its data store. Scaling to ~30 runners requires a proper database. The existing Sheets data has inconsistencies: missing turnaround points, abbreviation variations, workouts that should be merged, incomplete variations.

**Decision:** Three-phase migration approach:

1. **Pre-migration schema cleanup** — targeted normalization to answer schema design questions (canonical field names, abbreviations → enums, variation model). Done in Sheets before migration.
2. **ETL seed script** — the seed script (issue #84) doubles as the cleanup layer. Remaining normalization happens here as data is imported into Postgres.
3. **Post-migration review tooling** — full workout merge/review UI built as an in-app feature after DB is live. The DB gives better tooling for this than Sheets ever could.

**Consequences:**
- Schema is designed around clean data — avoids locking in messy Sheets structure
- Seed script (#84) is more complex but eliminates a separate cleanup pass
- Review/merge workflow becomes a product feature, not a one-time ops task

---

## ADR-002 — Staging Environment (2026-06-20)

**Context:** Merging to `main` auto-deploys to production (tigerwolves.vercel.app). At 6 users this is acceptable; at 30+ it creates risk.

**Decision:** Add a `staging` branch connected to a Vercel preview deployment before user count reaches ~30. Track in issue #133.

**Consequences:** PRs can be smoke-tested on staging before promoting to `main`.
