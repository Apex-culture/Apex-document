# PRD-CMS-001 — Account and Artisan Verification Management

- **Epic:** Content Management (`CMS`)
- **Requirement ID:** `REQ_16`
- **Target Roles:** Admin
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Enable Admins to search/filter users, approve upgrades to 'Artisan (Đã xác thực)' based on submitted verification docs, and lock/unlock violating accounts.

### Success Metrics (KPIs)
- Zero self-lockout or self-deletion by Admin
- 100% auditability of role/status changes

## 2. Scope
### In-Scope
- User table with Email, Role (`Member`/`Artisan`/`Admin`), Status, Created Date
- Search by name/email and filter by role
- Approve upgrade to 'Artisan (Đã xác thực)' or Lock/Unlock account

### Out-of-Scope
- Bulk CSV user import

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-CMS-001-001` — Manage Users and Approve Artisan Verification](../../05%20User%20Stories/Content%20Management/PRD-CMS-001%20-%20Account%20and%20Artisan%20Verification%20Management/US-CMS-001-001%20-%20Manage%20Users%20and%20Approve%20Artisan%20Verification.md)
