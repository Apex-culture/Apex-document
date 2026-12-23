# US-UAM-002-002 — User Sign Out

- **Epic:** User and Account Management (`UAM`)
- **Parent PRD:** `PRD-UAM-002` (`REQ_02`) — Login and Logout
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Authenticated User (Member, Artisan, Admin)

## User Story
> **As a** Authenticated User (Member, Artisan, Admin),  
> **I want to** sign out securely when I finish using the application,  
> **So that** my account and personal session remain protected.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Sign Out**: Given I am signed in, when I tap 'Đăng xuất' (Sign Out), then the system clears the active session/JWT token, resets user state to Guest, and redirects to the Home page.
2. **Edge Case — Post-Logout Protected Action (401)**: Given I have signed out, when I attempt to access a protected route or action, then the system blocks access and prompts me to sign in again.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
