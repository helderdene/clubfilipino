# Architecture Patterns

**Domain:** Banquet & Events Management System (enterprise, single-property)
**Researched:** 2026-03-17
**Confidence:** HIGH (domain well-understood; stack is proven Laravel 12 + Inertia v2 + Vue 3)

---

## Recommended Architecture

The CF-BMS is a **modular monolith** built on Laravel 12 with Inertia.js v2 as the glue layer between server-side controllers and Vue 3 SPA pages. It is NOT a microservices architecture, NOT a traditional REST API + separate SPA, and NOT multi-tenant. It is a single-database, single-deployment Laravel application serving three platform layers through route-group separation and middleware-based access control.

### Why Modular Monolith (Not Microservices, Not Flat MVC)

- **24 modules** share deeply interconnected data (bookings touch venues, menus, staff, assets, billing, BEOs, loyalty). Microservices would create a distributed data nightmare for a single-property club.
- Flat MVC (everything in `app/Http/Controllers/`) becomes unmanageable at 24 modules with 50+ models. Domain-organized code is essential.
- Inertia.js eliminates the need for a separate API layer -- controllers return Inertia responses directly, so there is no REST API to build or maintain for the primary application. External integrations (PayMongo webhooks, Semaphore callbacks) use standard Laravel API routes.

### High-Level System Diagram

```
                    +------------------------------------------+
                    |              NGINX / Herd                 |
                    |         (HTTPS Termination)               |
                    +----+------------+------------+-----------+
                         |            |            |
                    Public Web   Client Portal   Admin Panel
                    (no auth)    (client auth)   (staff auth)
                         |            |            |
                    +----+------------+------------+-----------+
                    |         Laravel 12 Application            |
                    |                                           |
                    |  routes/web.php   routes/api.php          |
                    |       |                |                   |
                    |  Middleware Layer (auth, role, 2FA)        |
                    |       |                                   |
                    |  Controllers (Inertia responses)          |
                    |       |                                   |
                    |  Action Classes (business logic)          |
                    |       |                                   |
                    |  Eloquent Models + Policies               |
                    |       |                                   |
                    +---+---+---+---+---+---+---+---+-----------+
                        |       |       |       |
                    MySQL 8  Redis   S3/Disk  Reverb (WS)
                    (data)  (queue)  (files)  (real-time)
                        |
                    +---+---+
                    | Horizon |  (queue worker)
                    +---------+
```

### Three Platform Layers

| Layer | URL Pattern | Auth | Purpose |
|-------|-------------|------|---------|
| **Public Website** | `/`, `/venues`, `/packages`, `/inquiry` | None | Marketing, venue gallery, inquiry form |
| **Client Portal** | `/portal/*` | Client (token-link or email/password) | BEO approval, payments, timeline, documents |
| **Admin Panel** | `/admin/*` | Staff roles (session + optional 2FA) | All 23 operational modules |

All three layers are served by the same Laravel application. They are separated by route groups and middleware, NOT separate deployments.

---

## Component Boundaries

### Domain Module Organization

Organize the 24 modules into **7 domain groups** inside `app/`. Each domain group contains its own Models, Actions, Controllers, Form Requests, Events, Listeners, and Policies. This is NOT a package-based modular system (like `nwidart/modules`) -- it uses Laravel's native directory structure with domain-based subdirectories.

