# Club Filipino — Banquet Management System (CF-BMS)

## What This Is

A comprehensive enterprise web platform that digitizes and centralizes all banquet and events management operations for Club Filipino, Makati City. The CF-BMS covers the complete event lifecycle — from public inquiry submission through post-event financial reporting — across four function spaces (Grand Ballroom, Garden Terrace, Manila Room, Board Room), with 24 functional modules spanning operations, F&B, finance, communication, client-facing, loyalty, and configuration categories.

## Core Value

Events Coordinators can manage the full event lifecycle — booking, BEO generation, menu selection, staff/asset scheduling, billing, and client communication — from a single unified platform with real-time visibility across all venues.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Multi-step event booking wizard with venue conflict detection across 4 function halls
- [ ] BEO auto-generation and client approval workflow
- [ ] Event calendar with color-coded venue/event type visualization
- [ ] Menu & package management (Silver/Gold/Diamond tiers + custom builder)
- [ ] Per-event staff scheduling with conflict detection and labor cost computation
- [ ] Physical asset tracking with per-event reservation and maintenance lifecycle
- [ ] Vendor/supplier registry with accreditation management
- [ ] Maintenance & housekeeping ticket system
- [ ] POS terminal for walk-in/during-event short orders with KOT generation
- [ ] Food cost tracking and package profitability analysis
- [ ] Full kitchen management (KOT display, recipe management, ingredient stock, station management)
- [ ] Billing & invoicing with Philippine VAT compliance (12%) and BIR-compliant OR numbering
- [ ] Club member accounts with tiered discounts (Standard 5%, Gold 10%, Platinum 15%)
- [ ] Cashiering & daily cash reconciliation across all payment channels
- [ ] Reports & analytics with PDF/Excel export
- [ ] Automated notifications via SMS (Semaphore) and email
- [ ] Document template management with auto-population from booking data
- [ ] Client CRM with segmentation, retention metrics, and follow-up scheduling
- [ ] Client portal (secure self-service: progress timeline, BEO approval, online payment, document download)
- [ ] Public inquiry management with status workflow and booking conversion
- [ ] Five-tier loyalty program (Bronze/Silver/Gold/Platinum/Diamond) with points earning and rewards redemption
- [ ] Venue configuration (capacities, setup types, block-out dates, pricing)
- [ ] RBAC user management with 6 roles, 2FA for admin/accounting
- [ ] Immutable audit log for all system actions
- [ ] Real-time dashboard with KPIs, venue utilization, pending actions
- [ ] Public marketing website with venue gallery, packages, heritage content, inquiry form

### Out of Scope

- Mobile native app — web-first, fully responsive for desktop + tablet
- Universal staff-to-staff chat — coordinator-client chat is in scope
- Video content hosting — external media only
- Multi-property support — single Club Filipino location
- Multi-currency — Philippine Peso (₱) only

## Context

**Client:** Club Filipino — a heritage club (est. 1898) on Pasay Road cor. Roxas Blvd., Makati City. Operates four function spaces for banquets and events.

**Developer:** HDSystem Technology Consulting — Butuan City, Agusan del Norte. Project lead: HelderDene.

**Current state:** Fresh Laravel 12 install with Inertia v2. No custom code beyond default scaffolding. Existing HTML mockups for both the public website and admin panel serve as pixel-accurate design references.

**Design system:** Comprehensive design system documented in `docs/CF-BMS-Design-System.md` — heritage navy (#0E1F3B) + artisan gold (#B8924A) palette, Playfair Display / Cormorant Garamond / DM Sans typography, 4px grid, bento layout for admin, custom inline SVG icons (stroke-only). Must be followed exactly.

**Function spaces:**
- Grand Ballroom — largest, flagship events
- Garden Terrace — outdoor/semi-outdoor
- Manila Room — mid-size
- Board Room — corporate/meetings only

**User roles:** Super Admin, Events Coordinator, F&B Manager, Accounting Staff, Staff, Client

**Regulatory:** Philippine BIR VAT compliance (12%), BIR-compliant OR numbering, Data Privacy Act (RA 10173), DOLE labor standards for staff overtime.

## Constraints

- **Tech stack**: Laravel 12, Vue.js 3, Inertia.js v2, MySQL 8.0, Pusher (WebSocket via Laravel Broadcasting), Redis (queues via Horizon)
- **Auth**: Laravel Sanctum + Fortify (session auth, API tokens, 2FA)
- **External APIs**: PayMongo (payments), Semaphore PH (SMS), AWS SES (email) — all stubbed initially
- **File storage**: Laravel Storage + S3-compatible
- **Design fidelity**: Pixel-match the HTML mockups and design system tokens from docs/
- **Performance**: ≤2s page load, ≤500ms API response, ≤1s POS order, 50 concurrent admin users
- **Accessibility**: WCAG 2.1 Level AA target
- **Browser**: Modern browsers, desktop (1920px) + laptop (1366px) + tablet (768px)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Laravel 12 + Inertia v2 (upgraded from spec's Laravel 11) | Latest framework with streamlined structure and new Inertia v2 features (deferred props, prefetching, polling) | — Pending |
| Vue.js 3 (not React) | Aligns with original spec; team familiarity | — Pending |
| Stub external APIs initially | API keys not yet available; build integration layer with mock responses | — Pending |
| Pusher for real-time from the start | Managed WebSocket service — no self-hosted Reverb server to maintain; real-time dashboard and POS sync are core features | — Pending |
| Faker-based seed data | No real data available yet; generate realistic Philippine-context test data | — Pending |
| Follow design system exactly | HTML mockups and design system doc serve as the pixel-accurate reference | — Pending |

---
*Last updated: 2026-03-17 after initialization*
