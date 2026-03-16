# Technology Stack

**Project:** Club Filipino Banquet Management System (CF-BMS)
**Researched:** 2026-03-17
**Overall Confidence:** HIGH

## Recommended Stack

The stack is anchored by the constraints already established in PROJECT.md: Laravel 12, Vue 3, Inertia v2, MySQL 8.0, Laravel Reverb, and Redis. This document covers the supporting packages and tools that complete the ecosystem for a 24-module banquet management platform with POS, billing, real-time dashboards, and client portal.

---

### Core Framework (Already Decided)

| Technology | Version | Purpose | Confidence |
|---|---|---|---|
| Laravel Framework | ^12.0 | Backend framework, routing, ORM, queues, events | HIGH -- already installed |
| Vue.js | ^3.5 | Frontend SPA framework | HIGH -- already installed |
| Inertia.js (Vue 3 adapter) | ^2.3 | SPA bridge eliminating separate API layer | HIGH -- already installed |
| MySQL | 8.0 | Primary relational database | HIGH -- per project constraints |
| Redis | latest stable | Queue backend, cache, Reverb pub/sub, session store | HIGH -- per project constraints |
| Tailwind CSS | ^4.1 | Utility-first CSS framework | HIGH -- already installed |
| Vite | ^7.0 | Frontend build tool | HIGH -- already installed |
| TypeScript | ^5.2 | Type-safe frontend development | HIGH -- already installed |

---

### Authentication & Authorization

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| Laravel Sanctum | ^4.0 (ships with Laravel 12) | Session-based SPA authentication + API tokens for client portal | First-party. For Inertia SPAs, Sanctum uses cookie-based session auth (no tokens needed for admin). API tokens only needed for potential mobile/external integrations. Already the Laravel default. | HIGH |
| Laravel Fortify | ^1.31 | Backend auth scaffolding (login, registration, 2FA, password reset, email verification) | First-party. Provides headless auth controllers. The Laravel 12 starter kits use Fortify for 2FA via TOTP -- exactly what the project needs for admin/accounting roles. | HIGH |
| spatie/laravel-permission | ^7.2 | Database-driven RBAC (roles & permissions) | Industry standard for Laravel RBAC. v7 is built for Laravel 12 + PHP 8.4+. Supports 6 roles (Super Admin, Events Coordinator, F&B Manager, Accounting Staff, Staff, Client) with granular permissions per module. 140M+ downloads. | HIGH |

**Why not** build custom RBAC: The project has 6 roles across 24 modules. Spatie handles role/permission assignment, middleware, Blade/Gate integration, and caching out of the box. Custom RBAC is weeks of work for no advantage.

**Why not** laravel/workos: Currently installed in composer.json but is a social/SSO auth provider. Club Filipino needs traditional email/password auth with 2FA. Remove `laravel/workos` and replace with `laravel/fortify`.

---

### Real-Time & WebSockets

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| Laravel Reverb | ^1.8 | WebSocket server for real-time events | First-party. Needed for real-time dashboard KPIs, POS order sync, booking conflict alerts, and live notifications. Scales horizontally via Redis pub/sub. | HIGH |
| Laravel Echo | ^2.3 | JavaScript WebSocket client | First-party JS library for subscribing to Reverb channels and listening to broadcast events. | HIGH |
| @laravel/echo-vue | ^2.3 | Vue 3 composables for Echo | Official Laravel package. Provides `useEcho`, `useConnectionStatus` composables with automatic cleanup and TypeScript support. Eliminates manual lifecycle management. | HIGH |

---

### Queue & Background Jobs

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| Laravel Horizon | ^5.45 | Redis queue dashboard & worker management | First-party. Provides dashboard for monitoring job throughput, failures, and runtime. Code-driven worker configuration with auto-scaling. Essential for a system with queued PDFs, emails, SMS, and Excel exports. | HIGH |

---

### File & Media Management

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| spatie/laravel-medialibrary | ^11.21 | File uploads associated with Eloquent models | Handles venue gallery images, BEO documents, contract uploads, and client-uploaded files. Supports collections (galleries, documents, avatars), responsive image generation, S3-compatible storage. 32M+ downloads. | HIGH |

**Why not** direct S3 uploads only: Media Library adds model association, automatic image conversions (thumbnails for gallery), collection management, and responsive images. Direct S3 is better for very large files (video), but CF-BMS deals primarily with images and PDFs.

---