```
app/
  Domains/
    Booking/
      Models/          (Booking, BookingStatusChange)
      Actions/         (CreateBooking, ConfirmBooking, CancelBooking)
      Controllers/     (BookingController, BookingWizardController)
      Requests/        (StoreBookingRequest, UpdateBookingRequest)
      Events/          (BookingConfirmed, BookingCancelled)
      Listeners/       (GenerateBeoOnConfirmation, NotifyClientOnConfirmation)
      Policies/        (BookingPolicy)

    Venue/
      Models/          (Venue, VenueSetupType, BlockoutDate)
      Actions/         (CheckVenueAvailability)
      Controllers/     (VenueController, VenueConfigController)

    Beo/
      Models/          (Beo, BeoRevision)
      Actions/         (GenerateBeo, ApproveBeo, RequestBeoRevision)
      Controllers/     (BeoController, BeoApprovalController)

    Menu/
      Models/          (Package, MenuItem, MenuCourse, Recipe, Ingredient)
      Actions/         (BuildCustomMenu, CalculateFoodCost)
      Controllers/     (PackageController, MenuBuilderController, RecipeController)

    Staff/
      Models/          (StaffMember, StaffSchedule)
      Actions/         (AssignStaffToEvent, DetectStaffConflicts)
      Controllers/     (StaffController, StaffScheduleController)

    Asset/
      Models/          (Asset, AssetAllocation, MaintenanceTicket)
      Actions/         (ReserveAssetsForEvent, CreateMaintenanceTicket)
      Controllers/     (AssetController, MaintenanceController)

    Vendor/
      Models/          (Vendor, VendorBooking)
      Actions/         (BookVendor, RenewAccreditation)
      Controllers/     (VendorController)

    Finance/
      Models/          (Invoice, InvoiceItem, Payment, PosOrder, PosOrderItem, CashDrawer)
      Actions/         (GenerateInvoice, RecordPayment, ReconcileCashDrawer)
      Controllers/     (InvoiceController, PaymentController, CashierController)
      Services/        (VatCalculator, OrNumberGenerator)

    Pos/
      Models/          (PosOrder, PosOrderItem, PosSession)
      Actions/         (PlacePosOrder, SettlePosOrder)
      Controllers/     (PosTerminalController, PosReconciliationController)

    Kitchen/
      Models/          (KitchenOrderTicket, KotItem, Station)
      Actions/         (RouteKotToStations, UpdateKotStatus)
      Controllers/     (KotDisplayController, StationController)

    Client/
      Models/          (Client, ClientNote, FollowUp)
      Actions/         (ConvertInquiryToBooking, SegmentClients)
      Controllers/     (ClientCrmController, ClientPortalController)

    Inquiry/
      Models/          (Inquiry)
      Actions/         (SubmitInquiry, ConvertInquiry)
      Controllers/     (PublicInquiryController, InquiryManagementController)

    Member/
      Models/          (Member, MemberTier)
      Actions/         (ApplyMemberDiscount, RenewMembership)
      Controllers/     (MemberController)

    Loyalty/
      Models/          (LoyaltyPoint, LoyaltyReward, LoyaltyRedemption)
      Actions/         (EarnPoints, RedeemReward, RecalculateTier)
      Controllers/     (LoyaltyController, RewardsController)

    Notification/
      Actions/         (SendSms, SendEmail, DispatchBulkNotification)
      Controllers/     (NotificationController)
      Notifications/   (BookingConfirmedNotification, PaymentDueNotification, etc.)

    Document/
      Models/          (DocumentTemplate, GeneratedDocument)
      Actions/         (RenderDocument, PopulateTemplate)
      Controllers/     (DocumentTemplateController)

    Report/
      Actions/         (GenerateRevenueReport, GenerateUtilizationReport)
      Controllers/     (ReportController)
      Exports/         (RevenueExport, StaffCostExport)  -- Laravel Excel

    Audit/
      Models/          (AuditLog)
      Actions/         (LogAction)
      Observers/       (GlobalAuditObserver)

    Auth/
      Controllers/     (extends Fortify defaults)
      Actions/         (custom 2FA enforcement)

  Enums/
    BookingStatus.php
    InvoiceStatus.php
    InquiryStatus.php
    KotStatus.php
    MemberTier.php
    LoyaltyTier.php
    PaymentMethod.php
    TicketPriority.php
    VenueSetupType.php
    EventType.php
    UserRole.php
```

