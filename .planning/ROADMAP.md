# Roadmap: Club Filipino Banquet Management System (CF-BMS)

## Overview

CF-BMS delivers a 24-module banquet management platform across 9 phases, ordered by strict dependency chains. The critical path runs Foundation (auth, RBAC, venues, audit, design system) through Core Booking Loop (wizard, calendar, menus) through BEO and Document Management through Billing and Finance through Dashboard, Reports, and Notifications. Once the operational core is running, client-facing features (portal, inquiry, CRM, public website) layer on top, followed by staff/asset/vendor management, POS and kitchen operations, and finally the loyalty program. Each phase delivers a complete, verifiable capability that the next phase depends on.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation & Configuration** - Auth, RBAC, audit logging, venue configuration, and design system across all three platform layers
- [ ] **Phase 2: Core Booking & Calendar** - Multi-step booking wizard, venue conflict detection, event calendar, and menu/package management
- [ ] **Phase 3: BEO & Document Management** - BEO auto-generation, document templates, PDF export, version history, and approval workflows
- [ ] **Phase 4: Billing, Invoicing & Finance** - VAT-compliant invoicing, payment tracking, member accounts, cashiering, and cash reconciliation
- [ ] **Phase 5: Dashboard, Reports & Notifications** - Real-time KPI dashboard, PDF/Excel reports, and automated email/SMS notifications
- [ ] **Phase 6: Client-Facing** - Client portal, public inquiry management, client CRM, and public marketing website
- [ ] **Phase 7: Staff, Assets & Vendors** - Per-event staff scheduling, physical asset tracking, vendor registry, and maintenance tickets
- [ ] **Phase 8: POS & Kitchen Management** - Point-of-sale terminal, kitchen order tickets, real-time kitchen display, recipe management, and food cost tracking
- [ ] **Phase 9: Loyalty Program** - Five-tier loyalty structure, points earning/redemption, rewards catalog, and automatic tier progression

## Phase Details

### Phase 1: Foundation & Configuration
**Goal**: Admin users can log in securely, manage users and roles, configure all four venues, and see every system action in an immutable audit log -- all within the heritage design system
**Depends on**: Nothing (first phase)
**Requirements**: PLAT-01, PLAT-02, PLAT-03, PLAT-04, PLAT-05, AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, AUTH-06, AUTH-07, AUTH-08, VNUE-01, VNUE-02, VNUE-03, VNUE-04, VNUE-05, AUDT-01, AUDT-02, AUDT-03, AUDT-04, AUDT-05
**Success Criteria** (what must be TRUE):
  1. User can log in with email/password, and Super Admin/Accounting users must complete 2FA (TOTP) before accessing the system
  2. Super Admin can create users, assign any of the 6 roles, and each role's per-module CRUD permissions are enforced on both API and frontend routes
  3. Admin can configure each of the 4 venues (Grand Ballroom, Garden Terrace, Manila Room, Board Room) with capacities per setup type, pricing, block-out dates, and event type restrictions
  4. Every CRUD action across the system is recorded in a non-editable audit log with who/what/when/IP, filterable by date, user, role, module, and action type, and exportable to PDF/Excel
  5. All three platform layers (Admin, Client Portal, Public Website) render correctly with the heritage navy/gold design system at desktop, laptop, and tablet viewports
**Plans**: 7 plans

Plans:
- [ ] 01-01-PLAN.md -- Design system foundation: install deps, CSS tokens, fonts, remove dark mode
- [ ] 01-02-PLAN.md -- Database foundation: models, migrations, enums, seeders for roles, venues, audit
- [ ] 01-03-PLAN.md -- Layout shells: admin sidebar, dashboard, command palette, portal/public skeletons
- [ ] 01-04-PLAN.md -- Auth & RBAC: middleware, user management backend, session monitoring
- [ ] 01-05-PLAN.md -- Venue configuration: tabbed UI, capacities, block-outs, photos
- [ ] 01-06-PLAN.md -- Audit log: observer, suspicious detection, viewer, PDF/Excel export
- [ ] 01-07-PLAN.md -- User management frontend: CfTable, SlideOverPanel, StatusBadge, FilterBar, users page

