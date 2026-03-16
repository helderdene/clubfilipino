# Project Research Summary

**Project:** Club Filipino Banquet Management System (CF-BMS)
**Domain:** Enterprise Banquet & Events Management for Private Heritage Club (Philippines)
**Researched:** 2026-03-17
**Confidence:** HIGH

## Executive Summary

CF-BMS is a 24-module banquet management system for a single-property Philippine heritage club (est. 1898) with 4 venues, serving both internal operations (booking, BEO, billing, POS, kitchen, staff scheduling) and external stakeholders (client portal, public website, inquiry management). The competitive landscape (Tripleseat, Clubessential, Caterease, EventPro) reveals that no existing product covers the full scope -- especially the combination of deep banquet operations, built-in POS/kitchen management, Philippine regulatory compliance (BIR VAT, EIS e-invoicing, Data Privacy Act), and private club loyalty programs. This is a genuine opportunity for a purpose-built system, but the 24-module scope demands disciplined phasing.

The recommended approach is a **modular monolith** on the existing Laravel 12 + Inertia v2 + Vue 3 stack, organized into domain-based modules under `app/Domains/` with cross-module communication via Laravel events. The stack is almost entirely decided (framework, database, real-time) with 11 new Composer packages and 15 npm packages to add -- all well-vetted, production-grade libraries. The key architectural pattern is Action classes for business logic, domain events for decoupling, and pessimistic database locking for venue conflict detection. Three platform layers (public website, client portal, admin panel) are served from the same application via route groups and middleware.

The top risks are: (1) double-booking race conditions on venue reservations -- requires database constraints and pessimistic locking from day one; (2) BIR VAT/EIS compliance failures -- requires CPA consultation and correct invoice schema before any billing code is written; (3) tight coupling between 24 modules -- requires domain boundaries and event-driven communication established in the foundation phase; (4) Data Privacy Act (RA 10173) non-compliance -- requires consent mechanisms, encrypted fields, and data subject rights built into the architecture; and (5) cash reconciliation logic that does not balance -- requires a ledger-based pattern for all financial transactions. All five are preventable with upfront design but catastrophic if discovered late.

## Key Findings

### Recommended Stack

The core framework is locked: Laravel 12, Vue 3.5, Inertia v2, MySQL 8.0, Redis, Tailwind CSS 4, Vite 7, TypeScript 5.2. The key additions are battle-tested packages filling specific module needs. One change required: replace `laravel/workos` (SSO/social auth) with `laravel/fortify` (headless email/password auth + 2FA).

**Core additions:**
- **spatie/laravel-permission v7**: Database-driven RBAC for 6 roles across 24 modules -- industry standard with 140M+ downloads
- **Laravel Fortify + Sanctum**: Headless auth with 2FA (TOTP) for admin/accounting roles, session-based SPA auth via Sanctum
- **Laravel Reverb + Echo + @laravel/echo-vue**: First-party WebSocket server for real-time KOT display, dashboard KPIs, POS sync, booking conflict alerts
- **Laravel Horizon**: Redis queue dashboard essential for queued PDFs, emails, SMS, Excel exports
- **brick/money + finller/laravel-money**: Money value objects preventing floating-point errors in VAT calculations, billing, POS -- store as integer centavos in BIGINT columns
- **spatie/laravel-activitylog**: Immutable audit log with before/after diffs for all system actions
- **FullCalendar (Vue 3)**: Interactive event calendar with resource timeline view for 4 venues -- color-coded, drag-and-drop, month/week/day views
- **VeeValidate + Zod**: Multi-step booking wizard validation (5+ steps, conditional fields, cross-step validation) -- Inertia's useForm handles simple CRUD forms
- **TanStack Table**: Headless data tables for booking lists, invoices, audit logs -- works with custom design system
- **barryvdh/laravel-dompdf + maatwebsite/excel**: PDF generation for BEOs/invoices (no Chrome dependency) and queued Excel exports for reports
- **paymongo/paymongo-php**: Official SDK, stubbed initially -- build behind a PaymentGateway interface with FakeGateway for development

### Expected Features