### Component Responsibility Matrix

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| **Booking** | Event creation, wizard, status lifecycle | Venue (availability), Menu (selection), Staff (assignment), Asset (reservation), Beo (generation), Finance (invoicing), Client (ownership), Loyalty (points) |
| **Venue** | Space definitions, capacities, block-outs, conflict detection | Booking (availability queries), Asset (venue-specific assets) |
| **Beo** | BEO generation, approval workflow, revisions | Booking (source data), Menu (menu details), Client (approval), Document (PDF generation), Kitchen (KOT linkage) |
| **Menu** | Packages, menu items, recipes, food costs | Booking (menu selection), Kitchen (recipes), Finance (pricing), Pos (menu items) |
| **Staff** | Staff profiles, event assignment, conflict detection, attendance | Booking (staffing), Kitchen (kitchen staff), Finance (labor costs) |
| **Asset** | Physical inventory, per-event allocation, maintenance | Booking (asset reservation), Venue (venue-linked assets) |
| **Vendor** | External supplier registry, event bookings | Booking (vendor assignment) |
| **Finance** | Invoices, payments, VAT, OR numbers, cashiering | Booking (billing source), Member (discounts), Loyalty (points trigger), Pos (daily totals) |
| **Pos** | Walk-in/during-event short orders, cart, settlement | Kitchen (KOT generation), Finance (payment recording), Menu (item catalog), Loyalty (points) |
| **Kitchen** | KOT display, station routing, prep tracking | Pos (order source), Beo (event batch KOTs), Menu (recipes), Staff (kitchen staff) |
| **Client** | CRM, segmentation, follow-ups | Booking (history), Inquiry (conversion source), Member (membership link) |
| **Inquiry** | Public form intake, status workflow, conversion | Client (new client creation), Booking (conversion target) |
| **Member** | Club membership tiers, discounts | Client (profile link), Finance (discount application), Loyalty (tier sync) |
| **Loyalty** | Points ledger, tier computation, rewards redemption | Member (tier updates), Finance (payment triggers), Booking (points source) |
| **Notification** | SMS, email, automated triggers | All domains (event-driven triggers) |
| **Document** | Template management, PDF generation | Beo, Finance (invoice PDF), Booking (contract PDF) |
| **Report** | Analytics, exports | Finance, Booking, Venue, Staff, Pos, Loyalty (read-only aggregation) |
| **Audit** | Immutable activity log | All domains (observer-based logging) |

---

## Data Flow

### Primary Flow: Inquiry to Post-Event

```
Public Inquiry Form
       |
       v
  [Inquiry Created] ---> Auto SMS/Email Acknowledgment
       |
  Coordinator Reviews
       |
       v
  [Convert to Booking] ---> Client record created/linked
       |                     Booking in Draft status
       v
  Booking Wizard (5 steps):
    1. Event Details + Venue Selection
       --> CheckVenueAvailability (conflict detection)
    2. Menu Selection (package or custom)
       --> Link package/menu items to booking
    3. Dietary & Special Requests
       --> Store allergy profiles, special flags
    4. Staff & Asset Assignment
       --> DetectStaffConflicts, ReserveAssetsForEvent
    5. Review & Confirm
       --> Booking status: Pending -> Confirmed
       |
       v
  [BookingConfirmed Event] triggers:
    |-- GenerateBeo (auto-create BEO from booking data)
    |-- GenerateInvoice (create initial invoice with deposit)
    |-- NotifyClient (SMS + email with portal link)
    |-- EarnPoints (if member, calculate loyalty points)
       |
       v
  Client Portal: BEO Review
       |
  Approve or Request Revision
       |
       v
  [BeoApproved Event] triggers:
    |-- GenerateKOT (create kitchen order tickets for event)
    |-- NotifyKitchen (push to KOT display via Reverb)
       |
       v
  Event Day:
    |-- KOT Display shows active orders
    |-- POS handles walk-in short orders
    |-- Staff check in via schedule
       |
       v
  Post-Event:
    |-- Final invoice with adjustments
    |-- Payment collection + OR generation
    |-- Loyalty points credited
    |-- Post-event thank-you notification
    |-- Booking status: Completed
```

### Real-Time Data Flow (Laravel Reverb)

```
Server-side Event (e.g., BookingConfirmed, KotStatusUpdated, PaymentReceived)
       |
       v
  Laravel Broadcasting (ShouldBroadcast)
       |
       v
  Laravel Reverb WebSocket Server
       |
       v
  Vue.js Echo Client (subscribed to channels)
       |
       v
  UI Updates (dashboard KPIs, KOT board, POS sync, calendar refresh)
```

**Channel Strategy:**

| Channel Type | Channel Name | Purpose | Subscribers |
|-------------|-------------|---------|-------------|
| Private | `admin.dashboard` | KPI updates, pending actions | All admin roles |
| Private | `booking.{id}` | Booking status changes | Assigned coordinator |
| Private | `kitchen.display` | KOT board updates | Kitchen staff, F&B Manager |
| Private | `pos.terminal.{id}` | POS order sync | Cashier at terminal |
| Private | `portal.client.{id}` | Client portal updates | Specific client |
| Presence | `venue.calendar` | Who is viewing calendar | Events coordinators |

### POS Data Flow (Speed-Critical Path)

