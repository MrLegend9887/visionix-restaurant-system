**# Visionix Restaurant System**

**## Provisional Database Schema — Revision 3**



**\*\*Status:\*\*** Design review — not approved for implementation. Derived from \`docs/product-spec.md\` (approved) and schema review findings.



**---**



**### 1. Design Principles**



\| Principle | Decision |

\|-----------|----------|

\| Database | PostgreSQL (via Supabase) — verified version 15+ |

\| Primary keys | **\*\*UUID v4 (\`gen_random_uuid()\`)\*\*** — UUID v7 not natively supported in PostgreSQL 15 without extensions; v4 is adequate for this project. If UUID v7 is later required, a verified extension (e.g., \`uuid-ossp\` with \`uuid_generate_v7()\` or \`pg_uuidv7\`) must be evaluated for the target Supabase version. |

\| Tenant model | Shared database, tenant-scoped records via \`restaurant_id\` |

\| Composite key strategy | **\*\*Pattern A\*\***: \`PRIMARY KEY (restaurant_id, id)\` for all tenant-owned tables. The \`restaurants\` table uses \`id\` as PK (no \`restaurant_id\`). |

\| Foreign keys | Composite FKs referencing \`(restaurant_id, id)\` on parent tables |

\| Deletion policy | Per-entity (see §10) — no blanket soft-delete; **\*\*protected records never cascade-deleted\*\*** |

\| Historical preservation | Order, modifier, payment snapshots are immutable |

\| Authentication | Provider-agnostic identity mapping (\`auth_provider\`, \`auth_subject\`) |

\| RLS | Designed separately from auth provider (§9); tenant context set by trusted server component |



**---**



**### 2. Entity and Relationship Specification**



\`\`\`

restaurants (root)

  │

  ├── staff_memberships

  ├── dining_tables

  │       └── qr_credentials

  ├── menu_categories

  │       └── menu_items

  │               ├── menu_item_modifier_groups (junction)

  │               │       └── modifier_groups

  │               │               └── modifier_options

  │               └── order_items (snapshot at order time)

  ├── dining_sessions

  │       ├── orders

  │       │       ├── order_items

  │       │       │       └── order_item_modifiers

  │       │       └── order_status_history

  │       │       └── order_tracking_credentials

  │       ├── payments

  │       └── assistance_requests

  └── audit_events (spans all; actor nullable)

\`\`\`



**\*\*Cardinalities:\*\***

\- Restaurant → Staff: 1:N

\- Restaurant → Tables: 1:N

\- Table → QR Credentials: 1:N (one unrevoked at a time)

\- Restaurant → Categories: 1:N

\- Category → Items: 1:N

\- Item ↔ Modifier Groups: M:N via \`menu_item_modifier_groups\`

\- Modifier Group → Options: 1:N

\- Table → Sessions: 1:N (only one \`open\` at a time)

\- Session → Orders: 1:N

\- Order → Items: 1:N

\- Item → Modifiers: 1:N

\- Order → Status History: 1:N

\- Order → Tracking Credentials: 1:N (one unrevoked per order)

\- Session → Payments: 1:N

\- Session → Assistance Requests: 1:N (deferred)

\- All → Audit Events: 1:N (nullable actor)



**---**



**### 3. Table Definitions**



**#### 3.1 Enum Types (created in migration 000)**



\`\`\`sql

\-- 000_enums.sql

CREATE TYPE restaurant_status AS ENUM ('active', 'inactive', 'closed');

CREATE TYPE table_status AS ENUM ('available', 'reserved', 'maintenance');

CREATE TYPE staff_role AS ENUM ('owner_admin', 'manager', 'kitchen', 'waiter');

CREATE TYPE membership_status AS ENUM ('active', 'deactivated');

CREATE TYPE session_status AS ENUM ('open', 'closed', 'exceptionally_closed');

CREATE TYPE order_status AS ENUM ('received', 'preparing', 'ready', 'served', 'cancelled');

CREATE TYPE payment_type AS ENUM ('simulated', 'manual'); -- MVP only

CREATE TYPE payment_status AS ENUM ('recorded', 'voided');

\`\`\`



**#### 3.2 Core Tables**



\`\`\`sql

\-- 001_restaurants_and_staff.sql

CREATE TABLE restaurants (

  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

  name TEXT NOT NULL,

  slug TEXT NOT NULL UNIQUE,

  status restaurant_status NOT NULL DEFAULT 'active',

  timezone TEXT NOT NULL DEFAULT 'UTC',

  currency TEXT NOT NULL DEFAULT 'INR' CHECK (currency \~ '^[A-Z]{3}$'),

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()

);



CREATE TABLE staff_memberships (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  auth_provider TEXT NOT NULL,

  auth_subject TEXT NOT NULL,

  role staff_role NOT NULL,

  status membership_status NOT NULL DEFAULT 'active',

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  UNIQUE (restaurant_id, auth_provider, auth_subject)

);



\-- 002_tables_and_qr.sql

CREATE TABLE dining_tables (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  label TEXT NOT NULL,

  status table_status NOT NULL DEFAULT 'available',

  deleted_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id)

);



\-- One active (non-deleted) label per restaurant

CREATE UNIQUE INDEX unique_active_table_label

  ON dining_tables (restaurant_id, label)

  WHERE deleted_at IS NULL;



CREATE TABLE qr_credentials (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  dining_table_id UUID NOT NULL,

  token_hash TEXT NOT NULL,

  revoked_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  UNIQUE (token_hash),

  FOREIGN KEY (restaurant_id, dining_table_id)

    REFERENCES dining_tables (restaurant_id, id) ON DELETE RESTRICT

);



\-- One unrevoked QR credential per table

CREATE UNIQUE INDEX one_active_qr_per_table

  ON qr_credentials (restaurant_id, dining_table_id)

  WHERE revoked_at IS NULL;



\-- 003_menu_and_modifiers.sql

CREATE TABLE menu_categories (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  name TEXT NOT NULL,

  display_order INT NOT NULL DEFAULT 0,

  is_active BOOLEAN NOT NULL DEFAULT true,

  deleted_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id)

);



CREATE TABLE menu_items (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  category_id UUID NOT NULL,

  name TEXT NOT NULL,

  description TEXT,

  base_price_cents INT NOT NULL CHECK (base_price_cents >= 0),

  is_available BOOLEAN NOT NULL DEFAULT true,

  deleted_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, category_id)

    REFERENCES menu_categories (restaurant_id, id) ON DELETE RESTRICT

);



CREATE TABLE modifier_groups (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  name TEXT NOT NULL,

  min_selections INT NOT NULL DEFAULT 0 CHECK (min_selections >= 0),

  max_selections INT NOT NULL DEFAULT 1 CHECK (max_selections >= min_selections),

  deleted_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id)

);



CREATE TABLE modifier_options (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  modifier_group_id UUID NOT NULL,

  name TEXT NOT NULL,

  price_delta_cents INT NOT NULL DEFAULT 0 CHECK (price_delta_cents >= -100000), -- policy: max discount 1000.00

  is_available BOOLEAN NOT NULL DEFAULT true,

  deleted_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, modifier_group_id)

    REFERENCES modifier_groups (restaurant_id, id) ON DELETE RESTRICT

);



\-- Junction table: deletion follows parent items/groups explicitly (no CASCADE)

CREATE TABLE menu_item_modifier_groups (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  menu_item_id UUID NOT NULL,

  modifier_group_id UUID NOT NULL,

  display_order INT NOT NULL DEFAULT 0,

  PRIMARY KEY (restaurant_id, menu_item_id, modifier_group_id),

  FOREIGN KEY (restaurant_id, menu_item_id)

    REFERENCES menu_items (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, modifier_group_id)

    REFERENCES modifier_groups (restaurant_id, id) ON DELETE RESTRICT

);



\-- 004_sessions_orders_items_history.sql

CREATE TABLE dining_sessions (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  dining_table_id UUID NOT NULL,

  status session_status NOT NULL DEFAULT 'open',

  opened_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  closed_at TIMESTAMPTZ,

  closed_by UUID, -- references staff_memberships.id (nullable for system)

  close_reason TEXT,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, dining_table_id)

    REFERENCES dining_tables (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, closed_by)

    REFERENCES staff_memberships (restaurant_id, id) ON DELETE RESTRICT,

  CHECK (

    -- open: no closure fields

    (status = 'open'

      AND closed_at IS NULL

      AND closed_by IS NULL

      AND close_reason IS NULL)

    OR

    -- closed: timestamp + actor, no reason

    (status = 'closed'

      AND closed_at IS NOT NULL

      AND closed_by IS NOT NULL

      AND close_reason IS NULL)

    OR

    -- exceptionally_closed: timestamp + actor + non-empty reason

    (status = 'exceptionally_closed'

      AND closed_at IS NOT NULL

      AND closed_by IS NOT NULL

      AND close_reason IS NOT NULL

      AND length(trim(close_reason)) > 0)

  )

);



\-- One active session per table (enforced at database level)

CREATE UNIQUE INDEX one_active_session_per_table

  ON dining_sessions (restaurant_id, dining_table_id)

  WHERE status = 'open';



CREATE TABLE orders (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  dining_session_id UUID NOT NULL,

  idempotency_key UUID NOT NULL,

  status order_status NOT NULL DEFAULT 'received',

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  UNIQUE (restaurant_id, idempotency_key),

  FOREIGN KEY (restaurant_id, dining_session_id)

    REFERENCES dining_sessions (restaurant_id, id) ON DELETE RESTRICT

);



CREATE TABLE order_items (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  order_id UUID NOT NULL,

  menu_item_id UUID NOT NULL,

  item_name_snapshot TEXT NOT NULL,

  quantity INT NOT NULL CHECK (quantity > 0),

  unit_price_cents_snapshot INT NOT NULL CHECK (unit_price_cents_snapshot >= 0),

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, order_id)

    REFERENCES orders (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, menu_item_id)

    REFERENCES menu_items (restaurant_id, id) ON DELETE RESTRICT

);



CREATE TABLE order_item_modifiers (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  order_item_id UUID NOT NULL,

  modifier_option_id UUID NOT NULL,

  option_name_snapshot TEXT NOT NULL,

  price_delta_cents_snapshot INT NOT NULL CHECK (price_delta_cents_snapshot >= -100000),

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, order_item_id)

    REFERENCES order_items (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, modifier_option_id)

    REFERENCES modifier_options (restaurant_id, id) ON DELETE RESTRICT

);



CREATE TABLE order_status_history (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  order_id UUID NOT NULL,

  from_status order_status,

  to_status order_status NOT NULL,

  changed_by UUID, -- references staff_memberships.id (nullable for system)

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, order_id)

    REFERENCES orders (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, changed_by)

    REFERENCES staff_memberships (restaurant_id, id) ON DELETE RESTRICT

);



\-- 005_tracking_payments_assistance.sql

CREATE TABLE order_tracking_credentials (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  order_id UUID NOT NULL,

  token_hash TEXT NOT NULL,

  expires_at TIMESTAMPTZ NOT NULL,

  revoked_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  UNIQUE (token_hash),

  FOREIGN KEY (restaurant_id, order_id)

    REFERENCES orders (restaurant_id, id) ON DELETE RESTRICT

);



\-- One unrevoked tracking credential per order

CREATE UNIQUE INDEX one_active_tracking_token_per_order

  ON order_tracking_credentials (restaurant_id, order_id)

  WHERE revoked_at IS NULL;



CREATE TABLE payments (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  dining_session_id UUID NOT NULL,

  amount_cents INT NOT NULL CHECK (amount_cents >= 0),

  currency TEXT NOT NULL DEFAULT 'INR' CHECK (currency \~ '^[A-Z]{3}$'),

  payment_type payment_type NOT NULL,

  status payment_status NOT NULL DEFAULT 'recorded',

  recorded_by UUID NOT NULL, -- references staff_memberships.id

  void_reason TEXT,

  voided_by UUID,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, dining_session_id)

    REFERENCES dining_sessions (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, recorded_by)

    REFERENCES staff_memberships (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, voided_by)

    REFERENCES staff_memberships (restaurant_id, id) ON DELETE RESTRICT,

  CHECK (

    -- recorded: no void fields

    (status = 'recorded' AND voided_by IS NULL AND void_reason IS NULL)

    OR

    -- voided: voided_by + non-empty reason

    (status = 'voided' AND voided_by IS NOT NULL AND void_reason IS NOT NULL AND length(trim(void_reason)) > 0)

  )

);



CREATE TABLE assistance_requests (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  dining_session_id UUID NOT NULL,

  request_type TEXT NOT NULL, -- deferred; define when implemented

  status TEXT NOT NULL DEFAULT 'pending',

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  resolved_at TIMESTAMPTZ,

  resolved_by UUID,

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, dining_session_id)

    REFERENCES dining_sessions (restaurant_id, id) ON DELETE RESTRICT,

  FOREIGN KEY (restaurant_id, resolved_by)

    REFERENCES staff_memberships (restaurant_id, id) ON DELETE RESTRICT

);



\-- 006_audit_and_rls.sql

CREATE TABLE audit_events (

  restaurant_id UUID NOT NULL REFERENCES restaurants (id) ON DELETE RESTRICT,

  id UUID NOT NULL DEFAULT gen_random_uuid(),

  actor_membership_id UUID, -- nullable: system-generated events

  entity_type TEXT NOT NULL,

  entity_id UUID NOT NULL,

  action TEXT NOT NULL,

  reason TEXT,

  metadata JSONB,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),

  PRIMARY KEY (restaurant_id, id),

  FOREIGN KEY (restaurant_id, actor_membership_id)

    REFERENCES staff_memberships (restaurant_id, id) ON DELETE RESTRICT

);



\-- Audit event: session exceptionally closed

\-- Audit event: payment voided

\-- Audit event: QR credential revoked

\-- Audit event: menu item archived

\`\`\`



**---**



**### 4. Primary Keys, Foreign Keys, Unique Constraints**



\| Table | PK | Unique Constraints | Composite FKs |

\|-------|-----|-------------------|---------------|

\| \`restaurants\` | \`id\` | \`slug\`, \`currency\` ISO format | — |

\| \`staff_memberships\` | \`(restaurant_id, id)\` | \`(restaurant_id, auth_provider, auth_subject)\` | → \`restaurants(id)\` ON DELETE RESTRICT |

\| \`dining_tables\` | \`(restaurant_id, id)\` | \`(restaurant_id, label) WHERE deleted_at IS NULL\` | → \`restaurants(id)\` ON DELETE RESTRICT |

\| \`qr_credentials\` | \`(restaurant_id, id)\` | \`token_hash\`, \`(restaurant_id, dining_table_id) WHERE revoked_at IS NULL\` | → \`dining_tables(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`menu_categories\` | \`(restaurant_id, id)\` | — | → \`restaurants(id)\` ON DELETE RESTRICT |

\| \`menu_items\` | \`(restaurant_id, id)\` | — | → \`menu_categories(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`modifier_groups\` | \`(restaurant_id, id)\` | — | → \`restaurants(id)\` ON DELETE RESTRICT |

\| \`modifier_options\` | \`(restaurant_id, id)\` | — | → \`modifier_groups(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`menu_item_modifier_groups\` | \`(restaurant_id, menu_item_id, modifier_group_id)\` | — | → \`menu_items(restaurant_id, id)\` ON DELETE RESTRICT, → \`modifier_groups(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`dining_sessions\` | \`(restaurant_id, id)\` | \`(restaurant_id, dining_table_id) WHERE status='open'\` | → \`dining_tables(restaurant_id, id)\` ON DELETE RESTRICT, → \`staff_memberships(restaurant_id, id)\` ON DELETE RESTRICT (closed_by) |

\| \`orders\` | \`(restaurant_id, id)\` | \`(restaurant_id, idempotency_key)\` | → \`dining_sessions(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`order_items\` | \`(restaurant_id, id)\` | — | → \`orders(restaurant_id, id)\` ON DELETE RESTRICT, → \`menu_items(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`order_item_modifiers\` | \`(restaurant_id, id)\` | — | → \`order_items(restaurant_id, id)\` ON DELETE RESTRICT, → \`modifier_options(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`order_status_history\` | \`(restaurant_id, id)\` | — | → \`orders(restaurant_id, id)\` ON DELETE RESTRICT, → \`staff_memberships(restaurant_id, id)\` ON DELETE RESTRICT (changed_by) |

\| \`order_tracking_credentials\` | \`(restaurant_id, id)\` | \`token_hash\`, \`(restaurant_id, order_id) WHERE revoked_at IS NULL\` | → \`orders(restaurant_id, id)\` ON DELETE RESTRICT |

\| \`payments\` | \`(restaurant_id, id)\` | — | → \`dining_sessions(restaurant_id, id)\` ON DELETE RESTRICT, → \`staff_memberships(restaurant_id, id)\` ON DELETE RESTRICT (recorded_by, voided_by) |

\| \`assistance_requests\` | \`(restaurant_id, id)\` | — | → \`dining_sessions(restaurant_id, id)\` ON DELETE RESTRICT, → \`staff_memberships(restaurant_id, id)\` ON DELETE RESTRICT (resolved_by) |

\| \`audit_events\` | \`(restaurant_id, id)\` | — | → \`staff_memberships(restaurant_id, id)\` ON DELETE RESTRICT (actor_membership_id, nullable) |



**---**



**### 5. Index Definitions**



\| Table | Index | Purpose |

\|-------|-------|---------|

\| \`staff_memberships\` | \`(restaurant_id, auth_provider, auth_subject)\` UNIQUE | Auth lookup |

\| \`dining_tables\` | \`(restaurant_id, label) WHERE deleted_at IS NULL\` UNIQUE | Admin lookup (excludes soft-deleted) |

\| \`qr_credentials\` | \`token_hash\` UNIQUE | QR validation |

\| \`qr_credentials\` | \`(restaurant_id, dining_table_id) WHERE revoked_at IS NULL\` UNIQUE | **\*\*One unrevoked QR per table\*\*** |

\| \`menu_items\` | \`(restaurant_id, category_id, is_available)\` | Menu browsing |

\| \`modifier_options\` | \`(restaurant_id, modifier_group_id)\` | Modifier selection |

\| \`dining_sessions\` | \`(restaurant_id, dining_table_id) WHERE status='open'\` UNIQUE | **\*\*Critical\*\***: one active session per table |

\| \`orders\` | \`(restaurant_id, idempotency_key)\` UNIQUE | Idempotent order submission |

\| \`orders\` | \`(restaurant_id, dining_session_id, created_at)\` | Session order history |

\| \`orders\` | \`(restaurant_id, status, created_at)\` | Kitchen/waiter queue queries |

\| \`order_items\` | \`(restaurant_id, order_id)\` | Order detail |

\| \`order_status_history\` | \`(restaurant_id, order_id, created_at)\` | Status timeline |

\| \`order_tracking_credentials\` | \`token_hash\` UNIQUE | Guest tracking |

\| \`order_tracking_credentials\` | \`(restaurant_id, order_id) WHERE revoked_at IS NULL\` UNIQUE | **\*\*One unrevoked tracking token per order\*\*** |

\| \`payments\` | \`(restaurant_id, dining_session_id)\` | Session billing |

\| \`audit_events\` | \`(restaurant_id, created_at)\` | Audit log pagination |



**\*\*Do not\*\*** add indexes preemptively. Add only when query patterns justify them.



**---**



**### 6. Tenant Isolation and RLS Design**



**#### 6.1 Composite FK Strategy (Enforced at the Database Level)**

Every tenant-owned table has \`restaurant_id\` as the first PK column. All FKs are composite: \`(restaurant_id, referenced_id)\`. This guarantees referential integrity within a tenant at the database level. **\*\*No ON DELETE CASCADE on protected operational records.\*\***



**#### 6.2 Row-Level Security (RLS) — Design Template, Not Implemented Boundary**

RLS policies are **\*\*designed separately from authentication provider configuration\*\***.



\`\`\`sql

\-- Enable RLS on all tenant-owned tables

ALTER TABLE staff_memberships ENABLE ROW LEVEL SECURITY;

ALTER TABLE dining_tables ENABLE ROW LEVEL SECURITY;

ALTER TABLE qr_credentials ENABLE ROW LEVEL SECURITY;

ALTER TABLE menu_categories ENABLE ROW LEVEL SECURITY;

ALTER TABLE menu_items ENABLE ROW LEVEL SECURITY;

ALTER TABLE modifier_groups ENABLE ROW LEVEL SECURITY;

ALTER TABLE modifier_options ENABLE ROW LEVEL SECURITY;

ALTER TABLE menu_item_modifier_groups ENABLE ROW LEVEL SECURITY;

ALTER TABLE dining_sessions ENABLE ROW LEVEL SECURITY;

ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

ALTER TABLE order_items ENABLE ROW LEVEL SECURITY;

ALTER TABLE order_item_modifiers ENABLE ROW LEVEL SECURITY;

ALTER TABLE order_status_history ENABLE ROW LEVEL SECURITY;

ALTER TABLE order_tracking_credentials ENABLE ROW LEVEL SECURITY;

ALTER TABLE payments ENABLE ROW LEVEL SECURITY;

ALTER TABLE assistance_requests ENABLE ROW LEVEL SECURITY;

ALTER TABLE audit_events ENABLE ROW LEVEL SECURITY;



\-- Policy template (to be completed when auth mapping is decided):

\-- CREATE POLICY tenant_isolation ON \<table>

\--   USING (restaurant_id = current_setting('app.current_restaurant_id')::uuid);

\-- The session variable \`app.current_restaurant_id\` MUST be set by a TRUSTED

\-- server-side component (middleware/API layer) AFTER:

\--   1. Authenticating the staff identity via the configured provider

\--   2. Verifying the identity's restaurant membership in staff_memberships

\--   3. Confirming the membership status is 'active'

\-- Untrusted clients MUST NEVER be able to execute SET app.current_restaurant_id.

\`\`\`



**\*\*Key point:\*\*** RLS policy definition requires the authentication identity → \`staff_memberships\` mapping. Since the auth provider is open (Priority 2), RLS policies are **\*\*documented as templates\*\*** here and will be finalized in Gate 3. **\*\*Enabling RLS alone does not provide security; the trusted context establishment is the security boundary.\*\***



**#### 6.3 Service-Role Credential Handling**

\- Service-role key **\*\*never\*\*** used in client-side code.

\- Backend API routes use service role only for:

  - Webhook handling (if any)

  - Background jobs that bypass RLS intentionally

  - Migration execution

\- All user-facing queries run with RLS enforced.



**---**



**### 7. Order and Session Lifecycle Constraints**



**#### 7.1 Order State Machine (enforced by application + triggers)**

\`\`\`

received → preparing → ready → served

                ↓

            cancelled (terminal)

\`\`\`

\- Transitions validated in backend; invalid transitions rejected.

\- \`order_status_history\` captures every transition with actor.



**#### 7.2 Session State Machine (Corrected: Alternative Terminal Outcomes)**

\`\`\`

no active session

      ↓ first valid order

open session

      ↓ all orders served/cancelled + staff action

closed session              exceptionally_closed session

      (normal)                           (audit + reason required)

\`\`\`

\- \`dining_sessions.status\` tracks this.

\- Partial unique index guarantees at most one \`open\` session per table.

\- Normal closure: all orders \`served\` or \`cancelled\`; \`closed_at\` set; \`closed_by\` set; \`close_reason\` NULL.

\- Exceptional closure: \`status='exceptionally_closed'\`; \`closed_at\` set; \`closed_by\` set; \`close_reason\` NOT NULL; audit event recorded.

\- **\*\*CHECK constraint on \`dining_sessions\` enforces timestamp/reason consistency\*\*** (see table definition — mutually exclusive cases for each status).

\- The authorized role for exceptional closure remains **\*\*unresolved\*\*** (Priority 3). Do not invent that permission.



**#### 7.3 Idempotent Order Submission**

\- Client generates \`idempotency_key\` (UUID) per submission attempt.

\- \`orders.idempotency_key\` is \`UUID NOT NULL\` with \`UNIQUE (restaurant_id, idempotency_key)\`.

\- Server returns existing order on conflict.

\- **\*\*Repeated key with different payload:\*\*** If a request arrives with an existing \`idempotency_key\` but different order payload (items, quantities, modifiers), the server must reject it with a conflict error — the idempotency key binds to the exact original request.



**#### 7.4 Historical Snapshots (Immutable)**

\- \`order_items\`: \`item_name_snapshot\`, \`unit_price_cents_snapshot\`

\- \`order_item_modifiers\`: \`option_name_snapshot\`, \`price_delta_cents_snapshot\`

\- \`payments\`: amount, currency, type recorded at time of payment

\- Menu price changes **\*\*do not\*\*** affect existing orders.



**#### 7.5 Concurrency Coordination: Order Submission + Session Closure**



**\*\*Existing session (open):\*\***

\- Session closure and order submission both require access to \`dining_sessions\`.

\- **\*\*Strategy:\*\*** Use \`SELECT ... FOR UPDATE\` on the session row at the start of both operations.

\- Order submission:

  1. \`BEGIN\`

  2. \`SELECT \* FROM dining_sessions WHERE ... FOR UPDATE\`

  3. Verify status = 'open'

  4. Insert order (idempotency key prevents duplicates)

  5. \`COMMIT\`

\- Session closure:

  1. \`BEGIN\`

  2. \`SELECT \* FROM dining_sessions WHERE ... FOR UPDATE\`

  3. Verify all orders in terminal states

  4. Update session status, closed_at, closed_by, close_reason

  5. \`COMMIT\`

\- Row lock serializes concurrent closure vs. new order attempts.



**\*\*First-order concurrency (no active session yet):\*\***

\- Two customers submit first order simultaneously for the same table.

\- Neither transaction finds an existing \`open\` session.

\- Both attempt \`INSERT INTO dining_sessions ...\`.

\- The partial unique index \`one_active_session_per_table\` allows exactly one to succeed.

\- The losing transaction receives a unique constraint violation (error code \`23505\`).

\- **\*\*Recovery:\*\***

  1. The failed transaction **\*\*must be rolled back\*\*** (or rolled back to a savepoint established before the INSERT) because PostgreSQL leaves the transaction in an aborted state after a constraint violation.

  2. After rollback, \`SELECT \* FROM dining_sessions WHERE restaurant_id = $1 AND dining_table_id = $2 AND status = 'open'\` to retrieve the winning session.

  3. Retry the order insert using the **\*\*same \`idempotency_key\`\*\*** (which is still unused because the original order insert was part of the rolled-back transaction).

\- This pattern ensures exactly one session is created and both orders can join it.



**---**



**### 8. Deletion and Archival Policy (Per Entity — Aligned with Columns)**



\| Entity | Policy | Columns | Rationale |

\|--------|--------|---------|-----------|

\| \`restaurants\` | Never delete | \`status='closed'\` for deactivation | Tenant root |

\| \`staff_memberships\` | Deactivate (\`status='deactivated'\`) | \`status\` column | Preserve audit trail |

\| \`dining_tables\` | Archive (\`status='maintenance'\`) + soft delete | \`status\`, \`deleted_at\` | Physical tables repurposed |

\| \`qr_credentials\` | Revoke (\`revoked_at\`); never delete | \`revoked_at\` | Token hash uniqueness |

\| \`menu_categories\` | Archive (\`is_active=false\`); soft delete | \`is_active\`, \`deleted_at\` | Historical orders reference |

\| \`menu_items\` | Archive (\`is_available=false\`); soft delete | \`is_available\`, \`deleted_at\` | Snapshots preserve name/price |

\| \`modifier_groups\` | Archive; soft delete | \`deleted_at\` | Historical snapshots |

\| \`modifier_options\` | Archive; soft delete | \`deleted_at\` | Historical snapshots |

\| \`menu_item_modifier_groups\` | Explicit cleanup with parents | — | Junction; no independent lifecycle. Both FKs are RESTRICT; application must delete junction rows before or in same transaction as parent deletion. |

\| \`dining_sessions\` | Never delete | \`status\` tracks lifecycle | Operational record |

\| \`orders\` | **\*\*Never delete\*\*** | — | Immutable financial record |

\| \`order_items\` | **\*\*Never delete\*\*** | — | Part of immutable order |

\| \`order_item_modifiers\` | **\*\*Never delete\*\*** | — | Part of immutable order |

\| \`order_status_history\` | **\*\*Never delete\*\*** | — | Audit trail |

\| \`order_tracking_credentials\` | Expire/revoke; retain | \`expires_at\`, \`revoked_at\` | Token hash uniqueness. **\*\*Expiry/revocation:\*\*** background job or on-revoke call sets \`revoked_at = now()\`. Expired tokens are explicitly revoked so the partial unique index releases the slot. |

\| \`payments\` | **\*\*Never delete\*\***; void via \`status='voided'\` | \`status\`, \`voided_by\`, \`void_reason\` | Financial integrity |

\| \`assistance_requests\` | Archive when resolved; retain | \`resolved_at\`, \`resolved_by\` | Deferred feature |

\| \`audit_events\` | **\*\*Append-only; never delete\*\*** | — | Compliance and debugging |



**\*\*Soft delete implementation\*\*** (where used): \`deleted_at TIMESTAMPTZ\` column; queries filter \`WHERE deleted_at IS NULL\`. Unique indexes account for soft delete: \`UNIQUE (restaurant_id, label) WHERE deleted_at IS NULL\`.



**---**



**### 9. Revised Migration Sequence**



\| Migration | File | Scope | Dependencies |

\|-----------|------|-------|--------------|

\| 000 | \`000_enums.sql\` | Enum type definitions | — |

\| 001 | \`001_restaurants_staff.sql\` | \`restaurants\`, \`staff_memberships\` | 000 |

\| 002 | \`002_tables_qr.sql\` | \`dining_tables\`, \`qr_credentials\` + active QR index | 001 |

\| 003 | \`003_menu_modifiers.sql\` | \`menu_categories\`, \`menu_items\`, \`modifier_groups\`, \`modifier_options\`, \`menu_item_modifier_groups\` + CHECK constraints | 001 |

\| 004 | \`004_sessions_orders.sql\` | \`dining_sessions\`, \`orders\`, \`order_items\`, \`order_item_modifiers\`, \`order_status_history\` + session CHECK + active session index | 002, 003 |

\| 005 | \`005_tracking_payments_assistance.sql\` | \`order_tracking_credentials\`, \`payments\`, \`assistance_requests\` + active tracking index | 004 |

\| 006 | \`006_audit_rls.sql\` | \`audit_events\`, RLS enable + policy templates, performance indexes | 001–005 |



**\*\*Migration Rollback Strategy:\*\***

\- **\*\*Reversible (safe DOWN):\*\*** Enum creation (000), pure schema additions without data.

\- **\*\*Forward-only (no safe DOWN):\*\*** Migrations that create data, add \`NOT NULL\` columns to non-empty tables, or establish constraints that existing data might violate.

\- Each migration file must document its rollback category. For forward-only migrations, provide a compensating migration instead of DOWN.

\- Test every migration against a clean database AND a seeded database before review.



**---**



**### 10. Unresolved Decisions and Risks**



\| Decision | Status | Impact on Schema |

\|----------|--------|------------------|

\| Authentication provider (Supabase Auth / Clerk / custom) | Open (Priority 2) | Affects \`auth_provider\`/\`auth_subject\` values; RLS policy completion |

\| Identity → \`staff_memberships\` mapping | Open | RLS \`USING\` clause; service-role usage |

\| Force-close authorized role | Open (Priority 3) | \`dining_sessions.closed_by\` nullable; audit event only |

\| Tax / service charge / rounding | Open (Priority 3) | \`payments.amount_cents\` calculation logic (application layer) |

\| Payment correction / void rules | Open (Priority 3) | \`payments.status='voided'\` + audit; who can void |

\| Tracking credential expiry duration | Open | \`order_tracking_credentials.expires_at\` default |

\| Database backup / recovery / PITR | Open | Supabase configuration, not schema |

\| Detailed RLS policies | Open (Gate 3) | Policy templates drafted; \`current_setting()\` variable name TBD |

\| \`assistance_requests.request_type\` enum | Deferred (Priority 3) | Define when feature un-deferred |

\| \`dining_sessions.exceptionally_closed\` vs \`closed\` + audit | Design choice | Current: separate status value; alt: \`closed\` + audit event type |

\| Soft-delete \`deleted_at\` on which tables exactly | Refined (§8) | Applied per policy table; not universal |

\| Modifier selection validation (min/max per group) | Application + DB functions | Row CHECK cannot validate cross-row counts |

\| Selected modifiers belong to menu item | Application + DB functions | Requires join validation |



**---**



**### 11. Checklist Completion**



\| Item | Status |

\|------|--------|

\| All proposed tables and purposes documented | ✅ |

\| Relationships and cardinalities documented | ✅ |

\| Composite tenant foreign keys specified | ✅ (all 16 tenant-owned tables) |

\| One-active-session-per-table constraint specified | ✅ (partial unique index) |

\| Order idempotency strategy specified (UUID type) | ✅ (UNIQUE on UUID idempotency_key) |

\| Order and modifier snapshots specified | ✅ (snapshot columns) |

\| QR and tracking credentials separated | ✅ (two tables, separate token_hash UNIQUE) |

\| One unrevoked QR per table | ✅ (partial unique index) |

\| One unrevoked tracking token per order | ✅ (partial unique index) |

\| Order and session lifecycle constraints specified | ✅ (enums + state machines + CHECKs) |

\| Staff actor FKs added (closed_by, changed_by, voided_by, resolved_by) | ✅ |

\| Audit actor FK corrected (RESTRICT, not SET NULL) | ✅ |

\| Cascading deletes removed from protected records | ✅ (all RESTRICT) |

\| UUID strategy aligned (v4, gen_random_uuid) | ✅ |

\| Monetary CHECK constraints added | ✅ |

\| Modifier min/max CHECK constraints added | ✅ |

\| Session timestamp/reason CHECK constraint (mutually exclusive) | ✅ |

\| Soft-delete columns aligned with policy | ✅ |

\| Currency ISO code CHECK added (restaurants + payments) | ✅ |

\| Concurrency coordination documented (existing + first-order) | ✅ |

\| Migration rollback strategy documented | ✅ |

\| "Enforced at Restore Time" corrected | ✅ |

\| Indexes documented with query purpose | ✅ |

\| Migration sequence documented | ✅ (6 + enum setup) |

\| Unresolved implementation decisions recorded | ✅ (§10) |

\| Deletion/archival policy per entity | ✅ (§8) |

\| MVP payment types only | ✅ (\`simulated\`, \`manual\`) |

\| RLS design separated from auth config | ✅ (§9) |

\| Generic audit entity references documented | ✅ (see below) |

\| Payment void-field consistency CHECK | ✅ |

\| Junction deletion policy aligned (RESTRICT + explicit cleanup) | ✅ |

\| Idempotency key type UUID with payload conflict handling | ✅ |

\| First-order concurrency with explicit transaction rollback | ✅ |



**---**



**### 12. Generic Audit Entity References — Integrity Strategy**



\`audit_events.entity_type\` and \`entity_id\` are generic references that cannot have ordinary FKs to every possible entity table. Integrity strategy:



1\. **\*\*Application-level validation:\*\*** The audit-writing code path validates that \`(entity_type, entity_id)\` corresponds to an existing row in the named table for the same \`restaurant_id\`.

2\. **\*\*Entity type allowlist:\*\*** Only known entity types are accepted (\`dining_session\`, \`order\`, \`order_item\`, \`payment\`, \`menu_item\`, \`staff_membership\`, \`qr_credential\`, \`dining_table\`, \`assistance_request\`).

3\. **\*\*No cascade:\*\*** Audit events are never deleted; if a referenced entity is archived/deleted, the audit event remains as a historical record.

4\. **\*\*Query pattern:\*\*** Audits are queried by \`restaurant_id\` + time range; entity lookups are point reads by \`(entity_type, entity_id)\`.



This is an intentional design exception to the composite FK rule, documented and validated at the application layer.



**---**



**\*\*Next step:\*\*** Human review of this revised schema design (Revision 3). Upon approval, proceed to Gate 1 (referential integrity validation) and then generate SQL migration files for review.



**\*\*T-17 remains in design review — not complete.\*\***