### Phase 2: Core Booking & Calendar
**Goal**: Events Coordinators can create complete event bookings through a multi-step wizard with real-time venue conflict detection, view all events on a color-coded calendar, and manage tiered menu packages
**Depends on**: Phase 1
**Requirements**: BOOK-01, BOOK-02, BOOK-03, BOOK-04, BOOK-05, BOOK-06, BOOK-07, BOOK-08, BOOK-09, BOOK-10, CAL-01, CAL-02, CAL-03, CAL-04, CAL-05, MENU-01, MENU-02, MENU-03, MENU-04, MENU-05, MENU-06
**Success Criteria** (what must be TRUE):
  1. Events Coordinator can complete the full 5-step booking wizard (Event Details, Menu Selection, Allergies & Requests, Staff & Assets placeholders, Review & Confirm) with a sequential BKG-XXXX reference number assigned
  2. System prevents double-booking across all four venues with setup/teardown buffers, and shows real-time conflict alerts during date/venue selection
  3. Monthly and weekly calendar displays all events across all venues with color coding by event type (Wedding=amber, Corporate=blue, Social=green, POS=purple), click-to-preview BEO, and quick-add from any date cell
  4. Three standard packages (Silver/Gold/Diamond) are configurable with per-course menus, dietary flag tagging per dish, and custom package builder for special requirements
  5. Booking records track the full status lifecycle (Draft through Cancelled), member/non-member pricing with automatic tier discounts, dietary flags, structured special requests, and a complete audit trail of all changes
**Plans**: TBD

Plans:
- [ ] 02-01: TBD
- [ ] 02-02: TBD
- [ ] 02-03: TBD

### Phase 3: BEO & Document Management
**Goal**: Confirmed bookings automatically generate a Banquet Event Order populated with all booking data, and coordinators can manage, customize, version, and deliver all event documents as PDFs
**Depends on**: Phase 2
**Requirements**: DOCS-01, DOCS-02, DOCS-03, DOCS-04, DOCS-05
**Success Criteria** (what must be TRUE):
  1. Upon booking confirmation, a BEO document is auto-generated with all booking data (client, venue, menu, dietary requirements, special requests, timeline) pre-populated from the booking record
  2. Coordinator can customize any document (BEO, Event Contract, Sales Invoice, Event Proposal, Post-Event Thank You, Venue Brochure) using a rich text editor before sending to client
  3. All documents can be exported as PDF and sent directly via email from within the system
  4. Every document edit creates a new version in the history, and template changes require admin approval before becoming active
**Plans**: TBD

Plans:
- [ ] 03-01: TBD
- [ ] 03-02: TBD

### Phase 4: Billing, Invoicing & Finance
**Goal**: Accounting Staff can generate BIR-compliant invoices from bookings, track payments across multiple channels, manage club member accounts with tiered discounts, and reconcile daily cash with full audit trail
**Depends on**: Phase 3
**Requirements**: BILL-01, BILL-02, BILL-03, BILL-04, BILL-05, BILL-06, BILL-07, BILL-08, BILL-09, MEMB-01, MEMB-02, MEMB-03, MEMB-04, MEMB-05, CASH-01, CASH-02, CASH-03, CASH-04, CASH-05, CASH-06
**Success Criteria** (what must be TRUE):
  1. Accounting Staff can generate a quotation with itemized line items (package, venue rental, AV, corkage) and convert it to a VAT-inclusive invoice with sequential INV-XXXX and BIR-compliant OR numbering
  2. System tracks deposit payments, progress payments, and outstanding balances with full payment history per booking, and invoices follow the status workflow (Draft through Overdue)
  3. Club member accounts display correct tier (Standard 5%, Gold 10%, Platinum 15%), discounts apply automatically on invoices, and monthly consolidated billing works for members with multiple events
  4. Cashier can open a cash drawer, process payments across all channels (Cash, GCash, Maya, Bank Transfer, Credit Card), generate ORs, and produce an end-of-day report with variance flagging and supervisor approval for over/short amounts
  5. Invoice PDFs can be exported and emailed to clients, and all financial data fields are EIS-ready for future BIR Electronic Invoicing System compliance
**Plans**: TBD

Plans:
- [ ] 04-01: TBD
- [ ] 04-02: TBD
- [ ] 04-03: TBD

