# US-UAM-002-001 — User Sign In

- **Epic:** User and Account Management (`UAM`)
- **Parent PRD:** `PRD-UAM-002` (`REQ_02`) — Login and Logout
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Registered User (Member, Artisan, Admin)

## User Story
> **As a** Registered User (Member, Artisan, Admin),  
> **I want to** sign in with my email and password,  
> **So that** I can access system features according to my assigned role permissions.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Member / Artisan Sign In**: Given valid credentials for a `Member` or `Artisan`, when I tap 'Log in', then the system verifies the hashed password, issues a session/JWT, displays my name and 'Đăng xuất' button in the header, and redirects to Home.
2. **Happy Path — Admin Sign In**: Given valid credentials for an `Admin`, when I tap 'Log in', then the system redirects directly to the Admin CMS Dashboard.
3. **Edge Case — Invalid Credentials or Locked Account (401/403)**: Given a wrong email/password or a locked account, when I tap 'Log in', then the system denies access and shows a clear authentication error message.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