**Must have (table stakes -- v1 launch):**
- Multi-step event booking wizard with venue conflict detection (setup/teardown buffers)
- Event calendar with color coding by venue and event type
- BEO auto-generation with version control and client approval workflow (e-signature)
- Menu & package management (Silver/Gold/Diamond tiers, per-person and fixed pricing)
- Billing & invoicing with BIR VAT compliance (12%), sequential OR numbering
- Payment tracking (deposits, partial payments, balances)
- Automated email notifications (booking confirmations, payment reminders, BEO approvals)
- Basic reports with PDF/Excel export (revenue, bookings, utilization)
- Real-time dashboard with role-specific KPIs
- RBAC with 6 roles and 2FA for admin/accounting
- Immutable audit log (cross-cutting from day one)
- Public inquiry form with status workflow

**Should have (v1.x -- after core is stable):**
- Client portal (self-service BEO approval, payment, document downloads)
- Client CRM with segmentation and follow-up scheduling
- Per-event staff scheduling with conflict detection and DOLE overtime rules
- SMS notifications (Semaphore PH), vendor registry, PayMongo integration
- Cashiering & daily cash reconciliation, member accounts with tiered discounts
- Asset tracking, public marketing website, food cost tracking per event

**Defer (v2+):**
- POS terminal with KOT -- requires stable menu and billing systems
- Full kitchen management (KDS, recipes, ingredient stock, stations)
- Five-tier loyalty program with points and rewards -- needs months of data
- BIR EIS e-invoicing JSON integration -- deadline Dec 2026, build after billing is stable
- Package profitability analysis, maintenance & housekeeping, advanced analytics

**Anti-features (explicitly avoid):**
- Native mobile app (responsive web is sufficient for 50 admin users)
- Multi-property/multi-tenant support (single location, do not add complexity)
- Multi-currency (Philippine Peso only)
- Full accounting/general ledger (export to accounting software instead)
- Seating chart designer (pre-defined layout templates cover 95% of needs)
- AI recommendations (no training data exists yet)

### Architecture Approach

Modular monolith with domain-based directory structure under `app/Domains/`. 19 domain groups (Booking, Venue, Beo, Menu, Staff, Asset, Vendor, Finance, Pos, Kitchen, Client, Inquiry, Member, Loyalty, Notification, Document, Report, Audit, Auth) each own their Models, Actions, Controllers, Requests, Events, Listeners, and Policies. Three platform layers (Public, Portal, Admin) separated by route groups and middleware. Cross-module communication via Laravel events, not direct model access. Action classes encapsulate business logic (controllers stay under 10 lines). Inertia shared data for cross-cutting concerns (auth, permissions, pending action counts).

**Major components:**
1. **Booking domain** -- Central entity; BEOs, invoices, staff, assets, loyalty all hang off bookings
2. **Finance domain** -- Invoices, payments, VAT, OR numbers, cashiering; must be BIR-compliant from first migration
3. **Venue domain** -- Space definitions, capacities, conflict detection with pessimistic locking
4. **Beo domain** -- Versioned immutable documents with state machine (Draft -> Pending -> Approved -> Distributed)
5. **Real-time layer (Reverb)** -- Private channels per domain (dashboard, kitchen, POS, portal), not a single broadcast-everything channel

### Critical Pitfalls

1. **Double-booking race conditions** -- Use `lockForUpdate()` in `DB::transaction()` plus UNIQUE database constraints on `(venue_id, date, time_block)`. Test with concurrent requests, not just sequential tests.
2. **BIR VAT/EIS compliance failure** -- Consult Philippine CPA before designing billing schema. Sequential immutable OR numbering, store VAT breakdown per line item (not a single percentage on total), design with EIS JSON schema in mind from day one. Never allow invoice deletion.
3. **Tight module coupling (24 modules)** -- Establish domain boundaries in Phase 1. Modules communicate via events and service interfaces. Downstream modules never write to upstream tables. Test modules in isolation.
4. **Data Privacy Act (RA 10173) non-compliance** -- Consent collection at every data entry point, encrypted sensitive fields, data subject rights (export, correction, erasure), breach notification workflow. Fines up to PHP 4M and imprisonment.
5. **Cash reconciliation that does not balance** -- Ledger-based pattern (not a single balance column) for all financial transactions. Per-shift cashier sessions with opening float, expected vs actual cash, variance flagging. Immutable reconciliation reports.

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation & Configuration

