# Requirements: Club Filipino Banquet Management System (CF-BMS)

**Defined:** 2026-03-17
**Core Value:** Events Coordinators can manage the full event lifecycle from a single unified platform with real-time visibility across all venues.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Foundation & Platform

- [ ] **PLAT-01**: System uses Laravel 12 + Vue 3 + Inertia v2 with MySQL 8.0, Pusher (WebSocket via Laravel Broadcasting), Redis/Horizon queues
- [ ] **PLAT-02**: Design system implemented with heritage navy/gold palette, Playfair Display + Cormorant Garamond + DM Sans typography, 4px grid, bento layout
- [ ] **PLAT-03**: Three platform layers: Public Website, Client Portal, Admin & Operations — each with distinct layout shells
- [ ] **PLAT-04**: Admin sidebar navigation with 7 module groups matching the design system mockup
- [ ] **PLAT-05**: Responsive design for desktop (1920px), laptop (1366px), and tablet (768px) viewports

### Authentication & Authorization

- [ ] **AUTH-01**: User can log in with email and password via Laravel Sanctum + Fortify
- [ ] **AUTH-02**: Super Admin and Accounting Staff roles require Two-Factor Authentication (TOTP)
- [ ] **AUTH-03**: Six predefined roles: Super Admin, Events Coordinator, F&B Manager, Accounting Staff, Staff, Client
- [ ] **AUTH-04**: Per-module CRUD permission matrix enforced at API middleware and frontend route guard levels
- [ ] **AUTH-05**: Super Admin can create, edit, and deactivate user accounts with role assignment
- [ ] **AUTH-06**: Password policy enforcement with mandatory reset workflow
- [ ] **AUTH-07**: Active session monitoring with forced logout capability for Super Admin
- [ ] **AUTH-08**: Client portal login via secure tokenized link sent to registered email

### Dashboard (Module 01)

- [ ] **DASH-01**: Real-time KPI cards: events this month, pending approvals, monthly revenue vs target, assets in use
- [ ] **DASH-02**: Upcoming events table with quick BEO access and status badges
- [ ] **DASH-03**: Venue utilization progress bars per function space (Grand Ballroom, Garden Terrace, Manila Room, Board Room)
- [ ] **DASH-04**: Revenue breakdown bar chart by event type (Wedding, Corporate, Debut, Social, Anniversary)
- [ ] **DASH-05**: Pending action items panel: BEO approvals, deposit due dates, staff assignments, inquiry follow-ups
- [ ] **DASH-06**: Asset quick-view widget: available, in-use, and under-maintenance counts
- [ ] **DASH-07**: Dashboard data updates in real-time via Pusher WebSocket

### Event Booking & Scheduling (Module 02)

- [ ] **BOOK-01**: Multi-step booking wizard: Event Details → Menu Selection → Allergies & Requests → Staff & Assets → Review & Confirm
- [ ] **BOOK-02**: Real-time venue conflict detection preventing double-booking across all four halls with setup/teardown buffers
- [ ] **BOOK-03**: Booking status lifecycle: Draft → Pending → Confirmed → In Progress → Completed → Cancelled
- [ ] **BOOK-04**: Auto-generation of BEO upon booking confirmation
- [ ] **BOOK-05**: Member vs non-member pricing with automatic discount computation per membership tier
- [ ] **BOOK-06**: Booking reference system with sequential BKG-XXXX numbering
- [ ] **BOOK-07**: Full audit trail of all booking status changes
- [ ] **BOOK-08**: Event-level dietary flags: Nut Allergy, Seafood Allergy, Lactose Intolerant, Gluten-Free, Vegan, Vegetarian, Halal, Kosher
- [ ] **BOOK-09**: Per-table/per-guest allergy profiles with kitchen instructions that propagate to BEO and KOT
- [ ] **BOOK-10**: Structured special requests: surprise cake, wheelchair access, high chair, MC coordination, room temp, corkage, late start, valet, photographer area + free text