### Phase 5: Dashboard, Reports & Notifications
**Goal**: Managers see real-time KPIs on a live dashboard, can generate and export operational reports, and the system automatically sends timely notifications to clients and staff via email and SMS
**Depends on**: Phase 4
**Requirements**: DASH-01, DASH-02, DASH-03, DASH-04, DASH-05, DASH-06, DASH-07, REPT-01, REPT-02, REPT-03, REPT-04, REPT-05, REPT-06, REPT-07, REPT-08, NOTF-01, NOTF-02, NOTF-03, NOTF-04, NOTF-05, NOTF-06, NOTF-07, NOTF-08, NOTF-09, NOTF-10
**Success Criteria** (what must be TRUE):
  1. Dashboard displays real-time KPI cards (events this month, pending approvals, revenue vs target, assets in use), upcoming events table, venue utilization bars per hall, and revenue breakdown chart -- all updating live via WebSocket
  2. Reports can be generated for revenue (by event type, package, venue, period), venue utilization, staff costs, food cost vs revenue, POS sales, loyalty analytics, and inquiry conversion rates
  3. All reports export to both PDF and Excel (.xlsx) formats
  4. System automatically sends booking confirmations, BEO approval reminders (3 days before deadline), payment due alerts, event day reminders (24h prior), and post-event thank you messages via both email and SMS
  5. Staff can compose and send ad-hoc notifications, all deliveries are tracked (Queued through Failed) with full audit trail, and SMS is delivered via Semaphore Philippines API
**Plans**: TBD

Plans:
- [ ] 05-01: TBD
- [ ] 05-02: TBD
- [ ] 05-03: TBD

### Phase 6: Client-Facing
**Goal**: Clients can self-serve through a secure portal (view progress, approve BEOs, pay online, download documents), prospects can submit inquiries that convert to bookings, coordinators can manage client relationships via CRM, and the public website showcases Club Filipino's venues and packages
**Depends on**: Phase 5
**Requirements**: PORT-01, PORT-02, PORT-03, PORT-04, PORT-05, PORT-06, PORT-07, PORT-08, CRM-01, CRM-02, CRM-03, CRM-04, CRM-05, CRM-06, INQ-01, INQ-02, INQ-03, INQ-04, INQ-05, INQ-06, WEB-01, WEB-02, WEB-03, WEB-04
**Success Criteria** (what must be TRUE):
  1. Client receives a tokenized login link via email, accesses their portal, views the event progress timeline (Inquiry Received through Event Day), and can approve or request revision on their BEO
  2. Client can view invoices and pay online via PayMongo (GCash, Maya, Card), download all event documents (Contract, BEO, Invoice, Menu Confirmation), and chat in real-time with their assigned coordinator via WebSocket with persisted message history
  3. Prospect can submit an inquiry from the public website with all required fields (name, contact, event type, date, pax, venue, package, notes), receives auto-acknowledgment via email and SMS, and the inquiry follows the full status workflow (New through Lost) with one-click conversion to a booking
  4. Coordinators can view client profiles with booking history, lifetime value, and preferences; segment clients by type; schedule follow-up tasks with reminders; and compose email/SMS directly from client profiles
  5. Public website displays venue gallery, event packages, heritage content, and loyalty program overview with responsive design matching the HTML mockup, SEO-optimized with proper meta tags and structured data
**Plans**: TBD

Plans:
- [ ] 06-01: TBD
- [ ] 06-02: TBD
- [ ] 06-03: TBD

### Phase 7: Staff, Assets & Vendors
**Goal**: Coordinators can assign staff and physical assets to events with conflict detection, manage vendor accreditation, and track maintenance tickets -- completing the full per-event resource allocation picture
**Depends on**: Phase 2 (booking data), Phase 4 (cost tracking)
**Requirements**: STAF-01, STAF-02, STAF-03, STAF-04, STAF-05, STAF-06, ASST-01, ASST-02, ASST-03, ASST-04, ASST-05, ASST-06, VEND-01, VEND-02, VEND-03, VEND-04, VEND-05, MAINT-01, MAINT-02, MAINT-03, MAINT-04
**Success Criteria** (what must be TRUE):
  1. Coordinator can assign staff members to events by role (Captain Waiter, Head Server, Server, Bartender, Setup Crew, AV Technician), system flags overlapping assignments, and shift times with hourly rates produce a per-event labor cost summary
  2. Staff attendance and overtime hours are tracked per DOLE regulations, and a printable event-day staff schedule can be generated
  3. Assets are tracked with categories, quantities, and condition records; can be reserved per event without double-assignment; and status lifecycle (Available through Retired) is enforced with automated maintenance tickets on damage reports
  4. Vendors have full profiles with accreditation status (Active, Under Review, Expired), can be linked to events, have booking history and performance ratings, and receive annual renewal alerts
  5. Maintenance tickets can be created with priority levels (Low through Critical), assigned to personnel, tracked through the status lifecycle (Open through Closed), and pre-event setup checklists are auto-generated per venue and event type