### Document Generation

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| barryvdh/laravel-dompdf | ^3.1 | PDF generation for BEOs, invoices, receipts, reports | Pure PHP -- no Chrome/Node dependency. Sufficient for structured documents like invoices, BEOs, and official receipts that use table-based layouts. 80M+ downloads. BIR-compliant invoice templates are table-heavy, not CSS-grid-heavy. | HIGH |
| maatwebsite/excel | ^3.1 | Excel/CSV export and import | The standard for Laravel Excel operations. Supports queued exports (critical for large reports), chunked imports, and Eloquent collection exports. 148M+ downloads. Use for reports, financial exports, and data import. | HIGH |

**Why not** spatie/laravel-pdf (Browsershot): Requires headless Chrome on the server. For BEOs and invoices that use simple table/grid layouts, DomPDF is simpler to deploy and maintain. If advanced CSS rendering is later needed for marketing PDFs, spatie/laravel-pdf can be added as a secondary driver.

---

### Financial & Money Handling

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| brick/money | ^0.12 | Money value objects with precise arithmetic | Prevents floating-point errors in billing, VAT calculations (12%), package pricing, POS transactions, and cash reconciliation. Immutable value objects. Handles PHP currency (Philippine Peso). | HIGH |
| finller/laravel-money | ^4.0 | Laravel integration for brick/money (Eloquent casts, validation, parsing) | Bridges brick/money into Laravel with MoneyCast for Eloquent attributes, MoneyParser for request input, and ValidMoney validation rule. Eliminates boilerplate for storing/retrieving money values from MySQL. | MEDIUM |

**Database storage pattern:** Store amounts as integers in minor units (centavos) in MySQL `BIGINT` columns. Cast to `Money` objects via finller/laravel-money. Display formatted as Philippine Peso (PHP 1,234.56).

**Why not** store as DECIMAL: Integer centavo storage eliminates any floating-point ambiguity. brick/money handles the conversion. This is the standard pattern for financial applications.

---

### Audit & Activity Logging

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| spatie/laravel-activitylog | ^4.12 | Immutable audit log for all system actions | Project requires "Immutable audit log for all system actions." This package automatically logs model events (created, updated, deleted) with before/after diffs, stores custom metadata (IP, user agent), and provides a query API for the audit log UI. | HIGH |

**Implementation note:** Configure the `LogsActivity` trait on all critical models (Booking, Invoice, Payment, BEO, etc.). Store in a separate `activity_log` table. For immutability, add a database trigger or policy that prevents UPDATE/DELETE on the activity_log table.

---

### Notifications

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| Laravel Notifications (built-in) | ships with Laravel 12 | Multi-channel notification dispatch (database, mail, broadcast) | First-party. Provides unified API for sending via database (in-app), mail, broadcast (Reverb), and custom channels. Supports queuing. | HIGH |
| humans/laravel-semaphore | ^2.0 | SMS notifications via Semaphore (Philippines) | Laravel Notification channel driver for Semaphore SMS. Integrates with Laravel's notification system so SMS is sent via `$user->notify()`. Semaphore is the specified SMS provider. | MEDIUM |
| AWS SES | via Laravel mail config | Transactional email delivery | Laravel's built-in mail supports SES natively. Configure in `config/mail.php`. No additional package needed. | HIGH |

---

### Calendar & Scheduling UI

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| @fullcalendar/vue3 | ^6.1 | Interactive event calendar with drag-and-drop | Industry standard calendar component. Supports day/week/month views, color-coded events (per venue/event type), drag-and-drop rescheduling, and resource timeline view (4 venues as resources). 130K+ weekly downloads. | HIGH |
| @fullcalendar/core | ^6.1 | FullCalendar engine | Required peer dependency | HIGH |
| @fullcalendar/daygrid | ^6.1 | Month/day grid views | Monthly overview of bookings | HIGH |
| @fullcalendar/timegrid | ^6.1 | Week/day time-slot views | Daily scheduling with time blocks | HIGH |
| @fullcalendar/interaction | ^6.1 | Click, drag, and resize events | Drag-and-drop booking management | HIGH |
| @fullcalendar/resource | ^6.1 | Resource/venue columns | Display 4 venues as resource columns (Grand Ballroom, Garden Terrace, Manila Room, Board Room) | HIGH |

---