### Event Calendar (Module 03)

- [ ] **CAL-01**: Visual monthly and weekly calendar view of all events across all four venues
- [ ] **CAL-02**: Color-coded events by type: Wedding/Debut (amber), Corporate (blue), Social (green), POS/Other (purple)
- [ ] **CAL-03**: Click-to-preview BEO from any calendar event cell
- [ ] **CAL-04**: Month navigation with block-out date visual indicators
- [ ] **CAL-05**: Quick-add new event shortcut from any calendar date cell

### Menus & Packages (Module 04)

- [ ] **MENU-01**: Three standard packages: Silver (₱1,200/pax), Gold (₱1,800/pax), Diamond (₱2,800/pax)
- [ ] **MENU-02**: Custom package builder for special client requirements
- [ ] **MENU-03**: Per-event menu builder with multi-course assignment: appetizer, soup, salad, main, dessert, beverages
- [ ] **MENU-04**: Dietary flag tagging per dish: Halal, Vegan, Vegetarian, Allergen-free, Gluten-free
- [ ] **MENU-05**: Kitchen Order Ticket (KOT) generation per confirmed booking
- [ ] **MENU-06**: Package version history and pricing audit log

### Staff Scheduling (Module 05)

- [ ] **STAF-01**: Staff role assignment per event: Captain Waiter, Head Server, Server, Bartender, Setup Crew, AV Technician
- [ ] **STAF-02**: Cross-event conflict detection flagging staff assigned to overlapping events
- [ ] **STAF-03**: Shift time recording with start/end time and hourly rate per staff member
- [ ] **STAF-04**: Attendance confirmation and overtime hours tracking per DOLE regulations
- [ ] **STAF-05**: Per-event staffing cost summary for profitability analysis
- [ ] **STAF-06**: Printable event-day staff schedule

### Asset Management (Module 06)

- [ ] **ASST-01**: Asset registry with categories, sub-categories, quantity tracking, and per-item condition records
- [ ] **ASST-02**: Per-event asset reservation and allocation preventing double-assignment
- [ ] **ASST-03**: Asset status tracking: Available, In Use, Reserved, Under Maintenance, Retired
- [ ] **ASST-04**: Maintenance flag with automated maintenance ticket creation on damage report
- [ ] **ASST-05**: Procurement request generation for low-stock or retired asset replenishment
- [ ] **ASST-06**: Asset utilization report: most-used vs idle assets by category

### Vendor & Supplier Management (Module 07)

- [ ] **VEND-01**: Vendor profiles: name, service type, contact details, accreditation date, per-event rate, star rating
- [ ] **VEND-02**: Event-to-vendor booking linkage for florists, photographers, bands, AV companies, pastry suppliers
- [ ] **VEND-03**: Accreditation status management: Active, Under Review, Expired
- [ ] **VEND-04**: Booking history and performance rating per vendor
- [ ] **VEND-05**: Annual renewal workflow with expiry date alerts

### Maintenance & Housekeeping (Module 08)

- [ ] **MAINT-01**: Maintenance ticket creation with priority levels: Low, Medium, High, Critical
- [ ] **MAINT-02**: Assignment to maintenance personnel with status lifecycle: Open → In Progress → Resolved → Closed
- [ ] **MAINT-03**: Pre-event setup checklist generation per venue and event type
- [ ] **MAINT-04**: Repair cost logging for asset lifecycle total cost of ownership tracking

### POS — Short Orders (Module 09)

- [ ] **POS-01**: Table or station selection with per-table order history and open order tracking
- [ ] **POS-02**: Category-filtered menu grid: Appetizers, Mains, Drinks, Desserts, Snacks
- [ ] **POS-03**: Real-time cart with quantity controls, item removal, and dynamic total computation
- [ ] **POS-04**: Automatic VAT (12%) and service charge (10%) computation on all orders
- [ ] **POS-05**: Kitchen Order Ticket (KOT) printing or display for kitchen workflow
- [ ] **POS-06**: Multiple payment methods: Cash, GCash, Maya, Credit/Debit Card
- [ ] **POS-07**: Official Receipt (OR) generation with BIR-compliant sequential numbering
- [ ] **POS-08**: End-of-shift POS reconciliation report with itemized sales summary

