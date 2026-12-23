# US-UAM-001-001 — Member Account Registration

- **Epic:** User and Account Management (`UAM`)
- **Parent PRD:** `PRD-UAM-001` (`REQ_01`) — Account Registration
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** New User (Member)

## User Story
> **As a** New User (Member),  
> **I want to** register an account using my full name, email, and password,  
> **So that** I can share posts, comment, bookmark craft villages, and plan my experience itinerary.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Valid Member Registration**: Given I am on the registration screen after tapping 'Đăng ký' (Register), when I enter a valid Full Name, unique Email, matching Password & Confirm Password (with show/hide toggle), and tap 'Đăng ký', then the system hashes the password, saves the user with role `Member`, displays a success message, and redirects to the Login screen.
2. **Edge Case — Duplicate Email (409/400)**: Given an email that already exists in `users`, when I submit the registration form, then the system rejects the request and displays an inline validation error indicating the email is already registered.
3. **Edge Case — Weak Password or Mismatch (400)**: Given a password that does not meet length/complexity rules or Confirm Password does not match, when I tap 'Đăng ký', then form submission is blocked and field-level error hints are shown.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
