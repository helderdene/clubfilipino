# Domain Pitfalls

**Domain:** Enterprise Banquet & Events Management System (CF-BMS)
**Context:** 24-module system for Club Filipino heritage club, Philippine market, BIR VAT compliance
**Researched:** 2026-03-17

---

## Critical Pitfalls

Mistakes that cause rewrites, data loss, financial liability, or regulatory penalties.

---

### Pitfall 1: Double-Booking Race Conditions on Venue Reservations

**What goes wrong:** Two events coordinators simultaneously book the Grand Ballroom for the same date/time. Both see it as "available," both submit, both succeed. The club now has two contracts for one venue on the same date. This is the single most common and damaging bug in any booking system.

**Why it happens:** Developers check availability with a SELECT query, then INSERT the booking in a separate step. Between the check and the insert, another request slips through. Standard Eloquent `create()` calls without locking are not safe for concurrent booking scenarios.

**Consequences:** Double-booked events, broken client trust, potential legal liability from breached contracts, manual intervention required to resolve conflicts, reputation damage for a heritage club.

**Prevention:**
1. Use database-level UNIQUE constraints on `(venue_id, date, time_block)` combinations as the ultimate safety net -- the database rejects duplicates even if application logic fails.
2. Use `lockForUpdate()` within `DB::transaction()` when checking availability and creating bookings. This is Laravel's pessimistic locking, which prevents concurrent reads of the same rows.
3. Keep the transaction scope tight -- only the availability check and booking creation, no external API calls inside the transaction.
4. Use `DB::transaction(closure, $attempts)` with retry logic for deadlock handling.
5. For the 4 venues, contention is low enough that pessimistic locking is the right choice over queue-based serialization.

**Detection (warning signs):**
- No database-level unique constraint on venue + date + time
- Availability check and booking creation in separate database calls without a transaction
- No load testing with concurrent requests against the same venue/date
- Tests only use a single request at a time

**Phase:** Must be addressed in the core booking module (Phase 1 or 2). This is foundational -- every module that touches venue availability depends on this being correct.

**Confidence:** HIGH -- well-documented problem with established solutions in Laravel.

---

### Pitfall 2: BIR VAT Compliance and E-Invoicing Regulatory Failure

**What goes wrong:** The billing system generates invoices that do not meet BIR requirements, OR numbers are not sequential, VAT computation is incorrect, or the system is not prepared for the upcoming BIR Electronic Invoicing System (EIS) mandate. The club faces tax penalties, failed audits, and potential business license issues.

**Why it happens:** Developers treat invoicing as a simple "generate PDF" task without understanding Philippine tax law. BIR requirements are specific and non-negotiable: TIN format, branch codes, sequential OR numbering with no gaps, 12% VAT computation rules (VAT-inclusive vs VAT-exclusive pricing), and now the EIS mandate under RR 11-2025.

**Consequences:** BIR audit failures, tax penalties (up to treble of tax deficiency), potential business closure orders, inability to issue valid receipts, client inability to claim input tax credits.

**Prevention:**
1. Consult with a Philippine CPA or tax compliance specialist before designing the billing schema -- this is not optional.
2. Implement immutable, sequential OR numbering with no gaps. Use a database sequence or auto-increment with a dedicated `official_receipts` table that is append-only.
3. Store VAT computation details on every transaction: gross amount, VAT-exempt amount, VATable amount, VAT amount (12%), zero-rated amount. Do not compute VAT on the fly from a single total.
4. Design the invoice data model with the BIR EIS JSON schema in mind from day one. RR 11-2025 requires JSON-format transmission to BIR. Even though the Phase 1 deadline was extended to December 2026, the system should store all required fields now.
5. Implement separate document types: Sales Invoice (for goods/services), Official Receipt (for payment received), Credit/Debit Notes.
6. Never allow deletion of issued invoices -- only void/cancel with a linked credit note.
7. Keep a complete audit trail of all billing mutations.

**Detection (warning signs):**
- Invoice numbers are UUIDs or random strings instead of sequential integers
- VAT is stored as a single percentage applied to a lump sum
- No distinction between VAT-inclusive and VAT-exclusive pricing
- Invoices can be deleted from the database
- No consultation with Philippine tax professionals during design

