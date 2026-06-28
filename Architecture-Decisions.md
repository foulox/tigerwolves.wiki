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

## ADR-003 — Database: Neon directly, free tier (2026-06-28)

**Context:** The DB Sprint requires a Postgres database. Vercel offers a database integration that routes to Neon under the hood. Lou is on the lowest Vercel paid tier.

**Decision:** Use Neon (neon.tech) directly rather than through the Vercel integration. Start on Neon's free tier (1 project, 0.5 GB storage, 10 compute hours/month). Upgrade if usage exceeds free tier limits as participant count grows.

**Consequences:**
- Simpler billing — Neon's free tier is separate from Vercel spend
- No lock-in to Vercel's database abstraction layer
- Free tier is expected to be sufficient at ~30 users; monitor after launch
- Prisma connects directly to Neon's connection string — no Vercel-specific SDK needed

---

## ADR-002 — Staging Environment (2026-06-20)

**Context:** Merging to `main` auto-deploys to production (tigerwolves.vercel.app). At 6 users this is acceptable; at 30+ it creates risk.

**Decision:** Add a `staging` branch connected to a Vercel preview deployment before user count reaches ~30. Track in issue #133.

**Consequences:** PRs can be smoke-tested on staging before promoting to `main`.