**Rationale:** Every module depends on auth, RBAC, audit logging, and venue data. The architecture document and pitfalls research both identify these as Tier 0 prerequisites. Module coupling (Pitfall 3) must be prevented by establishing domain boundaries and event patterns here.

**Delivers:** Working admin shell with login, 2FA, RBAC (6 roles with database-driven permissions), audit logging infrastructure (immutable, append-only), venue configuration (4 venues, setup types, capacities, pricing), client/member data models, and the design system foundation (AdminLayout, PortalLayout, PublicLayout).

**Addresses features:** RBAC + 2FA, Venue Configuration, Audit Log

**Avoids pitfalls:** Pitfall 3 (module coupling -- establish boundaries), Pitfall 9 (audit log immutability), Pitfall 16 (RBAC authorization patterns), Pitfall 4 (data privacy foundations)

### Phase 2: Core Booking Loop

**Rationale:** Booking is the central entity that BEOs, invoices, staff, assets, and the calendar all reference. Architecture research shows Booking is the critical dependency path. Menu/Package management is also needed here because the booking wizard's step 2 requires menu selection.

**Delivers:** Multi-step booking wizard (5 steps), venue conflict detection with pessimistic locking, event calendar with FullCalendar (color-coded, day/week/month views, 4-venue resource columns), menu & package management (tiered pricing), and the core Booking -> Calendar data flow.

**Addresses features:** Event Booking Wizard, Event Calendar, Menu & Package Management, Venue Conflict Detection

**Avoids pitfalls:** Pitfall 1 (double-booking -- database constraints + locking), Pitfall 12 (pricing complexity -- composable pricing with snapshots)

### Phase 3: BEO & Document Management

**Rationale:** BEO auto-generation depends on booking and menu data (delivered in Phase 2). BEOs are the defining feature of banquet software and close the loop between booking creation and event execution. Document templates follow naturally.

**Delivers:** BEO auto-generation from booking data, versioned immutable revisions, state machine (Draft -> Pending -> Approved -> Distributed), client approval workflow with e-signature, department-specific BEO views (kitchen vs front-of-house vs client), document template management, PDF generation (queued via Horizon).

**Addresses features:** BEO Auto-Generation, BEO Client Approval Workflow, Document Template Management

**Avoids pitfalls:** Pitfall 6 (BEO version control -- immutable versions, never overwrite), Pitfall 13 (sync document generation -- async via Horizon)

### Phase 4: Billing, Invoicing & Payment Tracking

**Rationale:** Billing depends on bookings (cannot invoice without events) and must be designed with BIR compliance from the first migration. The billing schema is a point of no return -- retrofitting sequential OR numbering is a rewrite. Cash reconciliation patterns must be established before POS or cashiering modules.

**Delivers:** Invoice generation from booking data (line items, VAT breakdown), sequential BIR-compliant OR numbering, payment tracking (deposits, partial payments, balance), member discount application, basic cashiering, ledger-based financial records. PayMongo stubbed behind interface.

**Addresses features:** Billing & Invoicing (VAT), Payment Tracking, Cashiering & Reconciliation

**Avoids pitfalls:** Pitfall 2 (BIR compliance -- CPA consultation, EIS-ready schema), Pitfall 5 (cash reconciliation -- ledger pattern, per-shift sessions), Pitfall 10 (webhook idempotency -- interface pattern with FakeGateway)

### Phase 5: Dashboard, Reports & Notifications

**Rationale:** The dashboard aggregates data from booking, billing, and venue modules (all delivered by Phase 4). Reports need data to report on. Notifications are cross-cutting and best built after event sources exist. Reverb infrastructure powers the real-time dashboard.

**Delivers:** Real-time dashboard with role-specific KPIs (Reverb-powered), basic reports with PDF/Excel export (revenue, bookings, utilization), automated email notifications (booking confirmations, payment reminders, BEO approvals), notification center.

**Addresses features:** Real-Time Dashboard, Basic Reports & Export, Email Notifications

**Avoids pitfalls:** Pitfall 15 (WebSocket over-broadcasting -- channel segmentation, throttled broadcasts), Pitfall 14 (notification overload -- priority levels, async queues)

### Phase 6: Client-Facing (Portal, Inquiry, Public Website)

**Rationale:** The client portal is a consumer of internal data (bookings, BEOs, invoices, payments). The inquiry form feeds into the booking pipeline. The public website showcases venue and package data. All depend on Phases 2-4 being stable.

