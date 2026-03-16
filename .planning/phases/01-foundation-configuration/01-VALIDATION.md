---
phase: 1
slug: foundation-configuration
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-17
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Pest 4.x (PHP) + Vitest (TypeScript/Vue) |
| **Config file** | `phpunit.xml` (Pest), `vite.config.ts` (Vitest) |
| **Quick run command** | `php artisan test --compact --filter={TestName}` |
| **Full suite command** | `php artisan test --compact` |
| **Estimated runtime** | ~30 seconds |

---

## Sampling Rate

- **After every task commit:** Run `php artisan test --compact --filter={relevant}`
- **After every plan wave:** Run `php artisan test --compact`
- **Before `/gsd:verify-work`:** Full suite must be green
- **Max feedback latency:** 30 seconds

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| Populated during planning | - | - | - | - | - | - | pending |

*Status: pending / green / red / flaky*

---

## Wave 0 Requirements

- [ ] Pest test infrastructure verified (already installed)
- [ ] Test database configured for feature tests
- [ ] Factories for User, Role, Venue, AuditLog models

*Existing Pest infrastructure covers base requirements. Wave 0 adds model factories and test DB config.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Heritage design system visual match | PLAT-02 | Pixel-accuracy requires visual inspection | Compare rendered pages against HTML mockups at 1920px, 1366px, 768px |
| Sidebar collapse on tablet | PLAT-05 | Responsive behavior requires browser viewport | Resize browser to 768px, verify icon-only rail |
| WorkOS AuthKit login flow | AUTH-01 | External OAuth redirect | Click login, verify WorkOS redirect, complete auth, verify redirect back |
| WorkOS MFA enrollment | AUTH-02 | External TOTP setup | Login as Super Admin, verify MFA challenge appears |

---

## Validation Sign-Off

- [ ] All tasks have automated verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 30s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
