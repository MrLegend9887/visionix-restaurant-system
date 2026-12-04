**# Visionix Restaurant System**

**## Product Specification v1.0**



**\*\*DOCUMENT STATUS: Approved 3 December 2026 (DECISIONS.md D-20)\*\***



**---**



**### Product model: Hybrid**

\- **\*\*Initial target:\*\*** Single-restaurant demonstration

\- **\*\*Future direction:\*\*** Multi-restaurant platform

\- **\*\*Technology:\*\*** Next.js, TypeScript, Tailwind, PostgreSQL, Supabase and Vercel

\- **\*\*Development:\*\*** One AI coding agent with human review and testing

\- **\*\*Budget constraint:\*\*** Zero budget



The product model and technology direction are approved. The detailed workflows and functional scope below are now approved per D-10 through D-21.



**---**



**## 1. Product vision**

Visionix Restaurant System aims to digitize restaurant ordering and essential front-of-house and kitchen operations through a QR-based ordering experience and connected staff interfaces.



A customer should be able to scan a table QR code, browse the menu, place an order and track its progress.



Restaurant staff should be able to receive orders, prepare them, manage service and handle the relevant table and billing operations.



The longer-term direction is to offer this system to multiple independent restaurants, each with isolated data, menus, staff and operations.



The initial objective is not to build every restaurant feature. It is to demonstrate one complete, convincing operational workflow.



**## 2. Product model and boundaries**



**### Phase 1: Single-restaurant demonstration**

\- One sample restaurant.

\- Sample menu and tables.

\- Customer QR ordering.

\- Kitchen and waiter interfaces.

\- Basic restaurant administration.

\- Clearly simulated/manual bill demonstration.



**### Future: Multi-restaurant platform**

\- Independent restaurant accounts.

\- Separate menus, staff and tables.

\- Strict tenant data isolation.

\- Restaurant-specific configurations.

\- Potential self-service onboarding and subscription management, subject to future product decisions.



