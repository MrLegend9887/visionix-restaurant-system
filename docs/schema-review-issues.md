# Schema Review Issues — Provisional Database Schema Revision 3

## Status

- **Schema status:** Provisional — design review only; **not approved for implementation**.
- **T-17:** In design review — **not complete**.
- **Gate 1:** **Not complete**.
- This log records outstanding human-review findings. It does not resolve them, and `docs/database-schema-design.md` has not been modified. Do not silently correct the schema; each item requires human disposition before approval.

## Required findings

### SR-01 — Idempotency payload hashing

**Source:** Provisional schema §7.3; `orders` table in §3.

§7.3 requires that a repeated `idempotency_key` with a different order payload (items, quantities, modifiers) be rejected with a conflict error, so the key binds to the exact original request. The `orders` table stores only `idempotency_key`; there is no canonical request representation or payload hash column/specification from which a server could determine that a retry payload differs.

**Human review needed:** Define the canonical payload representation, hashing approach, where the hash is stored, and the exact conflict behavior. Confirm this remains an application-layer check and how it interacts with the unique constraint.

**Status:** Open.

### SR-02 — Tenant-owned table count

**Source:** Provisional schema §11 checklist vs. §3 and §6.2.

The §11 checklist states “Composite tenant foreign keys specified | ✅ (all 16 tenant-owned tables)”. The schema actually defines **17** tenant-owned tables carrying `restaurant_id` (excluding the `restaurants` root):

`staff_memberships`, `dining_tables`, `qr_credentials`, `menu_categories`, `menu_items`, `modifier_groups`, `modifier_options`, `menu_item_modifier_groups`, `dining_sessions`, `orders`, `order_items`, `order_item_modifiers`, `order_status_history`, `order_tracking_credentials`, `payments`, `assistance_requests`, `audit_events`.

The RLS enable list in §6.2 also contains these 17 tables.

**Human review needed:** Correct the checklist count or document why a table is excluded from the claimed count. Verify the count again if tables are added or removed.

**Status:** Open.

### SR-03 — Session closure actor documentation

**Source:** Provisional schema §3 (`dining_sessions`), §7.2, §10.

The `closed_by` column comment says “references staff_memberships.id (nullable for system)”, and §10 lists `dining_sessions.closed_by` as nullable for the open force-close decision. However, the table CHECK constraint requires `closed_by IS NOT NULL` for both `closed` and `exceptionally_closed` statuses. Normal closure and exceptional closure therefore both require an actor, which conflicts with the “nullable for system” documentation. §7.2 also states that the authorized role for exceptional closure remains unresolved.

**Human review needed:** Clarify whether system-initiated closure is permitted and how a system actor is represented; align the column comment, CHECK constraint and §10. Decide the authorized force-close/exceptional-closure role (Priority 3) without inventing it in this milestone.

**Status:** Open.

### SR-04 — Section cross-references

**Source:** Provisional schema §11 checklist and body sections.

The §11 checklist entry “RLS design separated from auth config | ✅ (§9)” points to §9, but RLS design is in **§6**; §9 is the migration sequence. Other references (deletion/archival §8, unresolved decisions §10, generic audit references §12) must be verified as part of the same review.

**Human review needed:** Audit every intra-document section reference and correct the checklist/body references. Record the corrected references explicitly rather than silently editing.

**Status:** Open.

### SR-05 — Junction-table primary-key exception

**Source:** Provisional schema §1 (composite key strategy), §3 (`menu_item_modifier_groups`), §8.

Pattern A states `PRIMARY KEY (restaurant_id, id)` for all tenant-owned tables. `menu_item_modifier_groups` intentionally deviates: it has no `id` column and uses `PRIMARY KEY (restaurant_id, menu_item_id, modifier_group_id)`. §8 documents its explicit-cleanup lifecycle, but the primary-key exception is not called out as an approved exception to Pattern A.

**Human review needed:** Explicitly acknowledge/approve the junction-table PK exception and ensure the checklist and any future migration generation reflect it. Note that §12 generic audit references are a separate, already-documented exception to ordinary composite FKs.

**Status:** Open.

### SR-06 — Trigger specification

**Source:** Provisional schema §7.1, §9, §11.

§7.1 states the order state machine is “enforced by application + triggers”, but the document contains no `CREATE TRIGGER` statements, trigger-function specifications, transition-validation trigger design, or trigger entries in the migration sequence. The §11 checklist claims lifecycle constraints via “enums + state machines + CHECKs” without mentioning triggers.

