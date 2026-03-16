# Phase 1: Foundation & Configuration - Research

**Researched:** 2026-03-17
**Domain:** Design system theming, authentication (WorkOS AuthKit), RBAC, venue configuration, audit logging, layout architecture
**Confidence:** MEDIUM-HIGH

## Summary

Phase 1 establishes the entire visual foundation (heritage navy/gold design system), authentication via WorkOS AuthKit, role-based access control for 6 predefined roles, venue configuration for 4 function spaces, and an immutable audit log system. The existing codebase is a fresh Laravel 12 + Vue 3 + Inertia v2 starter kit with WorkOS already wired for authentication (login/logout routes exist). The shadcn/vue component library is partially installed (19 component sets) but needs several critical additions (command, table, tabs, calendar, switch) plus full heritage theme overrides.

The primary complexity lies in three areas: (1) mapping the CF design system's CSS tokens onto shadcn/vue's CSS variable system while maintaining pixel-accurate fidelity to HTML mockups, (2) implementing per-role MFA enforcement through WorkOS AuthKit (which natively supports organization-level MFA but not per-role MFA -- requiring a local middleware-based enforcement layer), and (3) building the immutable audit log with field-level diff tracking, suspicious activity detection, and PDF/Excel export.

**Primary recommendation:** Build the design system CSS token layer and layout shells first, then layer authentication/RBAC, then venue configuration and audit log -- each layer depends on the previous. Use spatie/laravel-activitylog for audit logging (custom model for immutability), barryvdh/laravel-dompdf for PDF export, and maatwebsite/excel for Excel export.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- Heritage cream/navy/gold theme only -- no dark mode toggle
- Override shadcn CSS variables to map design system tokens (--navy, --gold, --cream, etc.) to shadcn's variable system
- Define all design tokens in Tailwind theme extension as single source of truth (e.g., `bg-navy`, `text-gold` utility classes)
- Custom CF shadow tokens per design system doc, not Tailwind defaults
- Tailwind's default 4px-based spacing scale (already aligns with design system's 4px grid)
- Tailwind's default breakpoints (md:768 for tablet, xl for laptop, 2xl for desktop)
- Self-hosted fonts via Vite (Playfair Display, Cormorant Garamond, DM Sans) -- no Google Fonts CDN
- Same typography hierarchy across all three platform layers
- Pixel-accurate match to HTML mockups -- mockups ARE the spec
- Subtle transitions only for animation
- Build ALL design system component variants in Phase 1
- Override shadcn defaults with heritage theming, not custom wrapper components
- Single reusable CF Table component with sorting, filtering, pagination, and export
- Labels above inputs (traditional placement), not floating labels
- Themed shadcn toast for feedback notifications
- Cream-themed skeleton loading states
- Lucide icons as base icon set; custom inline SVG only for CF-specific brand items
- No component showcase page -- verify visually in real screens
- 3 separate layout components: AdminLayout (sidebar + bento grid), PortalLayout (simplified nav), PublicLayout (marketing header/footer)
- Client Portal and Public Website layout shells built as skeletons in Phase 1
- Restyle existing AppSidebar component with navy/gold theming
- WorkOS AuthKit for ALL authentication (admin and clients)
- WorkOS MFA for 2FA enforcement on Super Admin and Accounting Staff roles
- No custom password policy -- WorkOS handles password rules
- User onboarding: Super Admin invites via email through WorkOS
- Client portal auth also through WorkOS
- Roles and permissions stored locally in CF-BMS database, not in WorkOS
- 6 predefined roles with fixed CRUD permission matrix (not customizable)
- Per-module permission enforcement at both API middleware and frontend route guard levels
- Sidebar shows only modules accessible to logged-in user's role
- Collapsible icon-only rail on tablet (768px)
- 7 module groups, all independently collapsible (state persisted in localStorage)
- User menu in header area (not sidebar footer)
- Auto-generated breadcrumbs from route structure
- Functional Cmd+K command palette search in Phase 1
- 403 "Access Denied" branded page
- Data table with slide-over detail panel for user management
- Active session monitoring as tab within user detail panel
- Dashboard shows placeholder KPI cards with bento layout
- Venue config: Single page with tabs per venue + ability to add new venues
- 4 venues seeded as defaults but admin can create additional
- Editable table for capacities per setup type
- Calendar picker with range selection for block-out dates
- Checkbox list for event type restrictions per venue
- Min pax table per package-venue combination
- Photo upload support: up to 10 images per venue
- Simple textarea for venue description/notes
- Simple flat rates (one hourly + one daily rate per venue)
- Audit log: Inline filter bar above table
- Default 6 visible columns: Timestamp, User, Role, Module, Action, Record
- Expandable rows showing before/after field-level diff for edits
- Suspicious activity entries get red "Suspicious" badge
- Export current filtered view to PDF or Excel
- Manual refresh with "N new entries" indicator badge
- Archive entries older than 12 months to separate table
- Non-editable, non-deletable by any user including Super Admin

