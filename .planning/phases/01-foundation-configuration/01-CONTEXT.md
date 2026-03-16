# Phase 1: Foundation & Configuration - Context

**Gathered:** 2026-03-17
**Status:** Ready for planning

<domain>
## Phase Boundary

Admin users can log in securely via WorkOS AuthKit, manage users and roles (6 predefined roles with fixed CRUD permissions), configure all four venues (plus ability to add new ones), and see every system action in an immutable audit log -- all within the heritage navy/gold design system. The full design system component library is built in this phase as the foundation for all subsequent phases. Three layout shells (Admin, Client Portal skeleton, Public Website skeleton) are established.

</domain>

<decisions>
## Implementation Decisions

### Design System Theming
- Heritage cream/navy/gold theme only -- no dark mode toggle
- Override shadcn CSS variables to map design system tokens (--navy, --gold, --cream, etc.) to shadcn's variable system
- Define all design tokens in Tailwind theme extension as single source of truth (e.g., `bg-navy`, `text-gold` utility classes)
- Custom CF shadow tokens per design system doc, not Tailwind defaults
- Tailwind's default 4px-based spacing scale (already aligns with design system's 4px grid)
- Tailwind's default breakpoints (md:768 for tablet, xl for laptop, 2xl for desktop)
- Self-hosted fonts via Vite (Playfair Display, Cormorant Garamond, DM Sans) -- no Google Fonts CDN
- Same typography hierarchy across all three platform layers (Playfair headings, Cormorant subheadings, DM Sans body)
- Pixel-accurate match to HTML mockups -- mockups ARE the spec
- Subtle transitions only for animation (page transitions, sidebar collapse, dropdown open/close, toast slide-in)

### Component Library
- Build ALL design system component variants in Phase 1 (buttons, cards, tables, forms, badges, alerts, etc.)
- Override shadcn defaults with heritage theming, not custom wrapper components
- Single reusable CF Table component with sorting, filtering, pagination, and export -- used across all modules
- Labels above inputs (traditional placement), not floating labels
- Themed shadcn toast for feedback notifications (success/warning/danger/info semantic colors)
- Cream-themed skeleton loading states using shadcn Skeleton component (cream-mid shimmer)
- Lucide icons as base icon set; custom inline SVG icons only for CF-specific brand items (logo, venue icons, heritage motifs)
- No component showcase page -- verify visually in real screens

### Layout Architecture
- 3 separate layout components: AdminLayout (sidebar + bento grid), PortalLayout (simplified nav), PublicLayout (marketing header/footer)
- Client Portal and Public Website layout shells built as skeletons in Phase 1 with placeholder pages
- Restyle existing AppSidebar component with navy/gold theming (not built from scratch)

### Authentication & Authorization
- WorkOS AuthKit for ALL authentication (admin users AND clients) -- no email/password forms to build
- WorkOS MFA for 2FA enforcement on Super Admin and Accounting Staff roles
- No custom password policy -- WorkOS handles password rules via AuthKit
- User onboarding: Super Admin invites via email through WorkOS; user signs up through AuthKit
- Client portal auth also through WorkOS (not separate magic links)
- Roles and permissions stored locally in CF-BMS database, not in WorkOS
- 6 predefined roles with fixed CRUD permission matrix (not customizable by Super Admin)
- Per-module permission enforcement at both API middleware and frontend route guard levels

### Admin Navigation
- Sidebar shows only modules accessible to the logged-in user's role
- Collapsible icon-only rail on tablet (768px); click to expand overlay
- 7 module groups, all independently collapsible (state persisted in localStorage):
  1. Dashboard
  2. Events (Booking, Calendar, BEO/Docs)
  3. F&B (Menus, Kitchen, POS, Recipes)
  4. Finance (Billing, Members, Cashiering)
  5. Operations (Staff, Assets, Vendors, Maintenance)
  6. Clients (CRM, Portal, Inquiries, Website)
  7. System (Users, Audit, Settings, Venues)
- User menu in header area (not sidebar footer) -- avatar, name, role badge, dropdown with profile/logout
- Auto-generated breadcrumbs from route structure
- Functional Cmd+K command palette search in Phase 1 (searches users, venues, audit entries)
- 403 "Access Denied" branded page with redirect link when accessing unauthorized routes

### User Management
- Data table with slide-over detail panel (click user row to open panel with details, role assignment, actions)
- Active session monitoring as a tab within user detail panel (device/IP info, "Force Logout" button per session)
- Dashboard shows placeholder KPI cards with bento layout in Phase 1 (real data from Phase 2+)

### Venue Configuration
- Single page with tabs per venue (Grand Ballroom | Garden Terrace | Manila Room | Board Room + ability to add new venues)
- 4 venues seeded as defaults, but admin can create additional venues
- Editable table for capacities per setup type (Rounds, Classroom, Theatre, Cocktail, Board Meeting)
- Calendar picker with range selection for block-out dates (highlighted in red, with reason/label)
- Checkbox list for event type restrictions per venue
- Min pax table per package-venue combination within each venue tab
- Photo upload support: up to 10 images per venue with designated cover photo
- Simple textarea for venue description/notes (no rich text editor)
- Simple flat rates (one hourly + one daily rate per venue) -- no peak/off-peak pricing