### Charts & Data Visualization

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| vue-chartjs | ^5.3 | Vue 3 wrapper for Chart.js | Provides reactive chart components for the dashboard KPIs: revenue trends, venue utilization rates, booking pipeline, food cost analysis. Component-based API fits Vue 3. | HIGH |
| chart.js | ^4.4 | Charting engine | Peer dependency for vue-chartjs. Lightweight, flexible, supports bar/line/pie/doughnut charts needed for analytics. | HIGH |

---

### Form Handling & Validation (Frontend)

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| @inertiajs/vue3 `useForm` | ^2.3 (already installed) | Form state management and submission | Built into Inertia. Handles form data, processing state, error display, and server-side validation error mapping. Use for all standard forms. | HIGH |
| vee-validate | ^4.15 | Complex multi-step form validation (booking wizard) | The booking wizard is a multi-step form with venue selection, date/time, menu packages, add-ons, and client details. VeeValidate provides step-level validation, schema-based rules (with Zod), and composition API support. | HIGH |
| @vee-validate/zod | ^4.15 | Zod schema adapter for VeeValidate | Connects Zod schemas to VeeValidate's `useForm`. Provides TypeScript type inference from validation schemas -- schemas defined once, types inferred automatically. | HIGH |
| zod | ^3.23 | Schema validation library | TypeScript-first validation. Define booking schemas, menu selection rules, payment validation once -- get both runtime validation and TypeScript types. Use Zod v3 stable, not v4 beta. | HIGH |

**Why not** just Inertia `useForm` for everything: Inertia's useForm is perfect for simple CRUD forms. The booking wizard (5+ steps, conditional fields, cross-step validation, draft saving) needs VeeValidate's step-level validation and schema composition.

**Multi-step wizard approach:** Build the wizard as a custom Vue component using VeeValidate's composition API. Do NOT use a third-party wizard library -- they are low-quality, poorly maintained, and add unnecessary dependencies. A step indicator + conditional rendering is trivial to build with Vue 3.

---

### UI Component Foundation

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| reka-ui | ^2.6 (already installed) | Headless, accessible UI primitives | Already in the project. Formerly Radix Vue. Provides unstyled Dialog, Dropdown, Tabs, Accordion, Select, etc. WAI-ARIA compliant with keyboard navigation. Perfect for the custom design system (heritage navy + artisan gold). | HIGH |
| class-variance-authority | ^0.7 (already installed) | Variant-based component styling | Already installed. Create consistent component variants (button sizes, card styles) that map to the design system tokens. | HIGH |
| clsx + tailwind-merge | already installed | Conditional class merging | Already installed. Utility for merging Tailwind classes without conflicts. | HIGH |
| lucide-vue-next | ^0.468 (already installed) | Icon library | Already installed. However, PROJECT.md specifies custom inline SVG icons (stroke-only). Use Lucide as fallback for non-custom icons only; primary icons should be custom SVGs per the design system. | HIGH |

---

### Data Tables

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| @tanstack/vue-table | ^8.20 | Headless data table with server-side pagination, sorting, filtering | Needed for booking lists, client CRM, invoice tables, audit logs, staff schedules. Headless design works with the custom design system. Supports manual (server-side) pagination, sorting, and filtering -- essential for large datasets. | HIGH |

**Why not** a pre-styled table component: The design system requires pixel-accurate custom styling. A headless table provides the logic (pagination state, sort direction, column visibility) while the project controls all markup and styling.

---

### Utilities (Frontend)

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| @vueuse/core | ^12.8 (already installed) | Vue 3 composable utilities | Already installed. Use `useLocalStorage` (draft booking persistence), `useDebounceFn` (search), `useInfiniteScroll` (audit log), `useMediaQuery` (responsive breakpoints), `useNow` (POS clock). | HIGH |
| date-fns | ^4.1 | Date manipulation and formatting | Lightweight date library. Format event dates, compute duration between start/end times, handle timezone conversions for booking display. Tree-shakeable -- only import what you use. | HIGH |

**Why not** moment.js: Deprecated in favor of modern alternatives. date-fns is tree-shakeable, immutable, and TypeScript-native.

**Why not** luxon: Heavier than date-fns. The project does not need timezone database support (single Philippine location, PHT only).

---

### Payment Integration

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| paymongo/paymongo-php | ^2.0 | Official PayMongo PHP SDK | Use the official SDK rather than community wrappers. PayMongo is the specified payment gateway. Supports GCash, Maya, GrabPay, Card, and bank transfers -- all relevant for Philippines. Stub initially per project constraints. | MEDIUM |

