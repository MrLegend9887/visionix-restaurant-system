# Testing Strategy — Visionix Restaurant System

## Current state

**No test framework is installed and no tests exist.** Milestone 0 is documentation-only. The only verification performed in this milestone is documentation verification: byte-for-byte comparison of the two canonical imports and review of created files.

This document records the approved testing direction and the intended strategy. It is not evidence of test coverage.

## Approved framework (D-18)

- **Vitest** — unit and integration-level tests.
- **React Testing Library (RTL)** — component tests.
- **Playwright** — end-to-end browser tests.

No additional paid testing service is approved.

## Test layers (when implementation is authorized)

| Layer | Scope | Examples |
|---|---|---|
| Unit (Vitest) | Domain logic and invariants | Server-side price/total calculation; order state transitions; idempotency-key conflict behavior; tenant-scoping rules; session lifecycle rules |
| Component (RTL) | UI states and accessibility-relevant behavior | Menu/cart states; kitchen queue status controls; bill-preview labeling of simulated payment; form labels and keyboard access |
| Integration (Vitest + test database) | Persistence constraints and concurrency | Unique active session per table; idempotent order insert; composite tenant FKs; snapshot immutability; RLS policies once finalized |
| End-to-end (Playwright) | Complete operational workflow | QR scan → menu → cart → submit → kitchen Preparing/Ready → waiter Served → bill preview → simulated payment → session close |

Integration tests that require PostgreSQL, RLS or migrations are blocked until the schema is approved, T-17 and Gate 1 are complete, and migrations are authorized.

## Acceptance-criteria coverage plan

| ID | Primary test level | Notes |
|---|---|---|
| AC-01 | E2E + integration | Valid QR resolves correct restaurant/table menu |
| AC-02 | E2E + unit | Valid cart persists and confirms |
| AC-03 | Unit + integration | Retry with same idempotency key creates no duplicate order |
| AC-04 | E2E + integration | Authorized kitchen queue receives order |
| AC-05 | E2E + unit | Preparing/Ready transitions reflected |
| AC-06 | E2E + unit | Authorized waiter transition to Served |
| AC-07 | E2E + unit | Tracking exposes only permitted order information |
| AC-08 | E2E + integration | Admin availability change reflected in customer menu |
| AC-09 | Unit + integration | Bill preview uses eligible order snapshots |
| AC-10 | Component + E2E | UI clearly states no real payment occurred |
| AC-11 | Integration + E2E | Closed session cannot accept old-session orders |
| AC-12 | **Unit tests (D-21)** | One tenant cannot access another tenant's records |

## Non-functional checks

- Mobile viewport coverage for the customer ordering flow.
- Keyboard access, readable contrast and labeled controls.
- Retry/duplicate-submission behavior under failed requests.
- Concurrency tests for first-order session creation and order-vs-closure races, once the database layer exists.

## Quality gates

- Until tests exist, verification is limited to documentation review and source-fidelity checks; do not claim otherwise.
- Once established, relevant tests must pass before a change is considered done.
- CI/CD automation is an open Priority 2 decision; no CI pipeline exists yet.
- No paid testing, monitoring or metered service may be introduced without approval.