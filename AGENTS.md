# AGENTS.md — Repository Guide for AI Agents

This file governs how AI agents work in this repository. `MASTER_PROMPT.md` defines the mission and non-negotiables; this file defines day-to-day operating rules.

## Repository map

| Path | Purpose |
|---|---|
| `docs/product-spec.md` | Approved Product Specification v1.0 (verbatim import) |
| `docs/database-schema-design.md` | Provisional Database Schema Revision 3 (verbatim import; not approved) |
| `docs/schema-review-issues.md` | Open human-review findings for the provisional schema |
| `docs/agent-workflow.md` | Human/agent workflow and review gates |
| `docs/testing-strategy.md` | Approved testing framework and planned coverage |
| `docs/implementation-log.md` | Chronological record of actual repository changes |
| `DECISIONS.md` | Approved decisions D-10–D-21 and open decisions |
| `ROADMAP.md` | Milestones, planning baseline and gated work |
| `TASKS.md` | Task status; implementation is not complete |
| `.env.example` | Placeholder environment variables only |

## Current operating mode

**Milestone 0: documentation and repository hygiene only.**

Allowed:
- Create/update the authorized documentation and hygiene files.
- Verify source fidelity and report discrepancies.

Prohibited:
- Application source code, framework initialization or dependency installation.
- Database migrations, SQL migration files, database provisioning.
- Authentication implementation.
- Paid services or unapproved dependencies.
- Commits or pull requests before human review of the complete diff.
- Marking T-17 or Gate 1 complete.

## Documentation rules

- Treat `docs/product-spec.md` and `docs/database-schema-design.md` as verbatim imports. Preserve their status lines and extraction artifacts.
- Report formatting or content discrepancies separately; never silently fix source documents.
- Keep `ROADMAP.md`, `TASKS.md` and `docs/implementation-log.md` truthful. Planning approval is not implementation.
- Do not invent decision IDs or approvals. New decisions require human approval and a record in `DECISIONS.md`.

## Engineering conventions (when implementation is authorized)

- TypeScript with Next.js App Router conventions; modular-monolith boundaries by domain (restaurant, menu, tables/QR, sessions, orders, kitchen, waiter, billing, audit).
- Tailwind CSS for styling.
- Server-owned pricing and totals; never trust client-submitted prices.
- Backend authorization on every staff operation; tenant-scoped data access on every query.
- Idempotent order submission using a client-generated UUID key; safe handling of concurrent first-order session creation.
- Immutable order/modifier/payment snapshots.
- Short-polling (5s) as the source of truth unless a later approved decision changes it.
- No Supabase service-role key in client-side code.
- Small, reviewable changes with tests appropriate to the change.

## Testing expectations

Approved framework (D-18): **Vitest + React Testing Library + Playwright**.

No test framework is installed and no tests exist yet. Do not claim otherwise. When implementation begins:

- Unit tests: domain logic, pricing, idempotency, tenant-isolation rules (AC-12 is validated via unit tests per D-21).
- Component tests: critical UI states with React Testing Library.
- End-to-end tests: the QR → order → kitchen → served → bill preview → session close workflow with Playwright.
- Database constraint/concurrency tests only after the schema is approved and migrations exist.

## Git and review workflow

- Work only on the assigned `arena/...` branch. Never switch to or push other branches.
- Do not commit or open a PR until the human reviewer approves the complete diff.
- No force pushes, no direct pushes to `main`, no merges without human approval.
- Report git status accurately in every completion report.

## Escalation

Ask before: ORM/auth/provider selection, new dependencies or services, free-tier provisioning, schema approval, migration generation, billing policy, license selection, or any change to approved decisions.