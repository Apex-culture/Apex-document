# PRD-UAM-001 — Account Registration

- **Epic:** User and Account Management (`UAM`)
- **Requirement ID:** `REQ_01`
- **Target Roles:** Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow new users to register as a Member (email, full name, password) or as an Artisan / Craft Village Representative (with phone number, craft village type, and business household registration image for Admin verification).

### Success Metrics (KPIs)
- Registration completion rate >= 85% for valid inputs
- Zero plaintext passwords stored (bcrypt/argon2 hash)
- 100% of Artisan verification requests flagged as Pending Admin Review

## 2. Scope
### In-Scope
- Member registration form (Full Name, Email, Password, Confirm Password, show/hide password toggle)
- Optional toggle 'I am a Craft Village Representative / Artisan' revealing Phone Number, Craft Type, and Business Household Registration image upload
- Duplicate email check, password hashing, and redirect to Sign In on success

### Out-of-Scope
- OAuth / Social login (Google, Facebook)
- Automated OCR verification of business registration documents

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-UAM-001-001` — Member Account Registration](../../05%20User%20Stories/User%20and%20Account%20Management/PRD-UAM-001%20-%20Account%20Registration/US-UAM-001-001%20-%20Member%20Account%20Registration.md)
- [`US-UAM-001-002` — Artisan Account Registration with Verification](../../05%20User%20Stories/User%20and%20Account%20Management/PRD-UAM-001%20-%20Account%20Registration/US-UAM-001-002%20-%20Artisan%20Account%20Registration%20with%20Verification.md)