### Food Cost & Profitability Analysis (Module 10)

- [ ] **COST-01**: Ingredient cost entry per dish with supplier pricing and unit of measure
- [ ] **COST-02**: Food cost percentage computation per dish and per package (target ≤30%)
- [ ] **COST-03**: Gross margin analysis per package tier: Diamond, Gold, Silver
- [ ] **COST-04**: Per-event food cost vs revenue breakdown report
- [ ] **COST-05**: Menu profitability ranking to guide package optimization
- [ ] **COST-06**: Food cost trend analysis: monthly and quarterly variance reporting

### Kitchen Management (Module 11)

- [ ] **KTCH-01**: Real-time KOT board showing active, in-progress, and ready orders via WebSocket
- [ ] **KTCH-02**: Color-coded urgency flags: Green (<10 min), Amber (10-15 min), Red (>15 min)
- [ ] **KTCH-03**: Allergy alert banner on KOT cards pulled from booking per-table/per-guest allergy profiles
- [ ] **KTCH-04**: Per-item allergy flags inline on KOT line items (NUT-FREE, DAIRY-FREE, HALAL)
- [ ] **KTCH-05**: One-click status transitions: New → In Progress → Ready → Served → Archived
- [ ] **KTCH-06**: Per-KOT item breakdown with assigned preparation station (Hot, Cold, Grill, Pastry, Drinks)
- [ ] **KTCH-07**: Event-batch KOTs for large package orders (e.g., 350-pax wedding)
- [ ] **KTCH-08**: Full recipe library with ingredients, quantities, plating instructions, and allergen flags
- [ ] **KTCH-09**: Portion scaling: auto-calculate ingredient quantities based on pax count
- [ ] **KTCH-10**: Ingredient registry with stock levels, reorder threshold, and supplier
- [ ] **KTCH-11**: Real-time stock deduction upon KOT completion or POS order
- [ ] **KTCH-12**: Low-stock alerts with critical, low, and adequate status indicators
- [ ] **KTCH-13**: Kitchen staff roster with per-shift and per-event assignment
- [ ] **KTCH-14**: Station profiles (Hot, Cold, Grill, Pastry, Drinks, Plating) with capacity and assigned staff
- [ ] **KTCH-15**: Station-level performance metrics: avg completion time, tickets per hour

### Billing & Invoicing (Module 12)

- [ ] **BILL-01**: Quotation generation with itemized line items: package, venue rental, AV, corkage fees
- [ ] **BILL-02**: Invoice generation in INV-XXXX sequential format with VAT-inclusive breakdown
- [ ] **BILL-03**: Deposit tracking, progress payment recording, and outstanding balance computation
- [ ] **BILL-04**: Automatic member discount application based on membership tier
- [ ] **BILL-05**: Statement of Account (SOA) generation for client review
- [ ] **BILL-06**: Invoice status workflow: Draft → Sent → Partial Payment → Paid → Overdue
- [ ] **BILL-07**: Payment recording with OR reference number and payment method tracking
- [ ] **BILL-08**: Invoice PDF export and direct email delivery to client
- [ ] **BILL-09**: EIS-ready data model: all BIR Electronic Invoicing System required fields stored from first migration

### Member Accounts & Billing (Module 13)

- [ ] **MEMB-01**: Member registry: membership number, full name, tier, accreditation date, contact details
- [ ] **MEMB-02**: Membership tiers with automatic discount: Standard (5%), Gold (10%), Platinum (15%)
- [ ] **MEMB-03**: Consolidated monthly billing for members with multiple event charges
- [ ] **MEMB-04**: Membership renewal tracking with advance expiry notifications
- [ ] **MEMB-05**: Member spending history and lifetime value computation