```
Cashier selects items in POS UI
       |
       v
  PlacePosOrder Action:
    1. Create POS order record
    2. Calculate subtotal + VAT (12%) + service charge (10%)
    3. Generate KOT and broadcast to kitchen
    4. Return order confirmation to POS terminal
       |
       v
  Kitchen receives KOT via Reverb (< 50ms)
       |
       v
  Kitchen updates status: New -> In Progress -> Ready -> Served
    (each transition broadcast back to POS terminal)
       |
       v
  SettlePosOrder Action:
    1. Record payment (cash/card/GCash/Maya)
    2. Generate OR with BIR-compliant sequential number
    3. Update daily cash drawer totals
    4. If member, trigger EarnPoints
```

### Financial Data Flow

```
Booking Confirmed
       |
       v
  GenerateInvoice:
    - Line items from package, venue rental, extras
    - Apply member discount (5%/10%/15%)
    - Calculate VAT (12%) on taxable items
    - Set deposit amount and due date
       |
       v
  Client pays via Portal (PayMongo) or in-person (Cashier)
       |
       v
  RecordPayment:
    - Create payment record with method, reference
    - Generate OR with sequential BIR number
    - Update invoice balance
    - If fully paid: Invoice status -> Paid
    - Broadcast PaymentReceived event
       |
       v
  EarnPoints (if member):
    - Calculate points based on package tier
    - Credit to loyalty ledger
    - Check if tier upgrade triggered
       |
       v
  End of Day: ReconcileCashDrawer
    - Sum all payments by method
    - Compare to cash drawer expected vs. actual
    - Flag variances for supervisor review
```

---

## Patterns to Follow

### Pattern 1: Action Classes for Business Logic

**What:** Single-purpose classes that encapsulate one business operation. Each action has one public `handle()` or `__invoke()` method.

**When:** Any operation that involves more than a simple CRUD. If a controller method has more than 5 lines of logic, extract to an action.

**Why:** Controllers stay thin (Inertia response only). Actions are testable in isolation. Actions can be called from controllers, commands, jobs, or other actions.

**Example:**
```php
// app/Domains/Booking/Actions/ConfirmBooking.php
class ConfirmBooking
{
    public function __construct(
        private GenerateBeo $generateBeo,
        private GenerateInvoice $generateInvoice,
    ) {}

    public function handle(Booking $booking): Booking
    {
        $booking->update(['status' => BookingStatus::Confirmed]);

        $this->generateBeo->handle($booking);
        $this->generateInvoice->handle($booking);

        event(new BookingConfirmed($booking));

        return $booking;
    }
}
```

### Pattern 2: Domain Events for Cross-Module Communication

**What:** When one domain needs to trigger behavior in another domain, use Laravel events and listeners rather than direct calls.

**When:** Booking confirmation triggering BEO generation, invoice creation, notifications, and loyalty points. Payment recording triggering receipt generation and loyalty credits.

**Why:** Prevents tight coupling between domains. A booking does not need to know about loyalty points -- it fires `BookingConfirmed`, and the Loyalty listener handles its own logic.

**Example:**
```php
// BookingConfirmed event fired from ConfirmBooking action
// Listeners registered in EventServiceProvider:
// BookingConfirmed::class => [
//     GenerateBeoOnConfirmation::class,
//     CreateInitialInvoice::class,
//     SendBookingConfirmationNotification::class,
//     CreditLoyaltyPointsOnConfirmation::class,
// ]
```

### Pattern 3: Venue Conflict Detection via Database Locking

**What:** Use database-level pessimistic locking when checking venue availability and creating bookings to prevent race conditions (two coordinators booking the same venue for the same date/time).

**When:** Always during the booking creation step that selects a venue and date.

**Why:** Optimistic checks (query then insert) fail under concurrent access. With 50 concurrent admin users, two coordinators could book the Grand Ballroom for the same wedding date.

**Example:**
```php
// app/Domains/Venue/Actions/CheckVenueAvailability.php
class CheckVenueAvailability
{
    public function handle(int $venueId, Carbon $eventDate, Carbon $startTime, Carbon $endTime): bool
    {
        return DB::transaction(function () use ($venueId, $eventDate, $startTime, $endTime) {
            $conflicts = Booking::query()
                ->where('venue_id', $venueId)
                ->where('event_date', $eventDate)
                ->where('status', '!=', BookingStatus::Cancelled)
                ->where(function ($q) use ($startTime, $endTime) {
                    $q->whereBetween('start_time', [$startTime, $endTime])
                      ->orWhereBetween('end_time', [$startTime, $endTime])
                      ->orWhere(function ($q2) use ($startTime, $endTime) {
                          $q2->where('start_time', '<=', $startTime)
                              ->where('end_time', '>=', $endTime);
                      });
                })
                ->lockForUpdate()
                ->exists();

            return !$conflicts;
        });
    }
}
```