### Claude's Discretion
- Exact shadow token values (derive from design system doc and mockups)
- Specific Tailwind color mappings for the full token set
- Database schema design for roles, permissions, audit logs, venues
- WorkOS API integration details (user provisioning, MFA enrollment)
- Command palette implementation approach
- Audit log suspicious activity detection thresholds
- Archive migration strategy for 12-month audit log retention

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| PLAT-01 | Laravel 12 + Vue 3 + Inertia v2 with MySQL 8.0 | Already scaffolded (SQLite for dev); MySQL config needed for production; Pusher/Redis deferred to later phases |
| PLAT-02 | Heritage navy/gold design system | Full token mapping documented; shadcn CSS variable override strategy; font self-hosting via @fontsource |
| PLAT-03 | Three platform layers with distinct layout shells | AdminLayout, PortalLayout, PublicLayout architecture; existing AppSidebarLayout as base |
| PLAT-04 | Admin sidebar with 7 module groups | Restyle existing AppSidebar; shadcn sidebar components already installed; collapsible group pattern |
| PLAT-05 | Responsive design for desktop/laptop/tablet | Tailwind default breakpoints align; sidebar rail collapse pattern at md:768 |
| AUTH-01 | Login with email/password | WorkOS AuthKit handles this; routes already exist in routes/auth.php |
| AUTH-02 | 2FA (TOTP) for Super Admin and Accounting Staff | WorkOS AuthKit MFA + local middleware enforcement per role |
| AUTH-03 | Six predefined roles | Local roles table with enum/seeder; not stored in WorkOS |
| AUTH-04 | Per-module CRUD permission matrix | Local permissions table; CheckPermission middleware + Vue route guard composable |
| AUTH-05 | User CRUD with role assignment | Admin controller + Inertia page; WorkOS invitation API for onboarding |
| AUTH-06 | Password policy with mandatory reset | WorkOS handles password policy; no custom implementation needed |
| AUTH-07 | Active session monitoring with forced logout | Laravel sessions table query; force logout via session deletion |
| AUTH-08 | Client portal login via secure tokenized link | WorkOS AuthKit handles client auth; same flow as admin |
| VNUE-01 | Venue profiles with capacity and rates | Venues model/migration; tabbed UI with editable fields |
| VNUE-02 | Setup type options per venue | Pivot table venue_setup_types with capacity per combination |
| VNUE-03 | Block-out date management | venue_blockout_dates table; calendar range picker component |
| VNUE-04 | Minimum pax per package-venue combination | venue_package_minimums pivot table |
| VNUE-05 | Venue-specific event type restrictions | venue_event_types pivot table with allowed types |
| AUDT-01 | Records all CRUD actions with who/what/when/IP | spatie/laravel-activitylog with custom AuditLog model |
| AUDT-02 | Non-editable, non-deletable | Custom model overriding delete/update; database triggers or model events |
| AUDT-03 | Advanced filtering by date/user/role/module/action | Query scopes + Inertia deferred props for filter options |
| AUDT-04 | Suspicious activity detection | Custom observer/listener with configurable thresholds |
| AUDT-05 | Export to PDF or Excel | barryvdh/laravel-dompdf + maatwebsite/excel |
</phase_requirements>

## Standard Stack

### Core (Already Installed)

| Library | Version | Purpose | Status |
|---------|---------|---------|--------|
| laravel/framework | ^12.0 (12.54.1) | Backend framework | Installed |
| vue | ^3.5.13 | Frontend framework | Installed |
| @inertiajs/vue3 | ^2.3.7 | SPA bridge | Installed |
| laravel/workos | ^0.6.0 | WorkOS AuthKit authentication | Installed |
| laravel/wayfinder | ^0.1.9 | TypeScript route generation | Installed |
| reka-ui | ^2.6.1 | Headless component primitives | Installed |
| class-variance-authority | ^0.7.1 | Component variant styling | Installed |
| lucide-vue-next | ^0.468.0 | Icon library | Installed |
| @vueuse/core | ^12.8.2 | Vue composition utilities | Installed |
| tailwindcss | ^4.1.1 | Utility-first CSS | Installed |
| pestphp/pest | ^4.4 | Testing framework | Installed |

### New Dependencies Required

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| spatie/laravel-activitylog | ^4.12 | Audit logging with model change tracking | De-facto standard for Laravel audit trails; supports old/new value diffing |
| barryvdh/laravel-dompdf | ^3.1 | PDF export for audit logs | Most popular Laravel PDF library; Laravel 12 compatible |
| maatwebsite/excel | ^3.1 | Excel export for audit logs | Standard Laravel Excel export; Laravel 12 compatible |
| @fontsource-variable/playfair-display | ^5.2 | Self-hosted Playfair Display font | Self-hosting decision; variable font for fewer files |
| @fontsource-variable/cormorant-garamond | ^5.2 | Self-hosted Cormorant Garamond font | Self-hosting decision |
| @fontsource-variable/dm-sans | ^5.2 | Self-hosted DM Sans font | Self-hosting decision |

### shadcn/vue Components to Add

These must be installed via `npx shadcn-vue@latest add [name]`:

| Component | Purpose | Status |
|-----------|---------|--------|
| command | Command palette (Cmd+K) | Not installed |
| table | Data tables (users, audit log, venues) | Not installed |
| tabs | Venue configuration tabs, user detail tabs | Not installed |
| calendar | Block-out date picker | Not installed |
| switch | Toggle controls | Not installed |
| toast | Feedback notifications (themed) | Not installed |
| scroll-area | Scrollable panels | Not installed |
| popover | Filter dropdowns | Not installed |
| pagination | Table pagination | Not installed |
| textarea | Venue description | Not installed |
| progress | Venue utilization bars (placeholder) | Not installed |
| sonner | Toast notification system | Not installed |

### Already Installed shadcn/vue Components

