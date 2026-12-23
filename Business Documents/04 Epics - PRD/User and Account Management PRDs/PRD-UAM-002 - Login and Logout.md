# PRD-UAM-002 — Login and Logout

- **Epic:** User and Account Management (`UAM`)
- **Requirement ID:** `REQ_02`
- **Target Roles:** Member, Artisan, Admin
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow registered users (Member, Artisan, Admin) to sign in with email and password, route to their role-appropriate home screen, and sign out safely.

### Success Metrics (KPIs)
- Login response time < 1.5s
- 100% role-based route redirection accuracy
- Complete token/session invalidation on Sign Out

## 2. Scope
### In-Scope
- Email & Password login form with show/hide password toggle
- Role-based redirect (Home for Member/Artisan, Admin CMS for Admin)
- Top-bar display of user name and 'Đăng xuất' (Sign Out) action

### Out-of-Scope
- Two-factor authentication (2FA)
- Biometric login (FaceID / Fingerprint)

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-UAM-002-001` — User Sign In](../../05%20User%20Stories/User%20and%20Account%20Management/PRD-UAM-002%20-%20Login%20and%20Logout/US-UAM-002-001%20-%20User%20Sign%20In.md)
- [`US-UAM-002-002` — User Sign Out](../../05%20User%20Stories/User%20and%20Account%20Management/PRD-UAM-002%20-%20Login%20and%20Logout/US-UAM-002-002%20-%20User%20Sign%20Out.md)