### Pattern 4: Inertia Shared Data for Cross-Cutting Concerns

**What:** Use Inertia's `share()` in `HandleInertiaRequests` middleware for data needed across all admin pages: current user, role, permissions, pending action counts, unread notifications.

**When:** Any data displayed in the admin sidebar, top bar, or notification bell.

**Why:** Avoids repeating the same data queries in every controller. Inertia's shared data is efficient and cacheable.

**Example:**
```php
// app/Http/Middleware/HandleInertiaRequests.php
public function share(Request $request): array
{
    return array_merge(parent::share($request), [
        'auth' => fn () => $request->user() ? [
            'user' => $request->user()->only('id', 'name', 'email', 'role'),
            'permissions' => $request->user()->getPermissions(),
        ] : null,
        'pendingActions' => fn () => $request->user() ? [
            'beoApprovals' => Beo::pending()->count(),
            'overdueInvoices' => Invoice::overdue()->count(),
            'newInquiries' => Inquiry::uncontacted()->count(),
        ] : null,
        'flash' => fn () => [
            'success' => $request->session()->get('success'),
            'error' => $request->session()->get('error'),
        ],
    ]);
}
```

### Pattern 5: Deferred Props for Heavy Data (Inertia v2)

**What:** Use Inertia v2 deferred props for secondary data on pages that have a primary view and supplementary widgets.

**When:** Dashboard page (KPIs load fast, charts load deferred). Booking detail page (core data loads fast, audit history deferred). Report pages (filters load fast, report data deferred after filter selection).

**Why:** Sub-2-second page loads. Primary content renders immediately; secondary content streams in with skeleton loaders.

### Pattern 6: Queued Jobs for Heavy Operations

**What:** PDF generation, report compilation, bulk notifications, food cost recalculation, and loyalty tier recomputation run as queued jobs via Laravel Horizon + Redis.

**When:** Any operation that takes more than 500ms or involves external API calls (Semaphore SMS, PayMongo, AWS SES).

**Why:** Keeps web requests fast. Users see immediate feedback ("Invoice is being generated...") while the job runs in the background.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Fat Controllers

**What:** Putting business logic directly in controller methods.

**Why bad:** Untestable without HTTP. Duplicated logic when the same operation is needed from a command or job. Violates single responsibility.

**Instead:** Extract to Action classes. Controllers should be 5-10 lines: validate, call action, return Inertia response.

### Anti-Pattern 2: Repository Pattern Over Eloquent

**What:** Wrapping every Eloquent query in a repository interface.

**Why bad:** Laravel's Eloquent IS the data access layer. Adding repositories creates unnecessary abstraction for a monolithic Laravel app. The spec has ~50 models -- 50 repository interfaces + implementations is wasted effort.

**Instead:** Use Eloquent query scopes on models for reusable queries. Use Action classes for complex multi-model operations.

### Anti-Pattern 3: Building a Separate REST API

**What:** Creating a full REST API layer (api/v1/bookings) and consuming it from the Vue frontend.

**Why bad:** Inertia eliminates this entirely. Controllers return `Inertia::render()` responses with props. Building a REST API doubles the work for zero benefit when the only consumer is the Inertia frontend.

**Instead:** Use Inertia controllers for the SPA. Only build API routes for: external webhooks (PayMongo), SMS callbacks (Semaphore), and the client portal token-based endpoints if needed.

### Anti-Pattern 4: Polling for Real-Time Updates

**What:** Using `setInterval` or Inertia polling for KOT display, dashboard KPIs, or POS sync.

**Why bad:** Laravel Reverb is in the stack specifically for this. Polling wastes server resources and has latency. The KOT display needs sub-second updates for kitchen efficiency.

**Instead:** Use Laravel Reverb WebSocket channels with Echo on the frontend. Only use Inertia v2 polling for low-frequency updates where WebSocket channels are overkill (e.g., refresh report data every 60 seconds).

### Anti-Pattern 5: Global Scopes for Soft Multi-Tenancy

**What:** Using global Eloquent scopes to filter data by role (e.g., clients only see their own bookings).

