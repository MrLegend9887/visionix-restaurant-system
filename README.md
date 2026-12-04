# Visionix Restaurant System

Visionix is a QR-based restaurant ordering and operations system. A guest scans a table QR code, browses the menu, places an order and tracks its progress, while kitchen, waiter, manager and owner interfaces handle preparation, service and administration.

## Repository status

- **Current milestone:** M0 — Repository Foundation (documentation and repository hygiene only).
- **Product specification:** Approved v1.0 — `docs/product-spec.md` (approved 3 December 2026 under D-20).
- **Database schema:** Provisional Revision 3 — `docs/database-schema-design.md`. Design review only; **not approved for implementation**. T-17 remains in design review.
- **Implementation:** Not started. There is no application source code, no installed dependencies, no database migrations, no provisioned database, no authentication implementation and no hosting deployment.
- **License:** Decision pending. No `LICENSE` file is present.

## Approved technical direction

- Next.js, TypeScript, Tailwind CSS
- PostgreSQL via Supabase
- Vercel and GitHub
- Modular monolith
- Zero-budget development; no paid services or dependencies without explicit approval
- One primary AI coding agent with human review and testing

No ORM has been selected. Do not add one without human approval.

Free hosting and service tiers must be verified before provisioning. No free tier is assumed to be unlimited (D-08 remains open).

## Documentation map

| Document | Status | Purpose |
|---|---|---|
| `docs/product-spec.md` | Approved v1.0 | Canonical product requirements and acceptance criteria |
| `docs/database-schema-design.md` | Provisional Rev 3 | Schema design for human review; not for implementation |
| `DECISIONS.md` | Active record | Approved decisions D-10–D-21 and open decisions |
| `ROADMAP.md` | Active | Planning baseline vs. unimplemented work |
| `TASKS.md` | Active | Task checklist; no implementation marked complete |
| `docs/schema-review-issues.md` | Open findings | Human-review findings on the provisional schema |
| `MASTER_PROMPT.md` | Active | Master instructions for the AI coding agent |
| `AGENTS.md` | Active | Repository-specific agent operating rules |
| `docs/agent-workflow.md` | Active | Human/agent workflow, review and escalation rules |
| `docs/testing-strategy.md` | Planned | Approved testing framework and future test approach |
| `docs/implementation-log.md` | Active | Chronological record of actual changes |

## Non-negotiable constraints

- Zero-budget development only; no unapproved metered services.
- Do not generate database migrations while the schema is provisional.
- Do not provision databases or hosting, and do not implement authentication, during Milestone 0.
- Preserve approved product decisions; do not silently correct source documents.
- Server-calculated prices, backend authorization, tenant isolation and idempotent order submission are required (product spec §8).
- Guest QR access must not grant staff privileges; guest tracking must not expose unrelated orders.
- Realtime messages are not the source of truth; short-polling every 5 seconds is the approved baseline (D-17).
- Privileged credentials must never appear in public frontend code.

## Getting started

There is nothing to run yet. Application scaffolding begins only after the Milestone 0 diff is reviewed and the prerequisite decisions and schema gates are approved.