**Why not** luigel/laravel-paymongo or kirame/laravel-paymongo: Community wrappers add a dependency layer over the official SDK. The official SDK is well-documented and maintained by PayMongo. Build a thin service class wrapping the SDK instead.

**Implementation note:** Create a `PaymentGateway` interface with a `PayMongoGateway` implementation. Start with a `FakeGateway` for development (per project constraint: "API keys not yet available; build integration layer with mock responses").

---

### Development & Testing

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| pestphp/pest | ^4.4 (already installed) | Testing framework | Already installed. Use for all feature and unit tests. | HIGH |
| pestphp/pest-plugin-laravel | ^4.1 (already installed) | Laravel-specific Pest helpers | Already installed. | HIGH |
| Laravel Pint | ^1.24 (already installed) | PHP code formatter | Already installed. Run `vendor/bin/pint --dirty` after changes. | HIGH |
| ESLint + Prettier | already installed | JS/TS/Vue linting and formatting | Already configured in package.json. | HIGH |
| vue-tsc | ^2.2 (already installed) | TypeScript checking for Vue SFC | Already installed. Run `npm run types:check`. | HIGH |
| Laravel Wayfinder | ^0.1.9 (already installed) | TypeScript route generation | Already installed. Generates typed route functions from Laravel routes. Import from `@/actions/` and `@/routes/`. | HIGH |
| Laravel Sail | ^1.41 (already installed) | Docker dev environment | Already installed. Use for consistent dev environments. | HIGH |
| Laravel Pail | ^1.2 (already installed) | Real-time log viewer | Already installed. Use during development. | HIGH |

---

### Infrastructure & Deployment

| Technology | Version | Purpose | Why | Confidence |
|---|---|---|---|---|
| Laravel Herd | latest | Local development server | Per project constraints -- already serving the app. | HIGH |
| Supervisor | system package | Process management for Horizon + Reverb in production | Standard for keeping Horizon and Reverb running. Configure two supervisor programs: one for `php artisan horizon` and one for `php artisan reverb:start`. | HIGH |
| Laravel Storage + S3-compatible | built-in | File storage abstraction | Per project constraints. Use local disk for development, S3-compatible for production. Configure via `FILESYSTEM_DISK` env var. | HIGH |

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|---|---|---|---|
| RBAC | spatie/laravel-permission v7 | Custom roles table + Gate | Spatie handles caching, middleware, wildcard permissions. Custom = weeks of reimplementation. |
| PDF Generation | barryvdh/laravel-dompdf | spatie/laravel-pdf (Browsershot) | Browsershot requires Chrome on server. Overkill for table-based invoices/BEOs. |
| Excel Export | maatwebsite/excel | Simple CSV via `fputcsv` | Maatwebsite handles styling, multiple sheets, queued exports, chunked imports. Reports need formatted Excel. |
| Money | brick/money + finller/laravel-money | Store as DECIMAL, handle manually | Floating-point bugs in VAT calculations are a critical risk for billing compliance. |
| Calendar | FullCalendar | Custom calendar component | FullCalendar handles edge cases (timezone, DST, multi-day events, resource views) that take months to build custom. |
| Form Validation | VeeValidate + Zod | FormKit, VueFormulate | VeeValidate has the largest ecosystem, best composition API support, and Zod integration. FormKit is opinionated about styling. |
| Data Tables | TanStack Table | AG Grid, PrimeVue DataTable | TanStack is headless (matches custom design system). AG Grid is enterprise-licensed. PrimeVue DataTable brings in the entire PrimeVue design system. |
| Charts | vue-chartjs + Chart.js | Apache ECharts, Highcharts | Chart.js is lightweight and sufficient for KPI dashboards. ECharts is heavier. Highcharts requires commercial license. |
| Date Library | date-fns | Luxon, Day.js | date-fns is tree-shakeable and TypeScript-native. Day.js has smaller API surface. Luxon is heavier. |
| SMS | humans/laravel-semaphore | Custom HTTP calls to Semaphore API | The package integrates with Laravel Notifications, allowing `$user->notify()` for SMS. Custom HTTP = reimplementing channel driver. |
| Auth | Sanctum + Fortify | Jetstream, Breeze | Jetstream/Breeze are starter kits with opinions about UI. CF-BMS has its own design system and Inertia already set up. Fortify provides headless backend auth without UI opinions. |
| WebSocket Client | @laravel/echo-vue | laravel-echo + manual setup | Official Vue composables with automatic cleanup and TypeScript. Manual Echo setup requires lifecycle management. |
| State/Auth Provider | laravel/workos (currently installed) | laravel/fortify | WorkOS is for SSO/social auth. CF-BMS needs traditional email/password + 2FA. Replace WorkOS with Fortify. |