**Why bad:** Global scopes are fragile, forgotten in reporting queries, and cause subtle bugs. With 6 roles and 24 modules, the scope matrix becomes unmanageable.

**Instead:** Use Laravel Policies for authorization (can this user see this booking?). Use explicit query scopes in controllers (e.g., `Booking::where('client_id', auth()->id())`). Use middleware for route-level access control.

---

## Suggested Build Order (Dependencies Between Components)

The build order is dictated by data dependencies. Modules that other modules depend on must be built first.

### Tier 0: Foundation (Build First)

These are prerequisites for everything else.

| Component | Why First |
|-----------|-----------|
| Auth + RBAC (Module 23) | Every other module requires authentication and role checks |
| Audit Log (Module 24) | Must be active from day one to log all subsequent development |
| Venue Configuration (Module 22) | Bookings, calendar, and BEOs all reference venues |
| Client/Member models | Bookings, inquiries, portal, loyalty all reference clients |

### Tier 1: Core Booking Loop

| Component | Dependencies | Why This Tier |
|-----------|-------------|---------------|
| Event Booking (Module 02) | Venues, Clients, Auth | Central entity -- invoices, BEOs, staff, assets all hang off bookings |
| Event Calendar (Module 03) | Bookings, Venues | Visual interface to the booking data |
| BEO Generation (Module Beo subset) | Bookings, Menus | Auto-generated from booking; needed for client approval flow |
| Menu & Packages (Module 04) | None (reference data) | Needed by booking wizard step 2 and BEO generation |

### Tier 2: Operations & Finance Core

| Component | Dependencies | Why This Tier |
|-----------|-------------|---------------|
| Staff Scheduling (Module 05) | Bookings, Auth | Needed by booking wizard step 4 |
| Asset Management (Module 06) | Bookings | Needed by booking wizard step 4 |
| Billing & Invoicing (Module 12) | Bookings, Clients, Members | Revenue tracking starts here |
| Cashiering (Module 14) | Billing, Payments | OR generation, daily reconciliation |
| Dashboard (Module 01) | Bookings, Billing, Venue | Aggregates data from booking and finance |

### Tier 3: F&B Operations

| Component | Dependencies | Why This Tier |
|-----------|-------------|---------------|
| POS Terminal (Module 09) | Menu items, Kitchen, Finance | Independent revenue stream; needs menu catalog |
| Kitchen Management (Module 11) | Menu, POS, Bookings (for event KOTs) | Receives orders from both POS and event BEOs |
| Food Cost Analysis (Module 10) | Menu, Recipes, Ingredients | Requires recipe and ingredient data to compute costs |

### Tier 4: Client-Facing & Communication

| Component | Dependencies | Why This Tier |
|-----------|-------------|---------------|
| Client Portal (Module 19) | Bookings, BEOs, Invoices, Payments | Client-facing view of existing internal data |
| Public Inquiry (Module 20) | Clients, Bookings (conversion) | Entry point that feeds into booking |
| Public Website | Venues, Packages | Marketing; read-only view of reference data |
| Notifications (Module 16) | All modules (triggered by events) | Cross-cutting; best built after event sources exist |
| Document Templates (Module 17) | BEOs, Invoices, Bookings | PDF generation for existing documents |
| Client CRM (Module 18) | Clients, Bookings, Inquiries | Aggregation of client interaction data |

### Tier 5: Loyalty & Vendors

| Component | Dependencies | Why This Tier |
|-----------|-------------|---------------|
| Member Accounts (Module 13) | Clients, Finance | Tier discounts affect billing |
| Loyalty Program (Module 21) | Members, Payments, Bookings | Points earned from financial transactions |
| Vendor Management (Module 07) | Bookings | Low coupling; optional enrichment of events |
| Maintenance (Module 08) | Assets, Venues | Low coupling; operational support module |

### Tier 6: Analytics & Reporting

| Component | Dependencies | Why This Tier |
|-----------|-------------|---------------|
| Reports & Analytics (Module 15) | All modules | Read-only aggregation; needs data to report on |

### Dependency Graph (Critical Path)

```
Auth/RBAC ─────> Venues ──────> Bookings ──────> BEOs ──────> Client Portal
    |                              |                              |
    |                              +───> Invoices ──> Payments ──> Loyalty
    |                              |                              |
    |                              +───> Staff Scheduling         |
    |                              |                              |
    |                              +───> Asset Allocation         |
    |                              |                              |
    +──────> Menus/Packages ───────+───> POS ──> Kitchen/KOT     |
                                                                  |
    Inquiries ──────> [Convert] ──> Bookings                     |
                                                                  |
    All Modules ───────────────────> Notifications               |
    All Modules ───────────────────> Audit Log                   |
    All Modules ───────────────────> Reports (read-only)         |
```