**Phase:** Must be designed in the billing/invoicing module phase. The data model must be correct from the first migration -- retrofitting sequential OR numbering into a UUID-based system is a rewrite.

**Confidence:** HIGH -- BIR requirements are well-documented; EIS mandate confirmed via RR 11-2025 and RR 26-2025 (deadline extension).

---

### Pitfall 3: Tight Coupling Between 24 Modules Creates an Untestable Monolith

**What goes wrong:** With 24 modules (booking, BEO, menu, staff scheduling, asset tracking, vendor management, POS, kitchen, billing, CRM, loyalty, etc.), developers create direct dependencies between modules. The billing module imports the booking model directly. The kitchen module reads from the POS table directly. The loyalty module reaches into the billing module's internals. Within months, changing any module breaks three others.

**Why it happens:** It is faster to `use App\Models\Booking` in the billing controller than to define a service interface. Laravel's convenience (global model access, facades) makes tight coupling the path of least resistance. With 24 modules built incrementally, each new module "just reaches in" to existing ones.

**Consequences:** Cascading test failures, inability to modify one module without breaking others, progressively slower development velocity, eventual "big rewrite" pressure, inability to onboard new developers.

**Prevention:**
1. Define clear module boundaries from the start. Each domain (Booking, F&B, Finance, Communication, Client, Loyalty, Configuration) should have its own service layer.
2. Modules communicate through: (a) Laravel Events for notifications/side effects (e.g., `BookingConfirmed` event triggers BEO generation, billing creation, notification dispatch), (b) Service interfaces/contracts for synchronous queries (e.g., `BookingServiceInterface::getBookingTotal()`), (c) Never direct Eloquent model access across module boundaries.
3. Shared data (like a Booking ID referenced in billing) should use foreign keys at the database level but service methods at the application level.
4. Create a dependency map early: Booking is upstream of BEO, Billing, Staff Scheduling, Asset Reservation. F&B is upstream of Kitchen, POS. Billing is upstream of Cashiering, Reporting. Never allow downstream modules to write to upstream tables.
5. Use Laravel's service container to bind interfaces to implementations, making modules swappable and testable in isolation.

**Detection (warning signs):**
- A model in one module has `use` statements importing 5+ models from other modules
- No events defined between modules -- all communication is direct method calls
- Tests for one module require seeding data for 4+ other modules
- Changing a migration in one module breaks tests in unrelated modules

**Phase:** Must be established in the architecture/foundation phase (Phase 1) before any module is built. Retrofitting module boundaries into a coupled codebase is exponentially harder than designing them upfront.

**Confidence:** HIGH -- universal software engineering principle, with Laravel-specific guidance from modular architecture patterns.

---

### Pitfall 4: Philippines Data Privacy Act (RA 10173) Non-Compliance

**What goes wrong:** The system stores personal data (client names, addresses, phone numbers, email, payment details) and sensitive personal information (potentially member IDs, financial records) without proper consent mechanisms, data retention policies, or breach notification procedures. The club faces NPC (National Privacy Commission) penalties.

**Why it happens:** Developers focus on features and treat privacy as "we'll add a privacy policy page later." RA 10173 requires more than a page -- it requires systematic data handling practices baked into the application.

**Consequences:** Fines of PHP 500,000 to PHP 4,000,000, imprisonment of 1-6 years for responsible officers, NPC compliance orders that could shut down data processing, reputational damage.