### Audit Log Viewer
- Inline filter bar above table with dropdowns for user, role, module, action type + date range picker
- Default visible columns: Timestamp, User, Role, Module, Action, Record (6 columns)
- Expandable rows showing before/after field-level diff for edit actions
- Suspicious activity entries get red "Suspicious" badge + quick-filter to show only flagged items
- Export current filtered view to PDF or Excel (button in table header)
- Manual refresh with "N new entries" indicator badge (no auto-refresh or WebSocket)
- Archive entries older than 12 months to separate table (still accessible but not in main view)
- Non-editable, non-deletable by any user including Super Admin

### Claude's Discretion
- Exact shadow token values (derive from design system doc and mockups)
- Specific Tailwind color mappings for the full token set
- Database schema design for roles, permissions, audit logs, venues
- WorkOS API integration details (user provisioning, MFA enrollment)
- Command palette implementation approach
- Audit log suspicious activity detection thresholds (failed login count, bulk deletion threshold, off-hours definition)
- Archive migration strategy for 12-month audit log retention

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Design System
- `docs/CF-BMS-Design-System.md` -- Complete design system with color tokens, typography, spacing, shadows, component specs, icon guidelines, and do's/don'ts

### HTML Mockups (pixel-accurate reference)
- `docs/club-filipino-admin-v2_3.html` -- Admin panel mockup: sidebar, bento dashboard, navigation, component styling
- `docs/club-filipino-website-v2_2.html` -- Public website mockup: header, footer, marketing pages, heritage styling

### Full System Specification
- `docs/CF-BMS-Full-System-Specification.md` -- Complete system specification covering all 24 modules, user roles, venue details, and business rules

### Codebase Maps
- `.planning/codebase/CONVENTIONS.md` -- Naming patterns, code style, import organization
- `.planning/codebase/STRUCTURE.md` -- Directory layout and where to add new code
- `.planning/codebase/STACK.md` -- Technology stack, dependencies, configuration

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `resources/js/components/ui/` -- Full shadcn/ui component library (button, card, dialog, input, table, badge, skeleton, spinner, tooltip, sidebar, etc.) -- override CSS variables to apply heritage theme
- `resources/js/components/AppSidebar.vue` -- Existing sidebar with collapsible groups, nav items -- restyle with navy/gold theme and add 7 module groups
- `resources/js/components/NavMain.vue` -- Main navigation items component -- extend for module groups
- `resources/js/components/NavUser.vue` -- User menu dropdown -- relocate to header area
- `resources/js/components/Breadcrumbs.vue` -- Existing breadcrumbs component -- adapt for auto-generation from route structure
- `resources/js/layouts/AppLayout.vue` -- Main app layout wrapper -- becomes the base for AdminLayout
- `resources/js/layouts/app/AppSidebarLayout.vue` -- Sidebar layout component
- `resources/js/composables/useAppearance.ts` -- Theme preference management (remove dark mode, set heritage-only)
- `resources/js/lib/` -- Shared utility functions (cn() for class merging with tailwind-merge)
- `reka-ui` -- Headless component library underpinning shadcn components
- `class-variance-authority` -- Variant-based component styling utility
- `@vueuse/core` -- Vue composition utilities

### Established Patterns
- Inertia v2 SPA pattern: Vue pages in `resources/js/pages/`, controllers render Inertia responses
- Wayfinder auto-generates TypeScript route/action functions from Laravel routes and controllers
- Form Requests for validation (array-based rules: `['required', 'string', 'max:255']`)
- `<script setup>` pattern for all Vue components
- Path aliases: `@/components/`, `@/types/`, `@/layouts/`, `@/composables/`
- Type-safe imports with `import type { }` syntax

### Integration Points
- `bootstrap/app.php` -- Register new middleware (RBAC permission checks, audit logging)
- `routes/web.php` -- Add admin, venue config, audit log, and user management routes
- `app/Models/User.php` -- Extend with role relationship and permission methods
- `app/Http/Middleware/HandleInertiaRequests.php` -- Share auth user data, role, permissions as Inertia shared props
- `resources/css/app.css` -- Add design system CSS custom properties and Tailwind theme overrides
- `vite.config.ts` -- Font file imports, potential SSR configuration
- `database/seeders/DatabaseSeeder.php` -- Seed 4 default venues, roles, and permission matrix

</code_context>

<specifics>
## Specific Ideas

- WorkOS AuthKit is the authentication provider -- no custom login/registration forms
- Admin mockup (`club-filipino-admin-v2_3.html`) is the pixel-accurate reference for all admin screens
- Public website mockup (`club-filipino-website-v2_2.html`) is the pixel-accurate reference for the public shell
- Design system doc (`CF-BMS-Design-System.md`) defines exact tokens, component specs, and do's/don'ts
- Command palette (Cmd+K) search pattern inspired by Linear/Notion for quick navigation
- Data table with slide-over panel pattern for user management (click row to see/edit details)
- "Never use pure white" -- cream (#FAF7F2) is the page background everywhere

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 01-foundation-configuration*
*Context gathered: 2026-03-17*