**Plans**: TBD

Plans:
- [ ] 07-01: TBD
- [ ] 07-02: TBD
- [ ] 07-03: TBD

### Phase 8: POS & Kitchen Management
**Goal**: Staff can process walk-in and during-event short orders through a POS terminal with real-time kitchen display, and F&B Managers can track food costs, manage recipes, and monitor ingredient stock levels
**Depends on**: Phase 4 (billing/cashiering), Phase 5 (real-time infrastructure)
**Requirements**: POS-01, POS-02, POS-03, POS-04, POS-05, POS-06, POS-07, POS-08, KTCH-01, KTCH-02, KTCH-03, KTCH-04, KTCH-05, KTCH-06, KTCH-07, KTCH-08, KTCH-09, KTCH-10, KTCH-11, KTCH-12, KTCH-13, KTCH-14, KTCH-15, COST-01, COST-02, COST-03, COST-04, COST-05, COST-06
**Success Criteria** (what must be TRUE):
  1. POS operator can select a table/station, browse a category-filtered menu grid, build an order with quantity controls, see real-time VAT (12%) and service charge (10%) computation, and settle via Cash, GCash, Maya, or Credit/Debit Card with BIR-compliant OR generation
  2. Kitchen display shows active KOTs updating in real-time via WebSocket with color-coded urgency (green/amber/red), allergy alert banners pulled from booking profiles, per-item allergy flags, assigned preparation stations, and one-click status transitions (New through Archived)
  3. Event-batch KOTs are generated for large package orders (e.g., 350-pax wedding) with portion scaling that auto-calculates ingredient quantities based on pax count
  4. F&B Manager can maintain a recipe library with ingredients, quantities, plating instructions, and allergen flags; ingredient stock levels deduct automatically upon KOT completion or POS order; and low-stock alerts fire at configurable thresholds
  5. Food cost percentage is computed per dish and per package (target <=30%), with gross margin analysis per tier, per-event food cost vs revenue breakdowns, profitability rankings, and monthly/quarterly trend reporting
**Plans**: TBD

Plans:
- [ ] 08-01: TBD
- [ ] 08-02: TBD
- [ ] 08-03: TBD

### Phase 9: Loyalty Program
**Goal**: Club members earn points on every transaction, progress through five loyalty tiers with increasing benefits, and can redeem points for rewards from a curated catalog
**Depends on**: Phase 4 (member accounts, billing), Phase 8 (POS points earning)
**Requirements**: LOYL-01, LOYL-02, LOYL-03, LOYL-04, LOYL-05, LOYL-06, LOYL-07
**Success Criteria** (what must be TRUE):
  1. Members are placed into the correct tier (Bronze/Silver/Gold/Platinum/Diamond) based on cumulative points thresholds, and tier-appropriate discounts (5% through 15% + VIP priority) apply automatically
  2. Points are earned on every qualifying transaction at the correct rate (Diamond Package 15pts/1K, Gold 10pts/1K, Silver 7pts/1K, POS 5pts/1K), plus birthday bonus (500 pts/year) and referral bonus (1,000 pts per conversion)
  3. Members can browse a rewards catalog with 9 redeemable rewards (2,000 to 50,000 points) and redeem points, with the transaction recorded in their points ledger
  4. Points ledger displays full transaction history per member, and tier progression/demotion happens automatically based on cumulative point thresholds
**Plans**: TBD

Plans:
- [ ] 09-01: TBD
- [ ] 09-02: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation & Configuration | 0/7 | Planning complete | - |
| 2. Core Booking & Calendar | 0/3 | Not started | - |
| 3. BEO & Document Management | 0/2 | Not started | - |
| 4. Billing, Invoicing & Finance | 0/3 | Not started | - |
| 5. Dashboard, Reports & Notifications | 0/3 | Not started | - |
| 6. Client-Facing | 0/3 | Not started | - |
| 7. Staff, Assets & Vendors | 0/3 | Not started | - |
| 8. POS & Kitchen Management | 0/3 | Not started | - |
| 9. Loyalty Program | 0/2 | Not started | - |