**Prevention:**
1. Implement consent collection at every data entry point (inquiry form, client registration, booking). Store consent records with timestamps.
2. Build data retention policies into the schema: define how long each type of personal data is kept, implement soft-delete with scheduled hard-delete for expired data.
3. Implement data subject rights: access (export my data), correction, erasure (right to be forgotten), portability. These must be real features, not afterthoughts.
4. Encrypt sensitive personal information at rest (Laravel's `encrypted` cast).
5. Implement access logging: who accessed which client records, when, from where.
6. Design breach notification workflow: detect unauthorized access, notify NPC within 72 hours, notify affected data subjects.
7. Appoint a Data Protection Officer (organizational, not software, but the system should support DPO audit functions).

**Detection (warning signs):**
- No consent checkbox or record on client-facing forms
- Personal data stored in plain text without encryption consideration
- No data retention policy in the schema design
- No "export my data" or "delete my account" feature planned
- Audit log does not track who viewed client records

**Phase:** Foundation phase for the architecture (encrypted fields, consent model, audit logging), then reinforced in every module that handles personal data (CRM, Client Portal, Inquiry, Loyalty).

**Confidence:** HIGH -- RA 10173 requirements are clearly documented by the NPC.

---

### Pitfall 5: Cash Reconciliation Logic That Does Not Balance

**What goes wrong:** The cashiering module tracks payments received but does not properly reconcile against expected amounts per payment channel (cash, card, GCash, PayMongo online). End-of-day reports show mismatches that no one can trace. Accounting staff lose trust in the system and revert to manual spreadsheets.

**Why it happens:** Developers build payment recording as "save the amount and payment method" without understanding double-entry accounting principles. Each payment must be traceable from the point of sale through to the bank deposit, with every cent accounted for across channels.

**Consequences:** Accounting rejects the system, BIR audit failures (receipts do not match bank records), undetectable theft or errors, dual systems (software + spreadsheet) that negate the project's value.

**Prevention:**
1. Design a unified daily cash ledger with standardized event types: sale, refund, void, paid-out, cash drop, deposit. Every money movement is a ledger entry.
2. Separate the concerns: the POS creates transactions, the cashiering module records payments, the reconciliation module compares them. These are three distinct operations.
3. Implement per-shift cashier sessions: opening float, transactions during shift, closing count. The system computes expected cash and the cashier enters actual cash. Variance is flagged and requires supervisor approval.
4. For each payment channel, track: expected amount (from POS transactions), actual amount (from cashier input or payment gateway webhook), and the variance.
5. Make reconciliation reports immutable once approved -- no retroactive edits without a correction entry and audit trail.
6. Use decimal(10,2) or equivalent for all monetary values. Never use floats.

**Detection (warning signs):**
- Money amounts stored as floats or integers (centavos without proper handling)
- No concept of "cashier shift" or "session" in the data model
- Payment recording is just a `payment_method` string column on the order
- No daily reconciliation report feature planned
- Refunds and voids are handled by deleting the original transaction

**Phase:** Must be designed when building the POS and billing modules. The ledger pattern must be established before transactions are recorded, as migrating from a non-ledger to a ledger pattern requires re-processing all historical transactions.

**Confidence:** HIGH -- standard accounting/POS design requirement.

---

## Moderate Pitfalls

---

### Pitfall 6: BEO Version Control and Approval State Machine Errors

**What goes wrong:** The BEO (Banquet Event Order) goes through multiple revisions as the client changes requirements. The system overwrites the previous version, losing the audit trail. Or worse, the kitchen receives version 2 while the client approved version 3, and the wrong menu is prepared.

**Prevention:**
1. Store BEOs as versioned, immutable documents. Each revision creates a new version record, never overwrites the existing one.
2. Implement a state machine for BEO status: Draft -> Pending Approval -> Client Approved -> Distributed -> Executed. Use a library like `spatie/laravel-model-states` or a custom state pattern.
3. Only the "Client Approved" version can be distributed to departments. The system must block distribution of unapproved versions.
4. Track which version each department received and when. If a new version is approved after distribution, force re-distribution with change highlighting.
5. Client portal must show the specific version they are approving with a digital signature/confirmation mechanism.

**Detection (warning signs):**
- BEO is a single row that gets updated in place
- No `version` column or versioned document table
- Status is a free-text string instead of an enum with valid transitions
- No mechanism to show the client what changed between versions

**Phase:** BEO module phase. Must be designed correctly from the first migration.

**Confidence:** HIGH -- BEO versioning is a known requirement in hospitality software.

---

### Pitfall 7: POS-to-Kitchen (KOT) Real-Time Sync Failures

**What goes wrong:** The POS creates a Kitchen Order Ticket, but the kitchen display does not update. Orders are lost, delayed, or duplicated. During peak banquet service (200+ guests), a 5-second delay cascades into chaos.

**Prevention:**
1. Use Laravel Reverb (WebSocket) for real-time KOT delivery to kitchen displays, but always persist the KOT to the database FIRST, then broadcast. The database is the source of truth, not the WebSocket.
2. Implement a kitchen display that polls the database as a fallback if the WebSocket connection drops. The display should show a "connection lost" indicator and auto-recover.
3. Design KOTs as append-only with status transitions: New -> In Progress -> Ready -> Served. Never delete a KOT.
4. Include a KOT acknowledgment mechanism: the kitchen must tap/click to acknowledge receipt. Unacknowledged KOTs after N seconds trigger an alert.
5. Handle the "modification after send" case: if a POS operator modifies an order after the KOT was sent, the kitchen display must show the modification prominently (highlighted, with audio alert).
6. Test under load: simulate 50 concurrent POS terminals sending KOTs to verify Reverb handles the throughput.

**Detection (warning signs):**
- KOT delivery relies solely on WebSocket without database persistence
- No fallback mechanism if WebSocket connection drops
- No acknowledgment flow from kitchen to POS
- KOTs can be deleted or overwritten
- No load testing plan for concurrent POS operations

**Phase:** POS and Kitchen Management module phase. Reverb infrastructure should be established in the foundation phase.

**Confidence:** MEDIUM -- Laravel Reverb is relatively new; specific performance characteristics at scale need validation during implementation.

---

### Pitfall 8: Loyalty Program Over-Engineering and Points Liability

**What goes wrong:** The five-tier loyalty program (Bronze/Silver/Gold/Platinum/Diamond) is built with complex point-earning rules, expiration logic, and tier qualification criteria that are either too rigid to adjust or accumulate as a financial liability on the club's books.

**Prevention:**
1. Store all loyalty rules (points per peso spent, tier thresholds, expiration periods) as configuration, not hard-coded logic. The club WILL change these rules.
2. Implement points as a ledger (earn, redeem, expire, adjust, void) -- never as a single running balance. The balance is computed from the ledger. This makes auditing possible and prevents "where did my points go?" disputes.
3. Set expiration policies from day one. Unredeemed points are a financial liability. Philippine accounting standards may require recognizing this liability.
4. Keep the earning rules simple at launch: 1 point per PHP 100 spent, with tier multipliers. Complexity can be added later once the program has real users.
5. Build tier qualification as a periodic computation (monthly/quarterly batch job) rather than real-time recalculation on every transaction.
6. Make redemption values configurable: 100 points = PHP X discount. If this is hard-coded, the first business rule change requires a code deployment.

**Detection (warning signs):**
- Points balance is a single integer column on the member model
- Earning rules are hard-coded in the transaction processing logic
- No expiration mechanism planned
- No reporting on outstanding points liability
- Tier thresholds are constants in code rather than database configuration

**Phase:** Loyalty module phase. But the points ledger pattern should be informed by the billing ledger pattern established in the earlier cashiering phase.

**Confidence:** MEDIUM -- loyalty program design is well-understood, but the specific tier structure for Club Filipino needs validation against actual member usage patterns.

---

### Pitfall 9: Immutable Audit Log That Is Not Actually Immutable

**What goes wrong:** The project requires an "immutable audit log for all system actions," but developers implement it as a regular Eloquent model with `created_at` and `updated_at`, soft deletes, and no protection against direct database updates. An admin or attacker modifies audit records, destroying the evidence trail.

**Prevention:**
1. Use a separate, append-only database table (or even a separate database) for audit logs. Remove UPDATE and DELETE permissions from the application's database user on the audit table.
2. Do not use Eloquent's `SoftDeletes` or `$timestamps` (specifically `updated_at`) on the audit model. Override the model to be insert-only.
3. Include a hash chain: each audit entry includes a hash of the previous entry, making tampering detectable (the chain breaks).
4. Log the actor (user ID, IP, user agent), the action, the target (model type and ID), the before/after state (JSON diff), and the timestamp.
5. Consider using Laravel's database-level triggers or a package like `spatie/laravel-activitylog` as a starting point, but verify it meets immutability requirements.
6. Implement log rotation/archival, not deletion. Old logs move to cold storage, never get purged.

**Detection (warning signs):**
- Audit log model has `updated_at` or `SoftDeletes`
- The application database user has UPDATE/DELETE privileges on the audit table
- No hash chain or integrity verification mechanism
- Audit records can be queried and modified through the admin panel
- No log archival strategy

**Phase:** Foundation phase. The audit logging infrastructure must be in place before any module is built, as every module writes to it.

**Confidence:** HIGH -- immutable logging is a well-understood security requirement.

---

### Pitfall 10: Payment Gateway Webhook Handling Without Idempotency

**What goes wrong:** PayMongo sends a webhook for a successful payment. The system creates a payment record. PayMongo retries the webhook (network timeout, etc.). The system creates a duplicate payment record. The client is "charged twice" in the system, reconciliation breaks, or refunds are issued incorrectly.

**Prevention:**
1. Store the PayMongo event ID (or payment intent ID) and enforce a unique constraint. If a webhook arrives with a duplicate event ID, return 200 OK but do not process it again.
2. Process webhooks inside a database transaction with a `firstOrCreate` pattern on the external payment reference.
3. Verify the webhook signature using PayMongo's `Paymongo-Signature` header before processing.
4. Do not update order status directly from the webhook handler. Instead, dispatch a queued job that processes the payment event. This keeps webhook response times fast (under 5 seconds) and handles retries gracefully.
5. Implement a reconciliation check: periodically query PayMongo's API to verify payment statuses match local records.
6. Since PayMongo is stubbed initially, design the integration layer with an interface so the stub can be swapped for the real implementation without changing business logic.

**Detection (warning signs):**
- No unique constraint on external payment reference ID
- Webhook handler directly mutates order/billing state without idempotency check
- No webhook signature verification
- Webhook handler does synchronous processing instead of dispatching a job
- No reconciliation mechanism between local records and payment gateway

**Phase:** Payment integration module phase. But the interface/stub pattern should be established in the foundation phase when external APIs are defined.

**Confidence:** MEDIUM -- PayMongo-specific behavior verified from their docs; webhook retry policies need confirmation during implementation.

---

### Pitfall 11: Staff Scheduling Conflicts and Labor Law Violations

**What goes wrong:** The staff scheduling module allows assigning the same staff member to overlapping events, or schedules staff beyond DOLE labor standards (overtime limits, rest day requirements). The club faces labor complaints or, more likely, overworked staff and event execution failures.

**Prevention:**
1. Implement conflict detection at the database level: a staff member cannot have two active assignments with overlapping `(start_datetime, end_datetime)` ranges. Use PostgreSQL's range types or application-level checks with `lockForUpdate()`.
2. Since the constraint mentions MySQL 8.0 specifically, implement overlap detection with: `WHERE staff_id = ? AND start_time < ? AND end_time > ?` within a transaction.
3. Build labor rule validation: maximum hours per day (8 regular + 4 overtime per DOLE), mandatory rest periods, overtime rate computation (125% regular OT, 130% rest day, etc.).
4. Surface scheduling conflicts visually in the calendar UI -- show a warning when an assignment would create a conflict or overtime violation.
5. Track actual hours worked (check-in/check-out) vs. scheduled hours for payroll accuracy.

**Detection (warning signs):**
- No overlap check on staff assignment creation
- Labor rules (max hours, overtime rates) not defined in the data model
- Staff can be assigned to two events at the same time without any warning
- No distinction between scheduled hours and actual hours worked

**Phase:** Staff scheduling module phase.

**Confidence:** MEDIUM -- DOLE labor standards are well-documented, but specific overtime computation rules for the banquet/hospitality context should be validated with HR/legal.

---

## Minor Pitfalls

---

### Pitfall 12: Menu/Package Pricing That Cannot Handle Real-World Complexity

**What goes wrong:** The menu and package system (Silver/Gold/Diamond tiers) is designed with a simple `price` column, but real-world banquet pricing involves per-head pricing, minimum guest counts, price tiers based on guest count ranges, seasonal adjustments, member discounts that stack or do not stack with package discounts, and custom add-ons with their own pricing rules.

**Prevention:**
1. Design pricing as a composable structure: base package price (per head) + add-on items + venue surcharges + service charges - discounts = total. Each component is a separate line item, not a computed total.
2. Support guest count tiers: 100-150 guests at PHP X/head, 151-200 at PHP Y/head.
3. Implement a discount precedence/stacking policy in configuration: member discount applies first, then volume discount, and they do/do not stack. This MUST be configurable.
4. Store historical pricing: when a booking is created, snapshot the prices at that time. Do not use current prices to compute past bookings.

**Detection (warning signs):**
- Package has a single `price` column
- No per-head pricing model
- Discounts are ad-hoc percentage columns on the booking
- No price snapshotting at booking time

**Phase:** Menu/Package module phase, but the pricing architecture must be designed during the billing/invoicing phase to ensure consistency.

**Confidence:** MEDIUM -- specific pricing rules need validation with Club Filipino's actual rate card.

---

### Pitfall 13: File/Document Generation That Blocks the Request

**What goes wrong:** BEO PDFs, invoices, contracts, and reports are generated synchronously during HTTP requests. A complex BEO with 20 pages takes 8 seconds to generate. The user stares at a loading spinner. Multiply by 50 concurrent admin users and the server is overwhelmed.

**Prevention:**
1. Generate all documents asynchronously via queued jobs (Laravel Horizon). Return a "generating..." status to the user and notify them (via Reverb broadcast) when the document is ready.
2. Cache generated documents and regenerate only when source data changes. Use a `document_hash` to detect when regeneration is needed.
3. For frequently accessed documents (like the current BEO version), pre-generate on save/approval rather than on-demand.
4. Use streaming for large exports (Excel/CSV) rather than building the entire file in memory.
5. Store generated files in S3-compatible storage, not local disk.

**Detection (warning signs):**
- PDF generation happens in a controller action
- No queue job for document generation
- Reports that take > 2 seconds are generated synchronously
- Large Excel exports are built entirely in memory before download

**Phase:** Relevant to every module that generates documents. Establish the async document generation pattern in the foundation phase.

**Confidence:** HIGH -- standard Laravel performance pattern.

---

### Pitfall 14: Notification Overload and Semaphore SMS Rate Limiting

**What goes wrong:** The system sends SMS notifications for everything (booking confirmation, BEO approval, payment received, reminder, follow-up). Semaphore's API rate limit of 30 requests per minute is hit during a busy day. Notifications are dropped silently. Critical notifications (like payment confirmations) are lost in the queue alongside low-priority ones.

**Prevention:**
1. Implement notification priority levels: Critical (payment confirmation, booking confirmation), Normal (BEO ready for review), Low (marketing follow-ups, loyalty updates).
2. Use Semaphore's priority queue option for critical messages (costs more but bypasses the regular queue).
3. Batch SMS sends using Semaphore's multi-recipient feature (up to 1,000 numbers per request) for bulk notifications.
4. Implement Laravel's notification rate limiting at the application level to prevent bursts.
5. Queue all notifications through Laravel Horizon with separate queues for SMS vs. email. Prioritize the SMS queue to avoid rate limit exhaustion.
6. Log all notification delivery attempts and failures. Build a notification delivery dashboard for operations staff.
7. Since Semaphore is stubbed initially, define the notification interface early so switching to the real API is seamless.

**Detection (warning signs):**
- All notifications sent synchronously
- No priority distinction between notification types
- No rate limiting or batching strategy for SMS
- Notification failures are silently swallowed
- No delivery status tracking

**Phase:** Communication/notification module phase. But the notification infrastructure (queues, interfaces) should be established in the foundation phase.

**Confidence:** MEDIUM -- Semaphore rate limits confirmed from their docs; actual throughput needs depend on Club Filipino's event volume.

---

### Pitfall 15: Real-Time Dashboard WebSocket Over-Broadcasting

**What goes wrong:** The real-time dashboard broadcasts every database change to every connected admin user via Laravel Reverb. With 50 concurrent admin users and frequent POS transactions during a large banquet, the WebSocket server is overwhelmed with thousands of messages per minute. Dashboard becomes laggy or unresponsive.

**Prevention:**
1. Use channels/rooms to segment broadcasts: dashboard updates, POS updates, kitchen updates, booking updates. Users subscribe only to what they need based on their role.
2. Throttle broadcasts: instead of broadcasting every POS transaction, aggregate and broadcast summary updates every 5-10 seconds.
3. Use deferred props and polling (Inertia v2 features) for data that does not need sub-second updates. Not everything needs WebSocket -- KPIs can poll every 30 seconds.
4. Implement presence channels only where necessary (e.g., who is viewing the booking calendar) -- they are more expensive than regular channels.
5. Monitor Reverb connection counts and message throughput in production. Set up alerts for degradation.

**Detection (warning signs):**
- Every model event broadcasts to a single "dashboard" channel
- No throttling or debouncing of broadcast events
- All dashboard data comes via WebSocket instead of a mix of polling and push
- No monitoring plan for Reverb in production

**Phase:** Dashboard and real-time features phase. Reverb infrastructure in the foundation phase.

**Confidence:** MEDIUM -- Laravel Reverb is new and performance characteristics at scale should be validated with load testing.

---

### Pitfall 16: Multi-Role RBAC That Becomes an Authorization Nightmare

**What goes wrong:** The 6 roles (Super Admin, Events Coordinator, F&B Manager, Accounting Staff, Staff, Client) seem simple, but real-world authorization is more granular. An Events Coordinator can view billing but not edit it. The F&B Manager can approve POS voids but not regular invoices. Hard-coding role checks throughout the codebase (`if ($user->role === 'admin')`) creates an unmaintainable authorization spaghetti.

**Prevention:**
1. Use Laravel's Policies and Gates, not role string checks. Define abilities (permissions), assign abilities to roles, check abilities in code: `$this->authorize('approve', $beo)`.
2. Store permissions in the database (consider `spatie/laravel-permission`), not in code. This lets the Super Admin configure what each role can do without a code deployment.
3. Define permissions at the action level, not the page level: `bookings.create`, `bookings.view`, `bookings.approve`, `beo.distribute`, `billing.void`, etc.
4. Implement 2FA enforcement as a middleware check for admin and accounting roles, as specified in requirements.
5. Test authorization for every endpoint, for every role. This is where Pest datasets shine -- parametric tests across roles.

**Detection (warning signs):**
- Role checks are string comparisons in controllers: `if ($user->role === 'coordinator')`
- No Laravel Policies defined
- Permissions are hard-coded, not configurable
- 2FA is an afterthought, not integrated into the auth flow
- No authorization tests

**Phase:** Foundation/auth phase. Must be established before any module implements authorization checks.

**Confidence:** HIGH -- standard Laravel authorization patterns, well-documented.

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Foundation / Architecture | Pitfall 3 (Module coupling), Pitfall 9 (Audit log), Pitfall 16 (RBAC) | Establish module boundaries, audit infrastructure, and permission system before building any features |
| Booking / Calendar | Pitfall 1 (Double-booking race conditions) | Database constraints + pessimistic locking from day one; load test with concurrent requests |
| BEO Management | Pitfall 6 (Version control) | Versioned immutable documents with state machine; never overwrite |
| Menu / Packages | Pitfall 12 (Pricing complexity) | Composable pricing with line items, price snapshots at booking time |
| Billing / Invoicing | Pitfall 2 (BIR compliance), Pitfall 5 (Cash reconciliation) | Consult CPA, sequential OR numbering, ledger-based accounting, EIS-ready data model |
| POS / Kitchen | Pitfall 7 (KOT sync), Pitfall 15 (WebSocket overload) | Database-first + WebSocket broadcast, acknowledgment flow, throttled dashboards |
| Payment Integration | Pitfall 10 (Webhook idempotency) | Unique constraint on external IDs, queued processing, signature verification |
| Staff Scheduling | Pitfall 11 (Conflicts and labor law) | Overlap detection in transactions, DOLE rule validation |
| Loyalty Program | Pitfall 8 (Over-engineering, points liability) | Ledger pattern, configurable rules, start simple |
| Notifications | Pitfall 14 (SMS rate limiting) | Priority levels, batching, async queues, Semaphore rate limit awareness |
| Client Portal / CRM | Pitfall 4 (Data Privacy Act) | Consent mechanisms, data subject rights, encryption, breach notification workflow |
| Document Generation | Pitfall 13 (Sync generation blocks) | Async via Horizon, pre-generate on save, stream large exports |
| Real-Time Dashboard | Pitfall 15 (Over-broadcasting) | Channel segmentation, throttled broadcasts, mix polling + push |

---

## Regulatory Compliance Checklist (Philippine Context)

This project has three distinct regulatory dimensions that many enterprise event systems overlook:

| Regulation | Requirement | System Impact |
|------------|-------------|---------------|
| **BIR VAT (NIRC as amended)** | 12% VAT, sequential OR numbering, proper invoice format | Billing schema, document generation, OR numbering system |
| **BIR EIS (RR 11-2025, deadline extended to Dec 2026)** | JSON-format e-invoice transmission to BIR | Invoice data model must include all EIS-required fields from day one |
| **Data Privacy Act (RA 10173)** | Consent, data subject rights, breach notification, DPO | Client data handling, CRM, portal, consent tracking, audit logging |
| **DOLE Labor Standards** | Overtime limits, rest day requirements, premium pay rates | Staff scheduling, labor cost computation |

---

## Sources

- [HackerNoon: How to Solve Race Conditions in a Booking System](https://hackernoon.com/how-to-solve-race-conditions-in-a-booking-system)
- [ITNext: Solving Double Booking at Scale](https://itnext.io/solving-double-booking-at-scale-system-design-patterns-from-top-tech-companies-4c5a3311d8ea)
- [Laravel News: Managing Data Races with Pessimistic Locking](https://laravel-news.com/managing-data-races-with-pessimistic-locking-in-laravel)
- [RTC Suite: BIR e-Invoicing Philippines (EIS) by 2026](https://rtcsuite.com/bir-e-invoicing-philippines-eis-by-2026-a-comprehensive-guide-to-scope-stages-and-technical-compliance/)
- [Flick Network: E-Invoicing Philippines RR 11-2025](https://www.flick.network/en-ph/e-invoicing-philippines)
- [BIR: Revenue Regulations No. 026-2025 (EIS deadline extension)](https://bir-cdn.bir.gov.ph/BIR/pdf/RR%20No.%2026-2025.pdf)
- [National Privacy Commission: Data Privacy Act of 2012](https://privacy.gov.ph/data-privacy-act/)
- [Securiti.ai: Philippines DPA Overview](https://securiti.ai/what-is-philippines-dpa/)
- [Event Temple: BEO Venue Management Guide](https://www.eventtemple.com/blog/banquet-event-order-beo-venue-management-guide)
- [Semaphore: API Documentation](https://semaphore.co/docs)
- [PayMongo: Webhooks Documentation](https://developers.paymongo.com/docs/webhooks)
- [Ably: Scaling WebSockets for High-Concurrency Systems](https://ably.com/topic/the-challenge-of-scaling-websockets)
- [Sevalla: Building Modular Systems in Laravel](https://sevalla.com/blog/building-modular-systems-laravel/)
- [Loyallyst: Loyalty Program Mistakes 2025](https://www.loyallyst.com/en/blog/loyalty-program-mistakes-2025)
- [Antavo: Problems with Loyalty Programs](https://antavo.com/blog/problems-with-loyalty-programs/)
- [NetSuite: Cash Reconciliation](https://www.netsuite.com/portal/resource/articles/accounting/cash-reconciliation.shtml)
- [HubiFi: Immutable Audit Trails Guide](https://www.hubifi.com/blog/immutable-audit-log-basics)
- [Paytronix: Recipe Management Software Challenges](https://www.paytronix.com/blog/recipe-management-software)