**Delivers:** Client portal (self-service BEO approval, payment, document downloads, progress timeline), public inquiry form with status workflow (new -> contacted -> qualified -> converted), client CRM with segmentation, public marketing website with venue gallery and package showcases.

**Addresses features:** Client Portal, Public Inquiry Form, Client CRM, Public Website

**Avoids pitfalls:** Pitfall 4 (Data Privacy Act -- consent mechanisms, data subject rights, encrypted fields on client-facing forms)

### Phase 7: Staff, Assets & Vendors

**Rationale:** Staff scheduling and asset tracking enhance the booking workflow but are not blocking for core operations. They add per-event assignment, conflict detection, and labor cost computation. Vendor registry is low coupling.

**Delivers:** Per-event staff scheduling with conflict detection and DOLE overtime rules, physical asset tracking with per-event reservation, vendor/supplier registry with accreditation, SMS notifications via Semaphore.

**Addresses features:** Staff Scheduling, Asset Tracking, Vendor Registry, SMS Notifications

**Avoids pitfalls:** Pitfall 11 (staff scheduling conflicts -- overlap detection in transactions, DOLE rule validation)

### Phase 8: POS & Kitchen Management

**Rationale:** POS is a significant differentiator but depends on stable menu, billing, and real-time (Reverb) infrastructure. Kitchen management (KDS, KOT) depends on POS. This is a standalone operational domain that can be built after core event management is running.

**Delivers:** POS terminal for walk-in/during-event short orders, KOT generation and real-time kitchen display, station routing, POS settlement integrated with cashiering, recipe management.

**Addresses features:** POS + KOT, Kitchen Management (KDS), Food Cost Tracking

**Avoids pitfalls:** Pitfall 7 (KOT sync -- database-first then broadcast, acknowledgment flow, fallback polling), Pitfall 15 (over-broadcasting -- dedicated kitchen channel)

### Phase 9: Loyalty, Members & Advanced Features

**Rationale:** The loyalty program needs months of member and spend data to be meaningful. Package profitability analysis needs food cost and labor cost history. BIR EIS e-invoicing has a Dec 2026 deadline -- build after billing is stable. These are differentiating features that build on the fully operational core.

**Delivers:** Five-tier loyalty program (points ledger, tier computation, rewards), member accounts with tiered discounts (5%/10%/15%), PayMongo live integration (replace stub), BIR EIS JSON e-invoicing, package profitability analysis, maintenance & housekeeping, advanced analytics.

**Addresses features:** Loyalty Program, Member Discounts, BIR EIS Integration, Package Profitability, Maintenance, Advanced Analytics

**Avoids pitfalls:** Pitfall 8 (loyalty over-engineering -- ledger pattern, configurable rules, start simple)

### Phase Ordering Rationale

- **Dependency-driven:** Auth -> Venue -> Booking -> BEO -> Billing -> Dashboard is the critical path. Each phase produces data the next phase consumes.
- **Architecture-aligned:** Domain boundaries established in Phase 1 prevent coupling as modules are added in Phases 2-9. Event-driven communication is established before cross-module features are built.
- **Pitfall-aware:** BIR compliance is addressed in Phase 4 before any financial transactions are recorded. Double-booking prevention is in Phase 2 before any venue reservations happen. Data privacy is foundational in Phase 1.
- **Value delivery:** Phase 2 delivers a usable booking system. Phase 4 adds billing. By Phase 5, the system is operationally useful for Events Coordinators. Client-facing features in Phase 6 add external value. POS/Kitchen in Phase 8 adds the key differentiator.
- **Risk front-loading:** The hardest technical problems (conflict detection, BIR compliance, module boundaries) are in Phases 1-4. Later phases are extensions of established patterns.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 4 (Billing/Invoicing):** BIR EIS JSON schema specifics, sequential OR numbering rules, VAT-inclusive vs VAT-exclusive computation rules. CPA consultation is mandatory, not optional.
- **Phase 7 (Staff Scheduling):** DOLE overtime computation rules for banquet/hospitality context (125% regular OT, 130% rest day, etc.). Validate with HR/legal.
- **Phase 8 (POS/Kitchen):** Laravel Reverb performance under concurrent POS load. KOT acknowledgment UX patterns. Load testing plan needed.
- **Phase 9 (Loyalty):** Tier thresholds and point values need validation against Club Filipino's actual member demographics and spending patterns. Points liability accounting treatment.