**Human review needed:** Either specify the triggers (events, functions, transition rules, error behavior, migration placement) or remove/qualify the trigger claim so the enforcement model is unambiguous.

**Status:** Open.

### SR-07 — Currency validation wording

**Source:** Provisional schema §3 (`restaurants`, `payments`), §4, §11.

The `currency` CHECK (`currency ~ '^[A-Z]{3}$'`) validates only a three-uppercase-letter format; it does not validate membership in ISO 4217. The §11 checklist wording “Currency ISO code CHECK added” overstates the constraint. Separately, the §4 table for `restaurants` lists `currency` under unique constraints, but `currency` is not unique in the table definition.

**Human review needed:** Correct the wording to “three-letter uppercase format” or specify real ISO-code validation; remove `currency` from the §4 unique-constraints listing or add the missing constraint if one was intended. Confirm the same wording for `payments.currency`.

**Status:** Open.

### SR-08 — Assistance archival

**Source:** Provisional schema §3 (`assistance_requests`), §8, §10; product spec D-16.

§8 specifies “Archive when resolved; retain” with columns `resolved_at` and `resolved_by`, but there is no explicit archival marker or `archived_at` column, and `status` is free `TEXT NOT NULL DEFAULT 'pending'` with no CHECK or enum. The feature is deferred (D-16), and whether pending assistance blocks session closure is unresolved (Priority 3).

**Human review needed:** Define the archival mechanism and status vocabulary when the feature is un-deferred, and decide whether pending assistance blocks closure. Keep the feature deferred in MVP.

**Status:** Open.

### SR-09 — Duplicate modifier policy

**Source:** Provisional schema §3 (`order_item_modifiers`), §7.4, §10.

`order_item_modifiers` has no uniqueness constraint on `(restaurant_id, order_item_id, modifier_option_id)` and no quantity column. The schema does not state whether the same modifier option may be recorded multiple times for one order item, or how duplicates should be represented. §10 also leaves modifier min/max validation and “selected modifiers belong to menu item” validation to application + DB functions without specifying them.

**Human review needed:** Define the duplicate-selection policy (reject, merge, or allow with quantity semantics) and specify the validation mechanism for min/max selections and modifier-to-menu-item association. Preserve immutable snapshots (§7.4).

**Status:** Open.

## Additional documentation inconsistencies found during import review

### SR-10 — Migration file naming mismatch

**Source:** Provisional schema §3 SQL header comments vs. §9 migration sequence.

The file names embedded in §3 comments do not match the §9 table:

| §3 comment | §9 table |
|---|---|
| `001_restaurants_and_staff.sql` | `001_restaurants_staff.sql` |
| `002_tables_and_qr.sql` | `002_tables_qr.sql` |
| `003_menu_and_modifiers.sql` | `003_menu_modifiers.sql` |
| `004_sessions_orders_items_history.sql` | `004_sessions_orders.sql` |
| `006_audit_and_rls.sql` | `006_audit_rls.sql` |

**Human review needed:** Choose canonical migration file names before any migration is generated. No migration files exist, and none may be generated while the schema is provisional.

**Status:** Open.

### SR-11 — Guest re-entry credential: session token vs order-scoped tracking credential

**Source:** Product spec §7 (D-12, D-18); `DECISIONS.md` D-12; provisional schema §2 and §3 (`order_tracking_credentials`); D-13.

Product spec §7 and `DECISIONS.md` D-12 state that after a guest abandons the browser mid-session, "guest re-entry uses session token." The approved credential model referenced for this review specifies a separate **order-scoped** tracking credential, represented in the provisional schema by `order_tracking_credentials` (one unrevoked tracking credential per order, with `token_hash`, `expires_at` and `revoked_at`). The provisional schema defines no session-scoped guest re-entry token. It is therefore unclear whether guest re-entry should use a session-scoped credential, the order-scoped tracking credential, or another mechanism.

**Human review needed:** Decide and document the guest re-entry credential model and its relationship to D-12 session persistence/recovery and D-13 order tracking credentials. Do not resolve by assumption, and do not modify the canonical Product Specification or Schema Revision 3 as part of this review log.

**Status:** Open.

## Review completion rule

T-17 may be marked complete only when every open finding has a documented human disposition, the schema status is explicitly changed by the human reviewer, and Gate 1 referential-integrity validation has been performed. Until then, the schema remains provisional and no migrations or application code may be derived from it.