---

## Frontend Architecture (Vue 3 + Inertia v2)

### Page Organization

```
resources/js/
  pages/
    Public/              -- Public website pages (no auth)
      Welcome.vue
      Venues/
        Index.vue
        Show.vue
      Packages.vue
      Inquiry.vue
      Heritage.vue

    Portal/              -- Client portal pages
      Dashboard.vue
      Booking/
        Show.vue
        Timeline.vue
      Beo/
        Review.vue
      Invoice/
        Index.vue
        Pay.vue
      Documents.vue

    Admin/               -- Admin panel pages (all 23 modules)
      Dashboard.vue
      Booking/
        Index.vue
        Create.vue        -- Multi-step wizard
        Show.vue
        Edit.vue
      Calendar/
        Index.vue
      Beo/
        Index.vue
        Show.vue
      Menu/
        Packages/
          Index.vue
          Create.vue
        Items/
          Index.vue
      Staff/
        Index.vue
        Schedule.vue
      Asset/
        Index.vue
      Vendor/
        Index.vue
      Kitchen/
        KotDisplay.vue    -- Full-screen KOT board
        Stations.vue
        Recipes/
          Index.vue
      Pos/
        Terminal.vue       -- Full-screen POS interface
        Reconciliation.vue
      Finance/
        Invoice/
          Index.vue
          Show.vue
        Payment/
          Index.vue
        Cashier/
          Index.vue
      Client/
        Index.vue
        Show.vue
      Inquiry/
        Index.vue
        Show.vue
      Member/
        Index.vue
        Show.vue
      Loyalty/
        Index.vue
        Rewards.vue
      Notification/
        Index.vue
        Compose.vue
      Document/
        Templates.vue
      Report/
        Index.vue
        [ReportType].vue
      Settings/
        Venue.vue
        Users.vue
        AuditLog.vue

  components/
    ui/                  -- Design system primitives (buttons, inputs, cards, badges)
    layout/
      AdminLayout.vue    -- Sidebar + topbar for admin
      PortalLayout.vue   -- Client portal chrome
      PublicLayout.vue   -- Marketing site layout
    shared/              -- Reusable composites (DataTable, StatusBadge, FileUpload)
    booking/             -- Domain-specific components
    kitchen/
    pos/
    finance/

  composables/
    usePermissions.ts    -- Role/permission checks
    useEcho.ts           -- WebSocket channel subscriptions
    useFormatCurrency.ts -- PHP peso formatting
    useVatCalculation.ts -- VAT computation helpers

  types/
    index.d.ts           -- Shared TypeScript interfaces from Laravel models
```

### Layout Strategy

| Layout | Used By | Key Features |
|--------|---------|--------------|
| `AdminLayout` | All `/admin/*` pages | Collapsible sidebar with module navigation, topbar with user menu + notification bell, breadcrumbs, pending action badges |
| `PortalLayout` | All `/portal/*` pages | Simplified nav (timeline, documents, invoices), heritage branding, no sidebar |
| `PublicLayout` | All public pages | Marketing navigation, full-width hero sections, footer with contact |

---

## Database Architecture Notes

### Key Indexing Strategy

| Table | Indexes Required | Reason |
|-------|-----------------|--------|
| `bookings` | `(venue_id, event_date, status)` | Conflict detection queries |
| `bookings` | `(client_id, status)` | Client portal booking list |
| `bookings` | `(coordinator_id, event_date)` | Coordinator dashboard |
| `invoices` | `(booking_id, status)` | Invoice lookup and overdue queries |
| `payments` | `(invoice_id, created_at)` | Payment history |
| `pos_orders` | `(cashier_id, created_at, status)` | POS reconciliation |
| `staff_schedules` | `(staff_id, booking_id)` | Conflict detection |
| `loyalty_points` | `(member_id, created_at)` | Points balance computation |
| `audit_logs` | `(user_id, module, created_at)` | Audit log filtering |
| `kot_items` | `(station_id, status)` | Kitchen display queries |

### Soft Deletes Strategy

