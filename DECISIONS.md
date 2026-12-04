# DECISIONS — Visionix Restaurant System

## Purpose and change control

This file preserves approved product decisions so they are not lost or silently changed. It is a record, not a source of new approvals.

- Approved decisions **D-10 through D-21** are preserved below from `docs/product-spec.md` (Approved v1.0).
- Do not invent decision details that are not present in the approved specification.
- New decisions require human approval and a new record here. Do not renumber or rewrite approved decisions.
- Where the specification marks a detail as proposed, open or subject to review, that caveat is preserved.

## Approved decisions (D-10 – D-21)

### D-10 — MVP scope classification
**Status:** Approved.

Blueprint items are classified as In/Out/Deferred for MVP. Customer assistance requests are deferred (D-16). Menu management is in scope for Admin (D-11). Analytics and operational notifications are deferred.

*Source: product spec §4.*

### D-11 — Roles and permission boundaries
**Status:** Approved at matrix level; detailed authorization rules remain open.

Manager is retained as a distinct role with proposed permissions (update prep, mark served, manage menu/tables/QR) subject to implementation review. The capability matrix in product spec §3 is the approved baseline. Menu management is in scope for Admin.

*Source: product spec §3, §4, §11, §12.*

### D-12 — Dining-session lifecycle and concurrency/recovery
**Status:** Approved.

A table has no active session until the first valid order creates one; subsequent valid orders join that active session. Session creation must be concurrency-safe. If a guest abandons the browser mid-session, the session persists server-side, staff can force-close with audit, and guest re-entry uses a session token.

*Source: product spec §6, §7.*

**Open human-review issue (SR-11):** Product spec §7 and this record refer to guest re-entry using a "session token", while the approved credential model specifies a separate order-scoped tracking credential. No resolution is recorded here. See `docs/schema-review-issues.md` SR-11.

### D-13 — Guest access boundaries and credential records
**Status:** Approved.

Guest QR access must not grant staff privileges. Guest tracking must not expose unrelated orders. QR and tracking credential records are part of the conceptual model.

*Source: product spec §6, §8.*

### D-14 — Shared-table behavior
**Status:** Approved.

Single session per table. Split bills are not supported in MVP. Session closure requires all orders to be Served/Cancelled.

*Source: product spec §7.*

### D-15 — Menu modifiers
**Status:** Approved.

The menu module includes categories, items, prices, availability and modifiers. Conceptual entities include `modifier_groups`, `modifier_options` and `order_item_modifiers`.

*Source: product spec §5, §6.*

### D-16 — Assistance requests deferred
**Status:** Approved.

Customer assistance requests are deferred from MVP. The entity exists in the schema, but there is no UI or notification flow in the first demo.

*Source: product spec §4, §5, §6.*

### D-17 — Realtime baseline
**Status:** Approved.

Realtime messages must not be treated as the source of truth. Short-polling every 5 seconds is the source-of-truth baseline.

*Source: product spec §8.*

### D-18 — State machines, recovery and testing framework
**Status:** Approved.

Order/session state machines, concurrency/recovery behavior and edge cases are documented and approved for implementation planning. The approved testing framework is **Vitest + React Testing Library + Playwright**.

Preserved caveats: exact cancellation permissions and allowed cancellation stages remain for implementation review; the authorized role for exceptional session closure remains unresolved (Priority 3).

*Source: product spec §7, §8, §9, §11, §12; provisional schema §7.2 records the closure-role caveat.*

### D-19 — Restaurant-rooted tenant data model
**Status:** Approved.

The data model distinguishes restaurants and associates restaurant-owned records with the correct restaurant from the beginning. All core tables include a `restaurant_id` FK from MVP; the single-restaurant demo seeds one row. The first demonstration does not need a public restaurant registration system. Every restaurant's data must be isolated from other restaurants.

*Source: product spec §2, §6, §8.*

### D-20 — Product Specification v1.0 approval
**Status:** Approved 3 December 2026.

Product Specification v1.0 is approved. The product model and technology direction are approved, and the detailed workflows and functional scope are approved per D-10 through D-21.

*Source: product spec document status and §12.*

### D-21 — Demo acceptance criteria
**Status:** Approved.

Acceptance criteria AC-01 through AC-12 in product spec §9 are approved. AC-12 (restaurant data isolation) is validated via unit tests.

*Source: product spec §8, §9, §12.*

## Earlier decision references (not part of the approved D-10–D-21 set)

The approved specification references D-07 and D-08 but does not define D-01 through D-09. Their full text is not present in the imported canonical documents and must not be invented.

| Decision | Subject as referenced | Status |
|---|---|---|
| D-07 | Legal sample menu and media for the first pilot | Open (Priority 4) |
| D-08 | Suitable hosting and database free tiers; provider assessment required | Open (Priority 4); zero-budget hosting feasibility pending |

## Open and pending decisions (not approvals)

### Technical architecture (Priority 2)

| Decision | Current status |
|---|---|
| Modular monolith architecture | **Original Product Specification §11 status:** Proposed. **Later Milestone 0 technical direction (2026-12-04):** named as approved technical direction. No new decision ID is assigned; the high-level modular-monolith direction is approved; detailed architecture decisions, including module boundaries and data-access patterns, remain open. |
| Final database schema | Open — Provisional Revision 3 is in design review; T-17 not complete |
| Authentication provider and setup | Open |
| Identity → `staff_memberships` mapping | Open |
| Detailed role-based authorization rules | Open — matrix approved at D-11 |
| Realtime mechanism | Open — short-polling baseline approved at D-17 |
| ORM | **Not selected — requires human approval** |
| Testing framework | Approved at D-18: Vitest + React Testing Library + Playwright |
| CI/CD and branching automation | Open |
| Error monitoring and observability | Open |
| Backup and recovery approach | Open |
| Data retention and deletion | Open |
| Detailed RLS policies | Open — Gate 3; policy templates only in the provisional schema |

### Billing and operations (Priority 3)

Open: tax-inclusive vs tax-exclusive prices; applicable taxes and service charges; rounding rules; tips, discounts and complimentary items; overpayment/underpayment handling; payment correction and void policy; receipt requirements; who can force-close a session; whether pending assistance blocks closure; tracking credential expiry duration; `assistance_requests.request_type` vocabulary.

No real billing system may be represented as production-ready until these are resolved and validated.

### Commercial and deployment (Priority 4)

Open: first pilot restaurant; legal sample menu/media (D-07); suitable free tiers (D-08); behavior when free-tier limits are reached; eventual restaurant pricing model; the measurable problem restaurants will pay to solve.

### Repository governance

- **License:** Pending. No `LICENSE` file exists; do not create one without approval.
- **Free-tier verification:** Required and must be recorded before any provisioning. No free tier is assumed unlimited.