alert, avatar, badge, breadcrumb, button, card, checkbox, collapsible, dialog, dropdown-menu, input, label, navigation-menu, select, separator, sheet, sidebar, skeleton, spinner, tooltip

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| spatie/laravel-activitylog | owen-it/laravel-auditing | owen-it focuses on model changes only; spatie supports both model changes AND custom activity logging (login events, exports, etc.) -- spatie is better for this use case |
| barryvdh/laravel-dompdf | barryvdh/laravel-snappy | Snappy needs wkhtmltopdf binary; dompdf is pure PHP -- simpler deployment |
| @fontsource | Google Fonts CDN | CDN blocked by user decision; @fontsource is the standard self-hosting approach |
| Custom audit log | spatie/laravel-activitylog | Custom gives full control but hand-rolling change tracking, batch logging, and cleanup is error-prone |

**Installation:**
```bash
# PHP packages
composer require spatie/laravel-activitylog:^4.12 barryvdh/laravel-dompdf:^3.1 maatwebsite/excel:^3.1

# Font packages (npm)
npm install @fontsource-variable/playfair-display @fontsource-variable/cormorant-garamond @fontsource-variable/dm-sans

# shadcn/vue components (run individually)
npx shadcn-vue@latest add command table tabs calendar switch toast scroll-area popover pagination textarea progress sonner --yes --overwrite
```

## Architecture Patterns

### Recommended Project Structure (New Files)

```
app/
├── Enums/
│   ├── UserRole.php              # 6 roles as PHP enum
│   ├── Permission.php            # CRUD permission enum
│   └── Module.php                # Module identifiers enum
├── Http/
│   ├── Controllers/
│   │   ├── Admin/
│   │   │   ├── UserController.php
│   │   │   ├── VenueController.php
│   │   │   └── AuditLogController.php
│   │   └── Auth/                  # (WorkOS handles, minimal custom)
│   ├── Middleware/
│   │   ├── CheckPermission.php    # RBAC middleware
│   │   └── RequireMfa.php         # Enforce MFA for specific roles
│   └── Requests/
│       ├── Admin/
│       │   ├── StoreUserRequest.php
│       │   ├── UpdateUserRequest.php
│       │   ├── StoreVenueRequest.php
│       │   └── UpdateVenueRequest.php
├── Models/
│   ├── Role.php
│   ├── Permission.php
│   ├── Venue.php
│   ├── VenueSetupType.php
│   ├── VenueBlockoutDate.php
│   ├── VenueEventType.php
│   ├── VenuePhoto.php
│   └── AuditLog.php               # Custom model extending Activity
├── Observers/
│   └── AuditObserver.php          # Global model observer for audit
├── Services/
│   ├── AuditService.php           # Audit logging helper
│   └── WorkOsService.php          # WorkOS API wrapper
├── Policies/
│   ├── UserPolicy.php
│   ├── VenuePolicy.php
│   └── AuditLogPolicy.php
database/
├── migrations/
│   ├── xxxx_create_roles_table.php
│   ├── xxxx_add_role_id_to_users_table.php
│   ├── xxxx_create_permissions_table.php
│   ├── xxxx_create_role_permissions_table.php
│   ├── xxxx_create_venues_table.php
│   ├── xxxx_create_venue_setup_types_table.php
│   ├── xxxx_create_venue_blockout_dates_table.php
│   ├── xxxx_create_venue_event_types_table.php
│   ├── xxxx_create_venue_photos_table.php
│   ├── xxxx_create_venue_package_minimums_table.php
│   ├── xxxx_create_activity_log_table.php    # spatie migration
│   └── xxxx_create_audit_log_archives_table.php
├── seeders/
│   ├── RoleSeeder.php
│   ├── PermissionSeeder.php
│   ├── VenueSeeder.php
│   └── AdminUserSeeder.php
resources/js/
├── pages/
│   ├── admin/
│   │   ├── Dashboard.vue           # Bento layout with placeholder KPIs
│   │   ├── users/
│   │   │   └── Index.vue           # User management table + slide-over
│   │   ├── venues/
│   │   │   └── Index.vue           # Tabbed venue configuration
│   │   └── audit/
│   │       └── Index.vue           # Audit log viewer
│   ├── portal/
│   │   └── Dashboard.vue           # Skeleton placeholder
│   ├── errors/
│   │   └── 403.vue                 # Access Denied branded page
│   └── Welcome.vue                 # Public website shell
├── layouts/
│   ├── AdminLayout.vue             # Navy sidebar + header + breadcrumbs
│   ├── PortalLayout.vue            # Simplified nav skeleton
│   └── PublicLayout.vue            # Marketing header/footer
├── components/
│   ├── admin/
│   │   ├── AdminSidebar.vue        # Restyled AppSidebar with 7 groups
│   │   ├── AdminHeader.vue         # Topbar with user menu + Cmd+K
│   │   ├── CommandPalette.vue      # Cmd+K search component
│   │   ├── CfTable.vue             # Reusable CF Table component
│   │   ├── SlideOverPanel.vue      # Slide-over detail panel
│   │   └── BentoGrid.vue           # Bento grid layout component
│   ├── portal/
│   │   └── PortalNav.vue           # Portal navigation skeleton
│   └── public/
│       ├── PublicHeader.vue         # Public site header
│       └── PublicFooter.vue         # Public site footer
├── composables/
│   ├── usePermissions.ts           # Check user permissions
│   ├── useCommandPalette.ts        # Command palette state
│   └── useCfTable.ts               # Table sorting/filtering/pagination
└── types/
    ├── roles.ts                    # Role/Permission types
    ├── venues.ts                   # Venue-related types
    └── audit.ts                    # Audit log types
```