### Cashiering & Cash Management (Module 14)

- [ ] **CASH-01**: Cash drawer opening and closing balance management
- [ ] **CASH-02**: Official Receipt (OR) generation with BIR-compliant sequential numbering
- [ ] **CASH-03**: Multi-tender support: Cash, GCash, Maya, Bank Transfer, Credit Card
- [ ] **CASH-04**: Integration with POS and billing for unified daily collection totals
- [ ] **CASH-05**: End-of-day cash report with cash vs digital payment breakdown
- [ ] **CASH-06**: Variance flagging with supervisor approval workflow for over/short amounts

### Reports & Analytics (Module 15)

- [ ] **REPT-01**: Revenue reports: by event type, package tier, venue, period (daily, monthly, quarterly, annual)
- [ ] **REPT-02**: Venue utilization rate per function space with occupancy calendar visualization
- [ ] **REPT-03**: Staff cost analysis per event and per month with overtime summary
- [ ] **REPT-04**: Food cost vs revenue profitability breakdown per package and per event
- [ ] **REPT-05**: POS daily and monthly sales summary with category breakdown
- [ ] **REPT-06**: Loyalty program analytics: points circulation, redemptions, tier distribution
- [ ] **REPT-07**: Inquiry conversion rate: inquiries received vs bookings converted
- [ ] **REPT-08**: Export to PDF and Excel (.xlsx) for management presentations

### Notifications & Messaging (Module 16)

- [ ] **NOTF-01**: Automated booking confirmation notification via email and SMS
- [ ] **NOTF-02**: BEO approval reminder sent 3 days before deadline
- [ ] **NOTF-03**: Payment due alert notification
- [ ] **NOTF-04**: Event day reminder 24 hours prior
- [ ] **NOTF-05**: Post-event thank you notification
- [ ] **NOTF-06**: SMS delivery via Semaphore Philippines API with delivery status callbacks
- [ ] **NOTF-07**: Email delivery via Laravel Mail with HTML template support
- [ ] **NOTF-08**: Manual notification composer for ad-hoc messages
- [ ] **NOTF-09**: Delivery status tracking: Queued, Sent, Delivered, Read, Failed
- [ ] **NOTF-10**: Notification log with full audit trail

### Document Templates (Module 17)

- [ ] **DOCS-01**: Template types: BEO, Event Contract, Sales Invoice, Event Proposal, Post-Event Thank You, Venue Brochure
- [ ] **DOCS-02**: Per-booking template instantiation with auto-population of booking data fields
- [ ] **DOCS-03**: Rich text editor for template customization before client delivery
- [ ] **DOCS-04**: PDF export and direct email delivery from within the system
- [ ] **DOCS-05**: Template version history and admin approval workflow

### Client CRM (Module 18)

- [ ] **CRM-01**: Client profiles: full contact details, member type, booking history, lifetime value, preferences
- [ ] **CRM-02**: Segmentation by type: Club Member, Non-Member, Corporate Account
- [ ] **CRM-03**: Follow-up task scheduling with due date reminders for coordinator
- [ ] **CRM-04**: Client retention metrics: repeat booking rate, average spend, last activity date
- [ ] **CRM-05**: CRM summary dashboard: total clients, member count, corporate accounts, 90-day retention rate
- [ ] **CRM-06**: One-click email/SMS composition from client profile

### Client Portal (Module 19)