Phases with standard patterns (skip research-phase):
- **Phase 1 (Foundation):** Well-documented Laravel auth, RBAC (spatie/laravel-permission), and audit logging patterns.
- **Phase 2 (Booking):** Pessimistic locking and calendar integration are well-documented. FullCalendar has extensive docs.
- **Phase 3 (BEO):** Document versioning and state machines are standard patterns.
- **Phase 5 (Dashboard/Reports):** Standard Laravel + vue-chartjs + maatwebsite/excel patterns.
- **Phase 6 (Client Portal):** Standard Inertia page layer with different auth guard.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All packages are production-grade with 30M-148M+ downloads. Versions verified against Laravel 12 and PHP 8.4+ compatibility. Only finller/laravel-money (MEDIUM) and humans/laravel-semaphore (MEDIUM) are less battle-tested. |
| Features | HIGH | Competitive analysis covers 8+ direct competitors. Feature prioritization aligns with industry standards. MVP definition is grounded in dependency analysis, not wishful thinking. |
| Architecture | HIGH | Modular monolith is the correct pattern for a 24-module single-property system. Domain organization, action classes, and event-driven communication are well-established Laravel patterns. Scalability assessment is realistic (50 concurrent users, not thousands). |
| Pitfalls | HIGH | 16 pitfalls identified with concrete prevention strategies. Critical pitfalls (double-booking, BIR compliance, module coupling, data privacy, cash reconciliation) are well-documented with established solutions. Regulatory requirements verified against primary sources (BIR RR 11-2025, RA 10173). |

**Overall confidence:** HIGH

### Gaps to Address

- **BIR EIS JSON schema details:** The exact JSON format for e-invoice transmission needs specification from BIR or a certified provider. Design the invoice data model to be EIS-ready but defer the transmission integration until the schema is finalized.
- **Club Filipino's actual rate card and pricing rules:** Menu/package pricing complexity (guest count tiers, discount stacking rules, seasonal adjustments) needs validation against the club's real pricing structure. Build the pricing model to be composable and configurable.
- **PayMongo webhook retry policies:** Specific retry intervals and failure behavior need confirmation during implementation. The idempotent webhook handler pattern is correct regardless.
- **Laravel Reverb at POS-level concurrency:** Reverb is relatively new. Performance under 50 concurrent POS terminals sending KOTs needs load testing during the POS phase. Fallback polling is designed in as insurance.
- **DOLE overtime computation specifics for banquet staff:** Premium pay rates (night differential, holiday, rest day) need HR/legal validation for the hospitality context.
- **Semaphore SMS throughput limits:** Rate limit of 30 req/min confirmed from docs, but actual daily volume capacity and priority queue pricing need validation during notification phase.

## Sources

### Primary (HIGH confidence)
- Laravel 12 official documentation (Sanctum, Fortify, Broadcasting, Horizon, Reverb, Notifications, Authorization)
- spatie/laravel-permission v7, spatie/laravel-activitylog, spatie/laravel-medialibrary -- GitHub repos with version compatibility verified
- BIR Revenue Regulations No. 11-2025 and No. 26-2025 (EIS mandate and deadline extension)
- Philippines Data Privacy Act (RA 10173) via National Privacy Commission
- FullCalendar, VeeValidate, TanStack Table, Chart.js -- official documentation

### Secondary (MEDIUM confidence)
- Competitor analysis from Hotel Tech Report, TechJockey, vendor websites (Tripleseat, Clubessential, Caterease, EventPro, SevenRooms)
- HackerNoon and ITNext articles on booking race conditions and pessimistic locking patterns
- Semaphore API documentation (rate limits, priority queues)
- PayMongo developer documentation (webhooks, payment methods)
- Community articles on modular Laravel architecture (Sevalla, MartinJoo, dev.to)

### Tertiary (LOW confidence)
- finller/laravel-money -- smaller community package, less battle-tested than brick/money itself
- humans/laravel-semaphore -- niche Philippine SMS package, verify maintenance status before adoption
- DOLE overtime computation specifics -- need HR/legal validation for hospitality context

---
*Research completed: 2026-03-17*
*Ready for roadmap: yes*
