# TigerWolves Wiki

Documentation for the TigerWolves run club app — live at [tigerwolves.foulox.me](https://tigerwolves.foulox.me) (custom domain, since the 2026-07-03 Clerk production cutover; `tigerwolves.vercel.app` still works as a fallback alias).

---

## Club context

**Club:** North Brooklyn Runners (NBR). **TigerWolves** is the Tuesday morning quality workout run — the only run this app currently serves.

NBR runs 2-3 runs most days of the week: MMER (Monday), TigerWolves (Tuesday), Mourning Doves (Wednesday), Helkatz (Thursday), and others. Each has its own name, meeting spot, route, leader pool, and Heylo post template — none of that is shared across runs today. The app's location/route details (Da Bins, Kent Ave Speedway) and Heylo template are TigerWolves-specific; expanding to other runs means making those per-run configurable, not hardcoded. See [Release Roadmap](Release-Roadmap) for that plan.

---

## For Run Leaders

- [For New Run Leaders](For-New-Run-Leaders) — thinking about bringing your run on? Try the app and see how setup works
- [How to Use the App](Leader-Guide) — planning a workout, generating the Heylo post, managing the library
- [Product Roadmap](Product-Roadmap) — where the app is going and known current limitations

## For Developers

- [Architecture Overview](Architecture-Overview) — stack, data flow, key design decisions
- [Local Setup](Local-Setup) — clone, env vars, running locally
- [Contributing](Contributing) — branching, story workflow, PR checklist
- [Architecture Decisions](Architecture-Decisions) — ADRs and key technical choices
- [Onboarding a New Run](Onboarding-a-New-Run) — end-to-end runbook for adding a new NBR run (and where the tooling gaps are)
- [DB Migration Plan](DB-Migration-Plan) — strategy for moving from Google Sheets to Postgres
- [PostHog Events](PostHog-Events) — what analytics events are tracked and why
- [Release Roadmap](Release-Roadmap) — current sprint state and upcoming releases (issue-level)
