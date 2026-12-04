# TASKS — Visionix Restaurant System

## Status rules

- `[x]` means the **planning or documentation** task is complete.
- `[ ]` means the task is not started or not complete.
- No implementation task is complete. There is no application code, no migrations and no provisioned infrastructure.
- **T-17 is not complete. Gate 1 is not complete.** Do not change these statuses without human approval.

## Milestone 0 — Repository Foundation

| ID | Task | Status |
|---|---|---|
| M0-01 | Import Approved Product Specification v1.0 verbatim into `docs/product-spec.md` | [x] |
| M0-02 | Import Provisional Database Schema Revision 3 verbatim into `docs/database-schema-design.md` | [x] |
| M0-03 | Verify source fidelity (byte comparison) and report extraction artifacts separately | [x] |
| M0-04 | Create `MASTER_PROMPT.md` | [x] |
| M0-05 | Create `AGENTS.md` | [x] |
| M0-06 | Replace placeholder `README.md` with project overview and status | [x] |
| M0-07 | Create `ROADMAP.md` distinguishing planning from implementation | [x] |
| M0-08 | Create `TASKS.md` | [x] |
| M0-09 | Create `DECISIONS.md` preserving D-10 through D-21 without invented approvals | [x] |
| M0-10 | Create `docs/schema-review-issues.md` with outstanding human-review findings | [x] |
| M0-11 | Create `docs/agent-workflow.md` | [x] |
| M0-12 | Create `docs/testing-strategy.md` | [x] |
| M0-13 | Create `docs/implementation-log.md` | [x] |
| M0-14 | Create `.gitignore` for the approved stack | [x] |
| M0-15 | Create `.env.example` with placeholders only | [x] |
| M0-16 | Human review of the complete Milestone 0 diff | [ ] |
| M0-17 | Commit and push Milestone 0 changes | [ ] |
| M0-18 | License decision and `LICENSE` file (only if approved) | [ ] |

## Approved planning decisions (complete as decisions only)

| Decision | Subject | Status |
|---|---|---|
| D-10 | MVP scope classification | Approved |
| D-11 | Roles and permission matrix (detailed rules open) | Approved at matrix level |
| D-12 | Dining-session lifecycle and concurrency/recovery | Approved |
| D-13 | Guest QR/tracking access boundaries and credential records | Approved |
| D-14 | Shared-table behavior; no split bills in MVP | Approved |
| D-15 | Menu modifiers in scope | Approved |
| D-16 | Assistance requests deferred from MVP | Approved |
| D-17 | Short-polling (5s) as source of truth | Approved |
| D-18 | State machines, recovery and testing framework (Vitest + RTL + Playwright) | Approved |
| D-19 | Restaurant-rooted tenant data model from MVP | Approved |
| D-20 | Product Specification v1.0 approval (3 December 2026) | Approved |
| D-21 | Demo acceptance criteria AC-01–AC-12 | Approved |

See `DECISIONS.md` for the preserved decision text and open items.

## Implementation and validation tasks (not started)

| ID | Task | Status |
|---|---|---|
| T-17 | Human review and disposition of Provisional Database Schema Revision 3 | [ ] **In design review — not complete** |
| GATE-1 | Referential integrity validation of the approved schema | [ ] **Not complete** |
| GATE-3 | Finalize RLS policies after auth provider and identity mapping decisions | [ ] Not started |
| IMPL-01 | Verify hosting/database free-tier limits and record findings (D-08) | [ ] Not started |
| IMPL-02 | Select ORM (requires human approval) | [ ] Not started |
| IMPL-03 | Select authentication provider and define identity → `staff_memberships` mapping | [ ] Not started |
| IMPL-04 | Generate and review SQL migrations (only after T-17 and Gate 1) | [ ] Not started |
| IMPL-05 | Initialize Next.js/TypeScript/Tailwind application scaffold | [ ] Not started |
| IMPL-06 | Implement authentication and backend authorization | [ ] Not started |
| IMPL-07 | Implement menu, tables/QR, sessions, ordering, kitchen, waiter, billing simulation and audit modules | [ ] Not started |
| IMPL-08 | Install and configure Vitest, React Testing Library and Playwright | [ ] Not started |
| IMPL-09 | Implement automated tests for AC-01–AC-12 | [ ] Not started |
| IMPL-10 | Establish CI/CD and branching automation | [ ] Not started |
| IMPL-11 | Provision database/hosting (requires verified free tiers and human approval) | [ ] Not started |