- [ ] **PORT-01**: Secure login via tokenized link sent to client's registered email
- [ ] **PORT-02**: Event progress timeline: Inquiry Received → Booking Confirmed → Menu Finalized → BEO Approval → Final Payment → Event Day
- [ ] **PORT-03**: Online BEO review with digital approval or revision request capability
- [ ] **PORT-04**: Invoice viewing with online payment via PayMongo (GCash, Maya, Card)
- [ ] **PORT-05**: Document download center: Contract, BEO, Invoice, Menu Confirmation Letter
- [ ] **PORT-06**: Real-time chat between client and assigned Events Coordinator via WebSocket, scoped per booking
- [ ] **PORT-07**: Chat message history persisted and viewable by both client and coordinator across sessions
- [ ] **PORT-08**: Coordinator receives real-time notification (in-app + optional email) when client sends a chat message

### Public Inquiry Management (Module 20)

- [ ] **INQ-01**: Inquiry intake: client name, contact, event type, preferred date, pax estimate, venue interest, package interest, notes
- [ ] **INQ-02**: Auto-acknowledgment SMS and email sent to client upon submission
- [ ] **INQ-03**: Inquiry status workflow: New → Contacted → Proposal Sent → Converted → Lost
- [ ] **INQ-04**: One-click conversion to full booking record with inquiry data pre-populated
- [ ] **INQ-05**: Inquiry source tracking: Website, Referral, Direct, Social Media, Walk-in
- [ ] **INQ-06**: Response time monitoring with 24-hour SLA alert for coordinators

### Loyalty Program (Module 21)

- [ ] **LOYL-01**: Five-tier structure: Bronze (0-4,999), Silver (5,000-14,999), Gold (15,000-34,999), Platinum (35,000-74,999), Diamond (75,000+)
- [ ] **LOYL-02**: Tier-based member discounts: Bronze 5%, Silver 7%, Gold 10%, Platinum 15%, Diamond 15% + VIP priority
- [ ] **LOYL-03**: Points earning rules: Diamond Package 15pts/₱1K, Gold 10pts/₱1K, Silver 7pts/₱1K, POS 5pts/₱1K
- [ ] **LOYL-04**: Birthday bonus (500 pts/year) and referral bonus (1,000 pts per conversion)
- [ ] **LOYL-05**: Rewards catalog with 9 redeemable rewards from 2,000 to 50,000 points
- [ ] **LOYL-06**: Points ledger with full transaction history per member
- [ ] **LOYL-07**: Automatic tier progression and demotion based on cumulative points

### Venue Configuration (Module 22)

- [ ] **VNUE-01**: Venue profiles: name, description, capacity per setup type, hourly/daily rate
- [ ] **VNUE-02**: Setup type options per venue: Rounds, Classroom, Theatre, Cocktail, Board Meeting
- [ ] **VNUE-03**: Block-out date management for public holidays and scheduled maintenance
- [ ] **VNUE-04**: Minimum pax enforcement per package-venue combination
- [ ] **VNUE-05**: Venue-specific event type restrictions (e.g., Board Room: Corporate and Meetings only)

### Audit Log (Module 24)

- [ ] **AUDT-01**: Records all CRUD actions: who, what module, what action, what record, what time, from what IP
- [ ] **AUDT-02**: Non-editable and non-deletable by any user including Super Admin
- [ ] **AUDT-03**: Advanced filtering: by date range, user, role, module, and action type
- [ ] **AUDT-04**: Suspicious activity detection: multiple failed logins, bulk deletions, off-hours access
- [ ] **AUDT-05**: Export to PDF or Excel for external audit and compliance reporting

### Public Website

- [ ] **WEB-01**: Marketing pages: venue gallery, event packages, heritage content, loyalty program overview
- [ ] **WEB-02**: Public inquiry form integrated with Module 20 inquiry management
- [ ] **WEB-03**: Responsive design matching the public website HTML mockup pixel-accurately
- [ ] **WEB-04**: SEO-optimized with proper meta tags, structured data, and semantic HTML

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Advanced Features