### Pattern 1: Design System CSS Variable Override

**What:** Map CF design tokens to shadcn's CSS variable system so all shadcn components inherit heritage theming automatically.
**When to use:** This is the foundation -- must be done FIRST before any component work.

```css
/* resources/css/app.css -- Replace :root entirely */
:root {
  /* CF Brand tokens */
  --navy:        #0E1F3B;
  --navy-mid:    #162847;
  --navy-soft:   #1E3358;
  --gold:        #B8924A;
  --gold-light:  #D4B06A;
  --gold-dark:   #7A5E2E;
  --cream:       #FAF7F2;
  --cream-mid:   #F3EDE2;
  --cream-warm:  #E8DCC8;
  --cf-text:     #1A1410;
  --cf-muted:    #8A7D6B;
  --cf-subtle:   #C4B9A8;

  /* Semantic colors */
  --success:     #166534;
  --success-bg:  #DCFCE7;
  --warning:     #854D0E;
  --warning-bg:  #FEF9C3;
  --danger:      #991B1B;
  --danger-bg:   #FEE2E2;
  --info:        #1E40AF;
  --info-bg:     #DBEAFE;

  /* Shadows (navy-based, never pure black) */
  --sh-sm:   0 1px 3px rgba(14,31,59,.06), 0 1px 2px rgba(14,31,59,.04);
  --sh-md:   0 4px 16px rgba(14,31,59,.08), 0 2px 6px rgba(14,31,59,.04);
  --sh-lg:   0 8px 32px rgba(14,31,59,.12), 0 4px 12px rgba(14,31,59,.06);
  --sh-gold: 0 4px 20px rgba(184,146,74,.20);

  /* Border radius */
  --r-sm: 6px;
  --r-md: 10px;
  --r-lg: 14px;
  --r-xl: 20px;

  /* Transitions */
  --t-fast: 100ms ease;
  --t-base: 150ms ease;
  --t-slow: 250ms cubic-bezier(0.4, 0, 0.2, 1);

  /* Map to shadcn variable system */
  --background: var(--cream);
  --foreground: var(--cf-text);
  --card: #FFFFFF;
  --card-foreground: var(--cf-text);
  --popover: #FFFFFF;
  --popover-foreground: var(--cf-text);
  --primary: var(--navy);
  --primary-foreground: #FFFFFF;
  --secondary: var(--cream-mid);
  --secondary-foreground: var(--cf-text);
  --muted: var(--cream-mid);
  --muted-foreground: var(--cf-muted);
  --accent: var(--gold);
  --accent-foreground: #FFFFFF;
  --destructive: var(--danger);
  --destructive-foreground: #FFFFFF;
  --border: var(--cream-mid);
  --input: var(--cream-warm);
  --ring: var(--gold);
  --radius: 10px;

  /* Sidebar-specific mappings */
  --sidebar-background: var(--navy);
  --sidebar-foreground: rgba(255,255,255,0.85);
  --sidebar-primary: var(--gold);
  --sidebar-primary-foreground: #FFFFFF;
  --sidebar-accent: rgba(184,146,74,0.10);
  --sidebar-accent-foreground: #FFFFFF;
  --sidebar-border: var(--navy-mid);
  --sidebar-ring: var(--gold);
}
```

### Pattern 2: RBAC Middleware + Frontend Guard

**What:** Dual-layer permission enforcement at API and frontend levels.
**When to use:** Every authenticated route.

```php
// app/Http/Middleware/CheckPermission.php
class CheckPermission
{
    public function handle(Request $request, Closure $next, string $module, string $action = 'read'): Response
    {
        $user = $request->user();

        if (! $user || ! $user->hasPermission($module, $action)) {
            if ($request->inertia()) {
                return Inertia::render('errors/403')->toResponse($request)->setStatusCode(403);
            }
            abort(403);
        }

        return $next($request);
    }
}
```

```typescript
// resources/js/composables/usePermissions.ts
import { usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

export function usePermissions() {
    const page = usePage();
    const permissions = computed(() => page.props.auth.permissions as Record<string, string[]>);

    function can(module: string, action: string = 'read'): boolean {
        return permissions.value?.[module]?.includes(action) ?? false;
    }

    return { can, permissions };
}
```

### Pattern 3: Immutable Audit Log Model

**What:** Extend spatie Activity model to prevent updates/deletes at the Eloquent level.
**When to use:** The AuditLog model.

```php
// app/Models/AuditLog.php
class AuditLog extends \Spatie\Activitylog\Models\Activity
{
    protected $table = 'activity_log';

    public static function booting(): void
    {
        static::updating(function () {
            throw new \RuntimeException('Audit log entries cannot be modified.');
        });

        static::deleting(function () {
            throw new \RuntimeException('Audit log entries cannot be deleted.');
        });
    }
}
```

### Pattern 4: WorkOS MFA Enforcement Per Role

**What:** Since WorkOS AuthKit enables MFA globally (not per-role), enforce it locally by checking MFA status after authentication.
**When to use:** After WorkOS authentication, for Super Admin and Accounting Staff roles.