Use soft deletes (`SoftDeletes` trait) on: `bookings`, `clients`, `invoices`, `members`, `staff`, `assets`, `vendors`, `menu_items`, `packages`. Do NOT soft-delete: `audit_logs` (immutable), `payments` (financial record), `loyalty_points` (ledger), `notifications` (log).

### JSON Columns (MySQL 8.0)

Use JSON columns for semi-structured data that varies per record:
- `bookings.special_requests` -- array of checked request flags + free text
- `bookings.dietary_requirements` -- per-table allergy profiles
- `beos.timeline` -- event day timeline entries
- `beos.setup_notes` -- venue setup specifications
- `packages.features` -- package feature list (varies by package)
- `document_templates.variables` -- available merge fields per template type

---

## Scalability Considerations

| Concern | At 50 Users (Launch) | At 200 Users (Growth) | At 500+ Users (Unlikely for Single Club) |
|---------|---------------------|----------------------|----------------------------------------|
| Database | Single MySQL instance; proper indexing sufficient | Read replica for reports; query caching via Redis | Partition audit_logs by month; archive old bookings |
| WebSocket | Single Reverb instance handles thousands | Still single instance | Horizontal scaling with Redis pub/sub |
| Queue | Single Horizon worker | 2-3 workers; separate queues for notifications vs. PDF generation | Dedicated queue per domain |
| File Storage | Local disk (S3 later) | S3 with CDN for public assets | S3 with lifecycle policies for old documents |
| Session/Cache | Redis single instance | Redis with memory limits | Redis cluster (overkill for this scale) |

**Realistic assessment:** A single-property club with 4 venues will not exceed 50 concurrent admin users and a few hundred client portal users. The architecture handles this comfortably on a single VPS with MySQL, Redis, and Reverb. Do not over-engineer for scale that will never materialize.

---

## Sources

- [GeeksforGeeks: How to Design a Database for Event Management](https://www.geeksforgeeks.org/dbms/how-to-design-a-database-for-event-management/) -- Database schema patterns for event management
- [Building Modular Systems in Laravel](https://sevalla.com/blog/building-modular-systems-laravel/) -- Practical guide to modular monolith in Laravel
- [Laravel Actions and Services](https://dev.to/tegos/laravel-actions-and-services-360d) -- Action pattern vs service classes
- [Domain-Driven Design with Laravel: Actions in Action](https://martinjoo.dev/domain-driven-design-with-laravel-actions-in-action) -- DDD with Action classes in Laravel
- [Real-Time Laravel: WebSockets with Reverb (2025)](https://masteryoflaravel.medium.com/real-time-laravel-a-complete-practical-guide-to-websockets-with-laravel-reverb-2025-edition-bae825c0e9ce) -- Reverb architecture patterns
- [Laravel Reverb Official Docs](https://laravel.com/docs/12.x/reverb) -- Laravel 12 Reverb documentation
- [Spatie Permissions vs Laravel Policies and Gates](https://dev.to/cyber_aurora_/spatie-permissions-vs-laravel-policies-and-gates-handling-role-based-access-1bdn) -- RBAC architecture comparison
- [Implementing RBAC in Laravel 12](https://needlaravelsite.com/blog/implementing-role-based-access-control-rbac-in-laravel-12) -- Laravel 12 specific RBAC patterns
- [Amadeus: What Is A Banquet Event Order](https://www.amadeus-hospitality.com/insight/beo-banquet-event-order-template/) -- BEO domain knowledge
- [SiteMinder: What is BEO?](https://www.siteminder.com/r/banquet-event-order/) -- BEO structure and best practices
- [Clubessential: Banquet Management Software](https://www.clubessential.com/banquets/) -- Club-specific banquet management patterns
- [Smart Hotel Software: Banquets & Events](https://smarthotelsoftware.com/banquets-events) -- Banquet software module architecture
- [Restaurant Automatic KOT System](https://www.restauranttimes.com/blogs/technology/restaurant-automatic-kot-system/) -- KOT/KDS architecture
- [Hotel KOT: Kitchen Order Ticket](https://blog.hotelogix.com/importance-of-kot-in-hotel-industry/) -- KOT system integration patterns
- [Laravel Authorization Docs](https://laravel.com/docs/12.x/authorization) -- Gates and Policies reference
- [Educative: System Design of Calendar App with Conflict Handling](https://www.educative.io/courses/hacking-the-tpm-interview/system-design-designing-a-calendar-application) -- Conflict detection algorithms