---

## Installation

### PHP Packages (Composer)

```bash
# Remove WorkOS (not needed -- replace with Fortify for traditional auth)
composer remove laravel/workos

# Auth & Authorization
composer require laravel/fortify
composer require spatie/laravel-permission

# Real-Time & Queues
composer require laravel/reverb
composer require laravel/horizon

# File Management
composer require spatie/laravel-medialibrary

# Document Generation
composer require barryvdh/laravel-dompdf
composer require maatwebsite/excel

# Financial
composer require brick/money
composer require finller/laravel-money

# Audit Logging
composer require spatie/laravel-activitylog

# SMS Notifications
composer require humans/laravel-semaphore

# Payment (stub initially)
composer require paymongo/paymongo-php
```

### JavaScript Packages (npm)

```bash
# Real-Time
npm install @laravel/echo-vue laravel-echo pusher-js

# Calendar
npm install @fullcalendar/vue3 @fullcalendar/core @fullcalendar/daygrid @fullcalendar/timegrid @fullcalendar/interaction @fullcalendar/resource @fullcalendar/resource-timeline

# Charts
npm install vue-chartjs chart.js

# Form Validation (for booking wizard and complex forms)
npm install vee-validate @vee-validate/zod zod

# Data Tables
npm install @tanstack/vue-table

# Date Utilities
npm install date-fns
```

---

## Package Dependency Summary

Total new Composer packages: **11** (replacing 1)
Total new npm packages: **15**

This is a lean stack. Every package serves a specific module requirement. No "nice to have" packages -- each one maps to a project requirement from PROJECT.md.

---

## Sources

### Official Documentation (HIGH confidence)
- [Laravel 12 Sanctum](https://laravel.com/docs/12.x/sanctum)
- [Laravel 12 Fortify](https://laravel.com/docs/12.x/fortify)
- [Laravel 12 Broadcasting](https://laravel.com/docs/12.x/broadcasting)
- [Laravel 12 Horizon](https://laravel.com/docs/12.x/horizon)
- [Laravel 12 Reverb](https://laravel.com/docs/12.x/reverb)
- [Laravel 12 Notifications](https://laravel.com/docs/12.x/notifications)
- [Laravel 12 Authorization](https://laravel.com/docs/12.x/authorization)

### Package Repositories (HIGH confidence)
- [spatie/laravel-permission v7](https://github.com/spatie/laravel-permission) -- v7.2.3, PHP ^8.4, Laravel ^12.0
- [spatie/laravel-activitylog](https://github.com/spatie/laravel-activitylog) -- v4.12.1
- [spatie/laravel-medialibrary](https://github.com/spatie/laravel-medialibrary) -- v11.21.0
- [barryvdh/laravel-dompdf](https://github.com/barryvdh/laravel-dompdf) -- v3.1.1
- [maatwebsite/excel](https://packagist.org/packages/maatwebsite/excel) -- v3.1.67
- [brick/money](https://github.com/brick/money) -- v0.12.x
- [finller/laravel-money](https://github.com/ElegantEngineeringTech/laravel-money)
- [humans/laravel-semaphore](https://github.com/humans/semaphore-php)
- [paymongo/paymongo-php](https://github.com/paymongo/paymongo-php)

### Frontend Packages (HIGH confidence)
- [FullCalendar Vue3](https://fullcalendar.io/docs/vue) -- v6.1.20
- [vue-chartjs](https://vue-chartjs.org/) -- v5.3.3
- [VeeValidate v4](https://vee-validate.logaretm.com/v4/) -- v4.15.1
- [TanStack Table](https://tanstack.com/table/latest/docs/framework/vue/guide/table-state) -- v8.x
- [Reka UI](https://reka-ui.com/) -- v2.6.x (already installed)
- [@laravel/echo-vue](https://www.npmjs.com/package/@laravel/echo-vue) -- v2.3.0
- [Zod](https://zod.dev/) -- v3.23.x
- [date-fns](https://date-fns.org/) -- v4.1.x