**\*\*Architectural implication (D-19):\*\*** The data model distinguishes restaurants and associates restaurant-owned records with the correct restaurant from the beginning. All core tables include \`restaurant_id\` FK from MVP; the single-restaurant demo seeds one row. The first demonstration does not need a public restaurant registration system.



**## 3. Users and roles**

The blueprint identifies five user categories.



\| User | Main responsibility |

\|------|---------------------|

\| Guest customer | Browse menu, order and track their order |

\| Waiter | View tables, assist customers and manage serving |

\| Kitchen staff | Receive and prepare orders |

\| Manager | Manage daily restaurant operations |

\| Owner/Admin | Manage restaurant settings, staff and administration |



**\*\*Permission boundaries (D-11):\*\*** Manager is retained as a distinct role with proposed permissions (update prep, mark served, manage menu/tables/QR) subject to implementation review.



\| Capability | Guest | Waiter | Kitchen | Manager | Owner |

\|------------|-------|--------|---------|---------|-------|

\| Browse menu | Yes | Yes | Yes | Yes | Yes |

\| Place order | Yes | No | No | No | No |

\| Track customer order | Own order | Operational | Kitchen scope | Operational | Operational |

\| View kitchen queue | No | Limited | Yes | Yes | Yes |

\| Update preparation | No | No | Yes | Proposed | Proposed |

\| Mark order served | No | Yes | No | Proposed | Proposed |

\| Manage menu | No | No | No | Proposed | Yes |

\| Manage tables/QR | No | No | No | Proposed | Yes |

\| Manage staff | No | No | No | No | Yes |



**## 4. Core product workflow**



**### Customer-to-staff workflow (8 steps)**

1\. **\*\*QR scan and menu access\*\*** — Customer scans the QR assigned to a restaurant table and opens its menu.

2\. **\*\*Menu browsing and cart\*\*** — Customer browses categories, items, prices and essential modifiers.

3\. **\*\*Order submission\*\*** — Customer submits the cart without a customer account, under the approved guest-ordering model.

4\. **\*\*Confirmation and tracking\*\*** — Customer receives confirmation and a restricted view of their order status.

5\. **\*\*Kitchen processing\*\*** — Kitchen staff see the incoming order and update its preparation status.

6\. **\*\*Waiter operations\*\*** — Waiter sees the relevant order/table and marks service complete.

7\. **\*\*Restaurant administration\*\*** — Owner/Admin demonstrates menu availability and basic table configuration.

8\. **\*\*Bill preview and rehearsal\*\*** — Show a session bill preview and clearly simulated/manual payment record, then run the complete workflow using sample data.



**\*\*Scope classification (D-10):\*\*** Blueprint items (assistance requests, menu management, analytics, operational notifications) are classified as In/Out/Deferred for MVP. Customer assistance requests are deferred (D-16). Menu management is in scope for Admin (D-11). Analytics and operational notifications are deferred.



**## 5. Functional requirements**



\| Module | Approved capabilities |

\|--------|----------------------|

\| Restaurant | Restaurant profile, operating status and settings |

\| Tables and QR | Create tables, assign QR identifiers, control availability |

\| Menu | Categories, items, prices, availability and modifiers (D-15) |

\| Customer ordering | Menu, cart, order submission and confirmation |

\| Tracking | Restricted customer-facing order status |

\| Kitchen | Incoming queue, preparation and ready status |

\| Waiter | Table/order view and served action |

\| Sessions | Group orders belonging to the same table visit (D-12, D-14) |

\| Billing | Session bill preview and clearly labeled payment simulation/manual record |

\| Administration | Basic restaurant and menu controls |

\| Assistance | Deferred from MVP; entity exists in schema but no UI or notification flow in first demo (D-16) |

\| Audit | Record important staff and operational changes |



**## 6. Conceptual database entities**



This is a conceptual model. It is not a final PostgreSQL schema or migration specification.



**### Entity list (D-19: all core tables include \`restaurant_id\` FK)**

1\. \`restaurants\` — Root of restaurant-specific data

2\. \`staff_memberships\` — Users and roles

3\. \`dining_tables\` — QR references

4\. \`menu_categories\` —

5\. \`menu_items\` —

6\. \`modifier_groups\` — (D-15)

7\. \`modifier_options\` — (D-15)

8\. \`dining_sessions\` — Table visits (D-12, D-14)

9\. \`orders\` —

10\. \`order_items\` —

11\. \`order_item_modifiers\` — (D-15)

12\. \`order_status_history\` —

13\. \`payments\` — Session records

14\. \`assistance_requests\` — Deferred (D-16)

15\. \`audit_events\` —

16\. QR and tracking credential records (D-13)



**\*\*Conceptual relationships:\*\***

\- Restaurant → Staff memberships

\- Restaurant → Dining tables

\- Restaurant → Menu categories → Items → Modifier groups → Modifier options

\- Dining table → Dining sessions → Orders → Order items → Order item modifiers → Status history

\- Dining session → Payments

\- Dining session → Assistance requests (deferred)

\- Audit events span all entities



Exact cardinalities, fields, indexes, constraints and deletion rules still require engineering review.



**## 7. Order and dining-session lifecycle**



**### Proposed order state machine**

\`\`\`

Received → Preparing → Ready → Served

                ↓

            Cancelled (terminal)

\`\`\`

Cancellation is a separate terminal outcome. Exact permissions and allowed cancellation stages remain for implementation review.



**### Proposed session lifecycle (D-12, D-14)**

1\. Table has no active session.

2\. First valid order creates an active session.

3\. Subsequent valid orders join that active session.

4\. Staff can review session orders.

5\. Bill preview is generated without locking the session.

6\. Payment is recorded under the approved payment policy.

7\. Staff closes the session after the required checks (all orders Served/Cancelled).

8\. Table availability is derived from the session state.



**\*\*Concurrency and recovery (D-12, D-18):\*\*** Concurrency-safe session creation, historical order snapshots and audited closure. Abandoned browser mid-session: session persists server-side; staff can force-close with audit; guest re-entry uses session token.



**\*\*Shared-table behavior (D-14):\*\*** Single session per table; split bills not supported in MVP; session closure requires all orders Served/Cancelled.



**## 8. Security and reliability requirements**

These are engineering requirements.



\- Every restaurant's data must be isolated from other restaurants (D-19).

\- Guest QR access must not grant staff privileges (D-13).

\- Guest tracking must not expose unrelated orders (D-13, D-21).

\- Staff authorization must be enforced on the backend.

\- Prices and totals must be calculated by the server.

\- Duplicate order submissions must not create duplicate orders (idempotent submission).

\- Concurrent first orders must not create duplicate active sessions.

\- Order history and payment corrections must be auditable.

\- Privileged credentials must never be exposed in public frontend code.

\- Realtime messages must not be treated as the source of truth (D-17: short-polling 5s is source of truth).



**## 9. Approved acceptance criteria**



\| ID | Scenario | Expected behavior |

\|----|----------|-------------------|

\| AC-01 | Customer scans valid QR | Correct restaurant/table menu opens |

\| AC-02 | Customer submits valid cart | Order is persisted and confirmed |

\| AC-03 | Customer retries submission | No duplicate order (idempotent) |

\| AC-04 | Kitchen receives order | Order appears in authorized queue |

\| AC-05 | Kitchen updates status | Preparing and Ready are reflected |

\| AC-06 | Waiter marks served | Authorized transition to Served |

\| AC-07 | Customer checks tracking | Only permitted order information is visible |

\| AC-08 | Admin updates menu availability | Customer menu reflects the updated state |

\| AC-09 | Bill preview is shown | Correctly reflects eligible order snapshots |

\| AC-10 | Payment is simulated | Interface clearly states no real payment occurred |

\| AC-11 | Session is closed | Closed session cannot accept old-session orders |

\| AC-12 | Restaurant data is isolated | One tenant cannot access another tenant's records (validated via unit tests, D-21) |



**## 10. Non-functional requirements**



\| Area | Requirement |

\|------|-------------|

\| Mobile usability | Customer ordering must work on common smartphone screen sizes |

\| Performance | Menu and order interfaces should remain responsive on ordinary mobile networks |

\| Reliability | Failed requests and retries must not silently duplicate orders |

\| Security | Tenant isolation, backend authorization and scoped guest access |

\| Maintainability | Modular, understandable code with small changes |

\| Accessibility | Keyboard access, readable contrast, labels and usable controls |

\| Data integrity | Server-owned prices, transactional order creation and audit history |

\| Cost | Zero-budget development and no unapproved metered services |



Specific performance targets, supported browsers, accessibility conformance and availability targets remain undecided.



**## 11. Remaining decisions (Priority 2–4)**



These decisions are **\*\*not\*\*** blocked by the approved specification and can be resolved during implementation planning.



**### Priority 2: Technical architecture decisions**

\| Decision | Current status |

\|----------|----------------|

\| Modular monolith architecture | Proposed |

\| Final database schema | Open — to be derived from this spec |

\| Authentication provider and setup | Open |

\| Role-based authorization rules (detail) | Open — matrix approved at D-11 |

\| Realtime mechanism | Open — polling approved as baseline (D-17) |

\| Testing framework | Approved (D-18): Vitest + RTL + Playwright |

\| CI/CD and branching automation | Open |

\| Error monitoring and observability | Open |

\| Backup and recovery approach | Open |

\| Data retention and deletion | Open |



**### Priority 3: Billing and operational decisions**

\- Tax-inclusive or tax-exclusive prices.

\- Applicable taxes and service charges.

\- Rounding rules.

\- Tips, discounts and complimentary items.

\- Overpayment and underpayment handling.

\- Payment correction and void policy.

\- Receipt requirements.

\- Who can force-close a session.

\- Whether pending assistance blocks closure.



No real billing system should be represented as production-ready until these are resolved and validated.



**### Priority 4: Commercial and deployment decisions**

\- Which restaurant will be used for the first pilot?

\- What sample menu and media can we legally use (D-07)?

\- Which hosting and database free tiers are suitable (D-08)?

\- What happens if free-tier limits are reached?

\- What will the eventual restaurant pricing model look like?

\- What measurable problem will restaurants pay us to solve?



**## 12. Milestone 2 progress plan**



\| # | Work package | Status |

\|---|--------------|--------|

\| 1 | Product model | **\*\*Approved\*\*** — Hybrid: one-restaurant demo, future multi-restaurant platform. |

\| 2 | Product Specification v1.0 | **\*\*Approved\*\*** — This document (D-20). |

\| 3 | Demo acceptance criteria | **\*\*Approved\*\*** — Section 9 (D-21). |

\| 4 | Database entities and relationships | **\*\*Approved conceptually\*\*** — Section 6 (D-19); schema design next. |

\| 5 | Roles and authorization | **\*\*Approved at matrix level\*\*** — Section 3 (D-11); detailed rules open. |

\| 6 | Order/session state machines and testing | **\*\*Approved\*\*** — Sections 7, 8, 9 (D-12, D-13, D-14, D-18); edge cases documented. |

\| 7 | Zero-budget hosting feasibility | **\*\*Pending\*\*** — D-08 open; provider assessment next. |



**---**



**\*\*Next engineering checkpoint:\*\*** Translate the approved decisions into a provisional database design (schema migration plan), then begin implementation planning. Approval of these decisions does not mean the schema or implementation has already been completed.