- **ADV-01**: Post-event condition report with photo upload for housekeeping
- **ADV-02**: BIR EIS e-invoicing API transmission (JSON format per RR 11-2025) — data model ready in v1, API integration in v2
- **ADV-03**: Advanced analytics: forecasting, year-over-year comparisons, trend analysis
- **ADV-04**: QR code scanning for asset status checks
- **ADV-05**: Bulk notification capability for event-type or tier-based client segments

## Out of Scope

| Feature | Reason |
|---------|--------|
| Native mobile app | Web-first responsive design; tablet-optimized admin covers mobile needs |
| Universal chat between all user types | Coordinator-to-client chat is in scope (PORT-06/07/08); broad internal staff chat deferred |
| Multi-property support | Single Club Filipino location; clean data model but no multi-tenant architecture |
| Multi-currency | Philippine Peso only; foreign clients pay in PHP |
| Video hosting/streaming | Embed external videos (YouTube/Vimeo); not core to operations |
| AI-powered recommendations | No training data exists; simple "popular packages" queries sufficient initially |
| Drag-and-drop seating chart | Pre-defined layout templates per venue cover 95% of needs at fraction of cost |
| Full general ledger / accounting | Export to external accounting software; GL is a separate regulatory domain |
| Payroll processing | Track labor hours + overtime alerts; export timesheets for external payroll |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| PLAT-01 | Phase 1: Foundation & Configuration | Pending |
| PLAT-02 | Phase 1: Foundation & Configuration | Pending |
| PLAT-03 | Phase 1: Foundation & Configuration | Pending |
| PLAT-04 | Phase 1: Foundation & Configuration | Pending |
| PLAT-05 | Phase 1: Foundation & Configuration | Pending |
| AUTH-01 | Phase 1: Foundation & Configuration | Pending |
| AUTH-02 | Phase 1: Foundation & Configuration | Pending |
| AUTH-03 | Phase 1: Foundation & Configuration | Pending |
| AUTH-04 | Phase 1: Foundation & Configuration | Pending |
| AUTH-05 | Phase 1: Foundation & Configuration | Pending |
| AUTH-06 | Phase 1: Foundation & Configuration | Pending |
| AUTH-07 | Phase 1: Foundation & Configuration | Pending |
| AUTH-08 | Phase 1: Foundation & Configuration | Pending |
| VNUE-01 | Phase 1: Foundation & Configuration | Pending |
| VNUE-02 | Phase 1: Foundation & Configuration | Pending |
| VNUE-03 | Phase 1: Foundation & Configuration | Pending |
| VNUE-04 | Phase 1: Foundation & Configuration | Pending |
| VNUE-05 | Phase 1: Foundation & Configuration | Pending |
| AUDT-01 | Phase 1: Foundation & Configuration | Pending |
| AUDT-02 | Phase 1: Foundation & Configuration | Pending |
| AUDT-03 | Phase 1: Foundation & Configuration | Pending |
| AUDT-04 | Phase 1: Foundation & Configuration | Pending |
| AUDT-05 | Phase 1: Foundation & Configuration | Pending |
| BOOK-01 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-02 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-03 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-04 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-05 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-06 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-07 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-08 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-09 | Phase 2: Core Booking & Calendar | Pending |
| BOOK-10 | Phase 2: Core Booking & Calendar | Pending |
| CAL-01 | Phase 2: Core Booking & Calendar | Pending |
| CAL-02 | Phase 2: Core Booking & Calendar | Pending |
| CAL-03 | Phase 2: Core Booking & Calendar | Pending |
| CAL-04 | Phase 2: Core Booking & Calendar | Pending |
| CAL-05 | Phase 2: Core Booking & Calendar | Pending |
| MENU-01 | Phase 2: Core Booking & Calendar | Pending |
| MENU-02 | Phase 2: Core Booking & Calendar | Pending |
| MENU-03 | Phase 2: Core Booking & Calendar | Pending |
| MENU-04 | Phase 2: Core Booking & Calendar | Pending |
| MENU-05 | Phase 2: Core Booking & Calendar | Pending |
| MENU-06 | Phase 2: Core Booking & Calendar | Pending |
| DOCS-01 | Phase 3: BEO & Document Management | Pending |
| DOCS-02 | Phase 3: BEO & Document Management | Pending |
| DOCS-03 | Phase 3: BEO & Document Management | Pending |
| DOCS-04 | Phase 3: BEO & Document Management | Pending |
| DOCS-05 | Phase 3: BEO & Document Management | Pending |
| BILL-01 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-02 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-03 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-04 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-05 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-06 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-07 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-08 | Phase 4: Billing, Invoicing & Finance | Pending |
| BILL-09 | Phase 4: Billing, Invoicing & Finance | Pending |
| MEMB-01 | Phase 4: Billing, Invoicing & Finance | Pending |
| MEMB-02 | Phase 4: Billing, Invoicing & Finance | Pending |
| MEMB-03 | Phase 4: Billing, Invoicing & Finance | Pending |
| MEMB-04 | Phase 4: Billing, Invoicing & Finance | Pending |
| MEMB-05 | Phase 4: Billing, Invoicing & Finance | Pending |
| CASH-01 | Phase 4: Billing, Invoicing & Finance | Pending |
| CASH-02 | Phase 4: Billing, Invoicing & Finance | Pending |
| CASH-03 | Phase 4: Billing, Invoicing & Finance | Pending |
| CASH-04 | Phase 4: Billing, Invoicing & Finance | Pending |
| CASH-05 | Phase 4: Billing, Invoicing & Finance | Pending |
| CASH-06 | Phase 4: Billing, Invoicing & Finance | Pending |
| DASH-01 | Phase 5: Dashboard, Reports & Notifications | Pending |
| DASH-02 | Phase 5: Dashboard, Reports & Notifications | Pending |
| DASH-03 | Phase 5: Dashboard, Reports & Notifications | Pending |
| DASH-04 | Phase 5: Dashboard, Reports & Notifications | Pending |
| DASH-05 | Phase 5: Dashboard, Reports & Notifications | Pending |
| DASH-06 | Phase 5: Dashboard, Reports & Notifications | Pending |
| DASH-07 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-01 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-02 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-03 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-04 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-05 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-06 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-07 | Phase 5: Dashboard, Reports & Notifications | Pending |
| REPT-08 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-01 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-02 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-03 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-04 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-05 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-06 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-07 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-08 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-09 | Phase 5: Dashboard, Reports & Notifications | Pending |
| NOTF-10 | Phase 5: Dashboard, Reports & Notifications | Pending |
| PORT-01 | Phase 6: Client-Facing | Pending |
| PORT-02 | Phase 6: Client-Facing | Pending |
| PORT-03 | Phase 6: Client-Facing | Pending |
| PORT-04 | Phase 6: Client-Facing | Pending |
| PORT-05 | Phase 6: Client-Facing | Pending |
| PORT-06 | Phase 6: Client-Facing | Pending |
| PORT-07 | Phase 6: Client-Facing | Pending |
| PORT-08 | Phase 6: Client-Facing | Pending |
| CRM-01 | Phase 6: Client-Facing | Pending |
| CRM-02 | Phase 6: Client-Facing | Pending |
| CRM-03 | Phase 6: Client-Facing | Pending |
| CRM-04 | Phase 6: Client-Facing | Pending |
| CRM-05 | Phase 6: Client-Facing | Pending |
| CRM-06 | Phase 6: Client-Facing | Pending |
| INQ-01 | Phase 6: Client-Facing | Pending |
| INQ-02 | Phase 6: Client-Facing | Pending |
| INQ-03 | Phase 6: Client-Facing | Pending |
| INQ-04 | Phase 6: Client-Facing | Pending |
| INQ-05 | Phase 6: Client-Facing | Pending |
| INQ-06 | Phase 6: Client-Facing | Pending |
| WEB-01 | Phase 6: Client-Facing | Pending |
| WEB-02 | Phase 6: Client-Facing | Pending |
| WEB-03 | Phase 6: Client-Facing | Pending |
| WEB-04 | Phase 6: Client-Facing | Pending |
| STAF-01 | Phase 7: Staff, Assets & Vendors | Pending |
| STAF-02 | Phase 7: Staff, Assets & Vendors | Pending |
| STAF-03 | Phase 7: Staff, Assets & Vendors | Pending |
| STAF-04 | Phase 7: Staff, Assets & Vendors | Pending |
| STAF-05 | Phase 7: Staff, Assets & Vendors | Pending |
| STAF-06 | Phase 7: Staff, Assets & Vendors | Pending |
| ASST-01 | Phase 7: Staff, Assets & Vendors | Pending |
| ASST-02 | Phase 7: Staff, Assets & Vendors | Pending |
| ASST-03 | Phase 7: Staff, Assets & Vendors | Pending |
| ASST-04 | Phase 7: Staff, Assets & Vendors | Pending |
| ASST-05 | Phase 7: Staff, Assets & Vendors | Pending |
| ASST-06 | Phase 7: Staff, Assets & Vendors | Pending |
| VEND-01 | Phase 7: Staff, Assets & Vendors | Pending |
| VEND-02 | Phase 7: Staff, Assets & Vendors | Pending |
| VEND-03 | Phase 7: Staff, Assets & Vendors | Pending |
| VEND-04 | Phase 7: Staff, Assets & Vendors | Pending |
| VEND-05 | Phase 7: Staff, Assets & Vendors | Pending |
| MAINT-01 | Phase 7: Staff, Assets & Vendors | Pending |
| MAINT-02 | Phase 7: Staff, Assets & Vendors | Pending |
| MAINT-03 | Phase 7: Staff, Assets & Vendors | Pending |
| MAINT-04 | Phase 7: Staff, Assets & Vendors | Pending |
| POS-01 | Phase 8: POS & Kitchen Management | Pending |
| POS-02 | Phase 8: POS & Kitchen Management | Pending |
| POS-03 | Phase 8: POS & Kitchen Management | Pending |
| POS-04 | Phase 8: POS & Kitchen Management | Pending |
| POS-05 | Phase 8: POS & Kitchen Management | Pending |
| POS-06 | Phase 8: POS & Kitchen Management | Pending |
| POS-07 | Phase 8: POS & Kitchen Management | Pending |
| POS-08 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-01 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-02 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-03 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-04 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-05 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-06 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-07 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-08 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-09 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-10 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-11 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-12 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-13 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-14 | Phase 8: POS & Kitchen Management | Pending |
| KTCH-15 | Phase 8: POS & Kitchen Management | Pending |
| COST-01 | Phase 8: POS & Kitchen Management | Pending |
| COST-02 | Phase 8: POS & Kitchen Management | Pending |
| COST-03 | Phase 8: POS & Kitchen Management | Pending |
| COST-04 | Phase 8: POS & Kitchen Management | Pending |
| COST-05 | Phase 8: POS & Kitchen Management | Pending |
| COST-06 | Phase 8: POS & Kitchen Management | Pending |
| LOYL-01 | Phase 9: Loyalty Program | Pending |
| LOYL-02 | Phase 9: Loyalty Program | Pending |
| LOYL-03 | Phase 9: Loyalty Program | Pending |
| LOYL-04 | Phase 9: Loyalty Program | Pending |
| LOYL-05 | Phase 9: Loyalty Program | Pending |
| LOYL-06 | Phase 9: Loyalty Program | Pending |
| LOYL-07 | Phase 9: Loyalty Program | Pending |

**Coverage:**
- v1 requirements: 175 total
- Mapped to phases: 175
- Unmapped: 0

---
*Requirements defined: 2026-03-17*
*Last updated: 2026-03-17 after adding real-time coordinator-client chat (PORT-07, PORT-08)*
