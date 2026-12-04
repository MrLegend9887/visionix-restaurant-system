# ROADMAP — Visionix Restaurant System

## How to read this roadmap

- **Planning complete** means a product/engineering decision is approved and documented. It does **not** mean the capability is implemented.
- **Not started** means no implementation, provisioning or validation has occurred.
- The approved product baseline is `docs/product-spec.md` v1.0. The database schema is **provisional** and is not an implementation baseline.

## Milestone 0 — Repository Foundation (current)

**Status:** In progress — documentation and hygiene only; awaiting human review of the complete diff.

Completed in this milestone:

- Verbatim import of Approved Product Specification v1.0 → `docs/product-spec.md`.
- Verbatim import of Provisional Database Schema Revision 3 → `docs/database-schema-design.md`.
- Project governance documents: `MASTER_PROMPT.md`, `AGENTS.md`, `README.md`, `ROADMAP.md`, `TASKS.md`, `DECISIONS.md`.
- Review and workflow documents: `docs/schema-review-issues.md`, `docs/agent-workflow.md`, `docs/testing-strategy.md`, `docs/implementation-log.md`.
- Repository hygiene: `.gitignore`, `.env.example` (placeholders only).

Not completed in this milestone:

- Human review and approval of the Milestone 0 diff; no commit or PR yet.
- License decision (pending; no `LICENSE` file).
- Schema approval, Gate 1, migrations, application scaffold, dependencies, provisioning or authentication.

## Approved planning baseline (decisions only — not implemented)

| Area | Approved baseline | Source |
|---|---|---|
| Product model | Hybrid: single-restaurant demonstration first; future multi-restaurant platform | Product spec §2, §12 |
| Product Specification v1.0 | Approved 3 December 2026 | D-20 |
| Demo acceptance criteria | AC-01 through AC-12 approved; AC-12 tenant isolation validated via unit tests | D-21, §9 |
| Conceptual data model | Restaurant-rooted entities; all core tables include `restaurant_id` FK from MVP | D-19, §6 |
| Roles and authorization | Five user categories; permission matrix approved; Manager retained as distinct role; detailed rules open | D-11, §3 |
| Order/session lifecycle | Order state machine, session lifecycle, shared-table behavior, concurrency/recovery approach | D-12, D-13, D-14, D-18, §7 |
| Modifiers | Modifier groups/options and order-item modifier snapshots in scope | D-15 |
| Assistance | Deferred from MVP; schema entity only, no UI/notification flow | D-16 |
| Realtime baseline | Short-polling every 5 seconds is the source of truth | D-17 |
| Testing framework | Vitest + React Testing Library + Playwright | D-18 |
| Scope classification | Assistance deferred; admin menu management in scope; analytics and operational notifications deferred | D-10 |

## Product Specification §12 — Milestone 2 progress plan

This table reproduces the planning status recorded in the approved specification. It is a planning tracker, not evidence of implementation.

| # | Work package | Status |
|---|---|---|
| 1 | Product model | **Approved** — Hybrid: one-restaurant demo, future multi-restaurant platform |
| 2 | Product Specification v1.0 | **Approved** — D-20 |
| 3 | Demo acceptance criteria | **Approved** — Section 9 (D-21) |
| 4 | Database entities and relationships | **Approved conceptually** — Section 6 (D-19); schema design next |
| 5 | Roles and authorization | **Approved at matrix level** — Section 3 (D-11); detailed rules open |
| 6 | Order/session state machines and testing | **Approved** — Sections 7, 8, 9 (D-12, D-13, D-14, D-18); edge cases documented |
| 7 | Zero-budget hosting feasibility | **Pending** — D-08 open; provider assessment next |

## Gated work — not started

| Gate / work package | Status | Precondition |
|---|---|---|
| T-17: Schema design review | **In design review — not complete** | Resolve `docs/schema-review-issues.md`; human approval of Revision 3 or successor |
| Gate 1: Referential integrity validation | **Not complete** | Approved schema; validation before migration generation |
| Gate 3: Final RLS policy definition | **Not complete** | Authentication provider and identity → `staff_memberships` mapping decided |
| SQL migration generation | **Not started** | T-17 complete and Gate 1 passed; human review of generated SQL |
| Application scaffold (Next.js/TypeScript/Tailwind) | **Not started** | Milestone 0 approved; implementation milestone authorized |
| Authentication and authorization implementation | **Not started** | Auth provider decision; approved schema; RLS design finalized |
| Feature implementation (menu, QR, ordering, kitchen, waiter, sessions, billing simulation, audit) | **Not started** | Scaffold, schema and auth foundations |
| Automated test implementation | **Not started** | Framework setup within an authorized implementation milestone |
| CI/CD and branching automation | **Not started** | Open Priority 2 decision |
| Hosting/database provisioning and free-tier verification | **Not started** | D-08 assessment; explicit human approval |
| Pilot restaurant and sample content selection | **Not started** | Open Priority 4 decisions; legal sample menu/media (D-07) |

## Next milestone (proposed, not authorized)

**Milestone 1 — Implementation foundation.** Scope to be proposed only after Milestone 0 review, schema disposition and the prerequisite Priority 2 decisions. No Milestone 1 work has started, and this roadmap does not authorize it.