```php
// app/Http/Middleware/RequireMfa.php
// Check if user's role requires MFA and if their WorkOS session has MFA verified
// WorkOS returns mfa_verified in the authentication response
// If role requires MFA but session lacks it, redirect to WorkOS MFA enrollment
```

**Important discovery:** WorkOS AuthKit MFA is enabled/disabled globally in the WorkOS Dashboard or per-organization. It does NOT support per-role MFA natively. The implementation strategy must be:
1. Enable MFA as optional in WorkOS Dashboard
2. After authentication, check user's local role
3. If role is SuperAdmin or AccountingStaff and MFA not completed, redirect back to WorkOS MFA flow
4. Store MFA verification status in session

### Anti-Patterns to Avoid

- **Storing roles in WorkOS:** Roles/permissions MUST be local. WorkOS is for auth identity only; CF-BMS owns the RBAC model.
- **Building custom login/registration forms:** WorkOS AuthKit provides the entire authentication UI. Do not build custom login pages.
- **Using pure white anywhere:** Page background is always `--cream` (#FAF7F2), never #FFFFFF. Cards use white but page backgrounds do not.
- **Using Tailwind's default shadow scale:** Must use CF shadow tokens (navy-based rgba) per design system.
- **Using dark mode classes:** Remove `.dark` CSS block entirely. Heritage theme only.
- **Using `DB::` facade:** Always use Eloquent `Model::query()` per project conventions.
- **Inline validation in controllers:** Always use Form Request classes per project conventions.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Audit/activity logging | Custom event listeners + log table writes | spatie/laravel-activitylog | Handles model diffing, batch logging, cleanup, causer tracking -- dozens of edge cases |
| PDF generation | HTML-to-PDF with raw libraries | barryvdh/laravel-dompdf | Handles encoding, page breaks, CSS rendering, streaming |
| Excel export | CSV writer or PhpSpreadsheet direct | maatwebsite/excel | Handles memory management, streaming for large datasets, multiple sheets |
| Authentication UI | Login/registration forms | WorkOS AuthKit | Handles password rules, email verification, MFA enrollment, social login |
| CSS variable theming | Custom theme provider component | shadcn CSS variable system | Already built into all shadcn components |
| Font loading | Manual @font-face declarations | @fontsource packages | Handles font-display, variable font axes, proper file paths |
| Command palette search | Custom search modal | shadcn Command + Dialog | Accessible, keyboard-navigable, built on reka-ui Listbox |

**Key insight:** This phase has more UI/design-system work than business logic. The temptation is to hand-roll CSS classes matching the mockups. Instead, override shadcn's CSS variables once, and all components inherit the theme. This is dramatically less work and more maintainable.

## Common Pitfalls

### Pitfall 1: Dark Mode Residue
**What goes wrong:** The existing app.css has a `.dark` block and `@custom-variant dark` declaration. If not removed, dark mode styles leak through browser `prefers-color-scheme`.
**Why it happens:** Laravel starter kit ships with dark mode support by default.
**How to avoid:** Remove `.dark` CSS block entirely, remove `@custom-variant dark`, and remove the `useAppearance` composable's dark mode logic. Set heritage theme as the only theme.
**Warning signs:** Components showing wrong colors when OS is in dark mode.

### Pitfall 2: shadcn Component Overwrite on Install
**What goes wrong:** Running `npx shadcn-vue@latest add` for new components may prompt to overwrite existing customized components (like Button).
**Why it happens:** shadcn registry includes dependencies. Installing `command` may try to re-install `button`.
**How to avoid:** Install new components with `--yes` flag but carefully check which files change. Apply heritage customizations AFTER all components are installed.
**Warning signs:** Previously themed components reverting to defaults.

### Pitfall 3: WorkOS MFA Global vs Per-Role
**What goes wrong:** Enabling MFA globally in WorkOS Dashboard forces ALL users to set up TOTP, not just Super Admin and Accounting.
**Why it happens:** WorkOS AuthKit's MFA toggle is all-or-nothing within an environment/organization.
**How to avoid:** Keep MFA optional in WorkOS. Implement local middleware that checks role after authentication and redirects to MFA enrollment if the role requires it. Store MFA status per-user locally.
**Warning signs:** Regular staff being prompted for TOTP setup.

### Pitfall 4: Audit Log Performance
**What goes wrong:** Logging every CRUD action with before/after diffs on every model creates significant write overhead.
**Why it happens:** spatie/laravel-activitylog logs synchronously by default.
**How to avoid:** Configure queue-based logging for non-critical entries. Add database indexes on `activity_log.created_at`, `activity_log.causer_id`, `activity_log.log_name`. Archive entries older than 12 months.
**Warning signs:** Slow page loads on write-heavy operations.

### Pitfall 5: Font Loading Flash
**What goes wrong:** Fonts load after initial render causing a flash of unstyled text (FOUT).
**Why it happens:** Self-hosted fonts via @fontsource load asynchronously.
**How to avoid:** Import fonts in `app.ts` entry point. Use `font-display: swap` (default in @fontsource). Set fallback fonts in the CSS that approximate the target font metrics.
**Warning signs:** Visible font swap on page load.

### Pitfall 6: Tailwind v4 CSS Variable Syntax
**What goes wrong:** Tailwind v4 uses a different theme configuration syntax than v3. Using `tailwind.config.js` style configuration fails.
**Why it happens:** This project uses Tailwind v4 which uses CSS-based configuration via `@theme` blocks, not JavaScript config files.
**How to avoid:** Define custom colors and design tokens inside `@theme inline { }` blocks in app.css. Use `--color-navy: #0E1F3B;` syntax for Tailwind v4.
**Warning signs:** Custom utility classes like `bg-navy` not generating.

### Pitfall 7: Session-Based Session Monitoring
**What goes wrong:** Active session monitoring queries the `sessions` database table, but the table stores serialized data that's hard to query.
**Why it happens:** Laravel's session table uses payload as longText with serialized PHP data.
**How to avoid:** The sessions table already has `ip_address`, `user_agent`, and `last_activity` columns. Query those directly. For device info, parse `user_agent` on read. Force logout by deleting session rows by user_id.
**Warning signs:** Trying to deserialize session payload for simple metadata.

## Code Examples

### Font Import Pattern (app.ts)
```typescript
// resources/js/app.ts
import '@fontsource-variable/playfair-display';
import '@fontsource-variable/cormorant-garamond';
import '@fontsource-variable/dm-sans';
```

### Tailwind v4 Theme Extension Pattern
```css
/* resources/css/app.css */
@theme inline {
    --font-sans: 'DM Sans', ui-sans-serif, system-ui, sans-serif;
    --font-display: 'Playfair Display', serif;
    --font-editorial: 'Cormorant Garamond', serif;

    /* CF Brand colors as Tailwind utilities */
    --color-navy: #0E1F3B;
    --color-navy-mid: #162847;
    --color-navy-soft: #1E3358;
    --color-gold: #B8924A;
    --color-gold-light: #D4B06A;
    --color-gold-dark: #7A5E2E;
    --color-cream: #FAF7F2;
    --color-cream-mid: #F3EDE2;
    --color-cream-warm: #E8DCC8;
    --color-cf-text: #1A1410;
    --color-cf-muted: #8A7D6B;
    --color-cf-subtle: #C4B9A8;

    /* Semantic */
    --color-success: #166534;
    --color-success-bg: #DCFCE7;
    --color-warning-text: #854D0E;
    --color-warning-bg: #FEF9C3;
    --color-danger-text: #991B1B;
    --color-danger-bg: #FEE2E2;
    --color-info-text: #1E40AF;
    --color-info-bg: #DBEAFE;

    /* Border radius overrides */
    --radius-sm: 6px;
    --radius-md: 10px;
    --radius-lg: 14px;
    --radius-xl: 20px;
}
```

### Role Enum Pattern
```php
// app/Enums/UserRole.php
enum UserRole: string
{
    case SuperAdmin = 'super_admin';
    case EventsCoordinator = 'events_coordinator';
    case FnbManager = 'fnb_manager';
    case AccountingStaff = 'accounting_staff';
    case Staff = 'staff';
    case Client = 'client';

    public function requiresMfa(): bool
    {
        return match ($this) {
            self::SuperAdmin, self::AccountingStaff => true,
            default => false,
        };
    }

    public function label(): string
    {
        return match ($this) {
            self::SuperAdmin => 'Super Admin',
            self::EventsCoordinator => 'Events Coordinator',
            self::FnbManager => 'F&B Manager',
            self::AccountingStaff => 'Accounting Staff',
            self::Staff => 'Staff',
            self::Client => 'Client',
        };
    }
}
```

### Permission Matrix Pattern (Seeder)
```php
// database/seeders/PermissionSeeder.php
// Fixed CRUD matrix -- NOT customizable by Super Admin
$matrix = [
    'super_admin' => ['*' => ['create', 'read', 'update', 'delete']],
    'events_coordinator' => [
        'bookings' => ['create', 'read', 'update'],
        'calendar' => ['read'],
        'beos' => ['create', 'read', 'update'],
        'staff_scheduling' => ['create', 'read', 'update'],
        'clients' => ['create', 'read', 'update'],
        'inquiries' => ['create', 'read', 'update'],
        'venues' => ['read'],
    ],
    'fnb_manager' => [
        'menus' => ['create', 'read', 'update', 'delete'],
        'kitchen' => ['create', 'read', 'update'],
        'pos' => ['create', 'read', 'update'],
        'recipes' => ['create', 'read', 'update', 'delete'],
        'food_costs' => ['create', 'read', 'update'],
    ],
    'accounting_staff' => [
        'billing' => ['create', 'read', 'update'],
        'members' => ['create', 'read', 'update'],
        'cashiering' => ['create', 'read', 'update'],
        'reports' => ['read'],
        'bookings' => ['read'],
    ],
    'staff' => [
        'bookings' => ['read'],  // own assignments only
        'calendar' => ['read'],
    ],
    'client' => [
        'portal' => ['read', 'update'],  // own data only
    ],
];
```

### Venue Migration Pattern
```php
// Venues table
Schema::create('venues', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->decimal('hourly_rate', 10, 2)->default(0);
    $table->decimal('daily_rate', 10, 2)->default(0);
    $table->boolean('is_active')->default(true);
    $table->unsignedInteger('sort_order')->default(0);
    $table->timestamps();
});

// Setup types per venue with capacity
Schema::create('venue_setup_types', function (Blueprint $table) {
    $table->id();
    $table->foreignId('venue_id')->constrained()->cascadeOnDelete();
    $table->string('setup_type');  // Rounds, Classroom, Theatre, Cocktail, Board Meeting
    $table->unsignedInteger('capacity');
    $table->timestamps();
});

// Block-out dates
Schema::create('venue_blockout_dates', function (Blueprint $table) {
    $table->id();
    $table->foreignId('venue_id')->constrained()->cascadeOnDelete();
    $table->date('start_date');
    $table->date('end_date');
    $table->string('reason')->nullable();
    $table->timestamps();
});
```

### Inertia Shared Props for RBAC
```php
// app/Http/Middleware/HandleInertiaRequests.php
public function share(Request $request): array
{
    $user = $request->user();

    return [
        ...parent::share($request),
        'name' => config('app.name'),
        'auth' => [
            'user' => $user,
            'role' => $user?->role?->value,
            'permissions' => $user ? $user->getPermissionsMap() : [],
        ],
        'sidebarOpen' => ! $request->hasCookie('sidebar_state') || $request->cookie('sidebar_state') === 'true',
    ];
}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| tailwind.config.js | @theme inline in CSS (Tailwind v4) | 2025 | No JS config file; CSS-native theme definition |
| Radix Vue primitives | Reka UI primitives | Feb 2025 | shadcn/vue v1 uses reka-ui; already installed in this project |
| Laravel Sanctum + Fortify auth | WorkOS AuthKit | Laravel 12 starter kits | No custom auth forms; hosted auth UI |
| app/Http/Kernel.php middleware | bootstrap/app.php withMiddleware() | Laravel 11+ | Declarative middleware registration |
| $casts property | casts() method | Laravel 11+ | Method-based casting on models |
| .dark CSS variant | Removed (heritage only) | Project decision | Single theme eliminates dark mode complexity |

**Deprecated/outdated in this project context:**
- `app/Http/Kernel.php` -- does not exist in Laravel 12; use `bootstrap/app.php`
- `tailwind.config.js` -- Tailwind v4 uses CSS-based configuration
- `.dark` CSS variant -- must be removed; heritage theme only
- `useAppearance.ts` dark mode toggle logic -- must be simplified to heritage-only

## Open Questions

1. **WorkOS MFA Enrollment Flow**
   - What we know: WorkOS AuthKit handles TOTP enrollment UI automatically when MFA is enabled
   - What's unclear: Exact mechanism to trigger MFA enrollment for specific roles only (since WorkOS MFA is global). Whether the laravel/workos SDK exposes MFA verification status in the authenticated session data.
   - Recommendation: Research the WorkOS authentication response payload during implementation. May need to call WorkOS User Management API to check MFA factors. Worst case, enable MFA globally and handle gracefully for non-required roles.

2. **Audit Log Archive Strategy**
   - What we know: Entries older than 12 months go to a separate archive table
   - What's unclear: Whether to use a scheduled command for archival, or partition the table. Whether archived entries need the same query interface.
   - Recommendation: Use a scheduled artisan command that moves rows to `audit_log_archives` table monthly. Archive table has identical schema. Provide a separate "Archive" tab in the audit log viewer.

3. **Command Palette Search Scope**
   - What we know: Searches users, venues, audit entries in Phase 1
   - What's unclear: Whether search should be server-side (API call) or client-side (search through Inertia shared props)
   - Recommendation: Use server-side search via a dedicated search endpoint. Client-side is too slow for audit entries (could be thousands). Return top 5-10 results per category.

4. **Photo Upload Storage**
   - What we know: Up to 10 images per venue with designated cover photo
   - What's unclear: Whether to use local storage or S3-compatible storage in Phase 1
   - Recommendation: Use local disk storage in Phase 1 (filesystem). The `FILESYSTEM_DISK=local` is already configured. S3 can be swapped later by changing the disk config.

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | Pest PHP v4.4 |
| Config file | phpunit.xml (exists), tests/Pest.php (exists) |
| Quick run command | `php artisan test --compact --filter=testName` |
| Full suite command | `php artisan test --compact` |

### Phase Requirements -> Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| PLAT-02 | Design system CSS variables applied | manual-only | Visual verification against mockups | N/A |
| PLAT-03 | Three layout shells render | feature | `php artisan test --compact --filter=LayoutTest` | Wave 0 |
| PLAT-04 | Admin sidebar 7 module groups | feature | `php artisan test --compact --filter=SidebarTest` | Wave 0 |
| PLAT-05 | Responsive viewports | manual-only | Browser/visual testing | N/A |
| AUTH-01 | User can log in via WorkOS | feature | `php artisan test --compact --filter=AuthenticationTest` | Wave 0 |
| AUTH-02 | MFA enforced for Super Admin / Accounting | feature | `php artisan test --compact --filter=MfaEnforcementTest` | Wave 0 |
| AUTH-03 | Six predefined roles exist | feature | `php artisan test --compact --filter=RoleTest` | Wave 0 |
| AUTH-04 | Permission matrix enforced | feature | `php artisan test --compact --filter=PermissionTest` | Wave 0 |
| AUTH-05 | User CRUD operations | feature | `php artisan test --compact --filter=UserManagementTest` | Wave 0 |
| AUTH-06 | Password policy | manual-only | WorkOS handles; manual verification | N/A |
| AUTH-07 | Session monitoring + force logout | feature | `php artisan test --compact --filter=SessionTest` | Wave 0 |
| AUTH-08 | Client portal login | feature | `php artisan test --compact --filter=ClientAuthTest` | Wave 0 |
| VNUE-01 | Venue profiles CRUD | feature | `php artisan test --compact --filter=VenueTest` | Wave 0 |
| VNUE-02 | Setup types per venue | feature | `php artisan test --compact --filter=VenueSetupTypeTest` | Wave 0 |
| VNUE-03 | Block-out date management | feature | `php artisan test --compact --filter=VenueBlockoutTest` | Wave 0 |
| VNUE-04 | Min pax enforcement | feature | `php artisan test --compact --filter=VenueMinPaxTest` | Wave 0 |
| VNUE-05 | Event type restrictions | feature | `php artisan test --compact --filter=VenueEventTypeTest` | Wave 0 |
| AUDT-01 | CRUD actions recorded | feature | `php artisan test --compact --filter=AuditLogRecordingTest` | Wave 0 |
| AUDT-02 | Non-editable/deletable | unit | `php artisan test --compact --filter=AuditLogImmutabilityTest` | Wave 0 |
| AUDT-03 | Advanced filtering | feature | `php artisan test --compact --filter=AuditLogFilterTest` | Wave 0 |
| AUDT-04 | Suspicious activity detection | feature | `php artisan test --compact --filter=SuspiciousActivityTest` | Wave 0 |
| AUDT-05 | Export to PDF/Excel | feature | `php artisan test --compact --filter=AuditLogExportTest` | Wave 0 |

### Sampling Rate
- **Per task commit:** `php artisan test --compact --filter=<relevant_test>`
- **Per wave merge:** `php artisan test --compact`
- **Phase gate:** Full suite green before `/gsd:verify-work`

### Wave 0 Gaps
- [ ] `tests/Feature/Auth/AuthenticationTest.php` -- covers AUTH-01
- [ ] `tests/Feature/Auth/MfaEnforcementTest.php` -- covers AUTH-02
- [ ] `tests/Feature/Auth/RoleTest.php` -- covers AUTH-03
- [ ] `tests/Feature/Auth/PermissionTest.php` -- covers AUTH-04
- [ ] `tests/Feature/Admin/UserManagementTest.php` -- covers AUTH-05
- [ ] `tests/Feature/Auth/SessionTest.php` -- covers AUTH-07
- [ ] `tests/Feature/Auth/ClientAuthTest.php` -- covers AUTH-08
- [ ] `tests/Feature/Admin/VenueTest.php` -- covers VNUE-01 through VNUE-05
- [ ] `tests/Feature/Admin/AuditLogTest.php` -- covers AUDT-01 through AUDT-05
- [ ] `tests/Feature/Layout/LayoutTest.php` -- covers PLAT-03, PLAT-04
- [ ] `database/factories/VenueFactory.php` -- test data for venues
- [ ] `database/factories/AuditLogFactory.php` -- test data for audit entries (if using custom model)

## Sources

### Primary (HIGH confidence)
- Project CLAUDE.md -- Laravel 12, Inertia v2, WorkOS, Pest 4 conventions and rules
- `docs/CF-BMS-Design-System.md` -- Complete color tokens, typography, spacing, shadows, component CSS
- `docs/CF-BMS-Full-System-Specification.md` -- Module 22 (Venue Config), Module 23 (User & Role Management), Module 24 (Audit Log)
- Existing codebase analysis -- User model, routes/auth.php, bootstrap/app.php, app.css, package.json, composer.json

### Secondary (MEDIUM confidence)
- [WorkOS AuthKit MFA Documentation](https://workos.com/docs/authkit/mfa) -- MFA is global toggle, not per-role
- [WorkOS AuthKit Invitations](https://workos.com/docs/authkit/invitations) -- Programmatic user invitation via API
- [WorkOS Organization Policies](https://workos.com/docs/authkit/organization-policies) -- Per-organization MFA enforcement
- [Spatie laravel-activitylog v4](https://spatie.be/docs/laravel-activitylog/v4/introduction) -- Packagist: v4.12.1, compatible with Laravel 12
- [barryvdh/laravel-dompdf](https://github.com/barryvdh/laravel-dompdf) -- v3.1.1, Laravel 12 compatible
- [maatwebsite/excel](https://packagist.org/packages/maatwebsite/excel) -- v3.1.67, Laravel 12 compatible
- [shadcn/vue Command component](https://www.shadcn-vue.com/docs/changelog) -- Available in registry, built on reka-ui Listbox

### Tertiary (LOW confidence)
- WorkOS per-role MFA enforcement strategy -- inferred from documentation gaps; needs validation during implementation
- vue-command-palette npm package -- v0.2.3, last published 2 years ago; prefer shadcn Command component instead
- Audit log archive partitioning -- recommendation based on general best practices, not Laravel-specific verified docs

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- all packages verified against Packagist/npm registries with Laravel 12 compatibility confirmed
- Architecture: MEDIUM-HIGH -- patterns follow Laravel conventions and project CLAUDE.md rules; RBAC pattern well-established
- Design system: HIGH -- complete token spec from CF-BMS-Design-System.md; shadcn override pattern verified
- WorkOS MFA per-role: MEDIUM -- WorkOS docs confirm no native per-role MFA; local enforcement strategy is sound but implementation details need validation
- Audit log: HIGH -- spatie/laravel-activitylog is well-documented and widely used; immutability pattern is straightforward
- Pitfalls: HIGH -- based on direct codebase inspection and known Tailwind v4 / Laravel 12 patterns

**Research date:** 2026-03-17
**Valid until:** 2026-04-17 (stable stack, no fast-moving dependencies)
