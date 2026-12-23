# US-CMS-001-001 — Manage Users and Approve Artisan Verification

- **Epic:** Content Management (`CMS`)
- **Parent PRD:** `PRD-CMS-001` (`REQ_16`) — Account and Artisan Verification Management
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Admin

## User Story
> **As a** Admin,  
> **I want to** search/filter users, approve Artisan verification requests, and lock/unlock violating accounts,  
> **So that** only legitimate artisans receive verified status and platform safety is maintained.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Approve Artisan & Lock/Unlock**: Given I am in CMS 'Quản lý người dùng', when I review a pending Artisan request and click Approve, the user's role updates to `Artisan (Đã xác thực)`; when I lock/unlock a violating user, their status updates immediately.
2. **Edge Case — Self-Protection Rule (400/403)**: Given my own Admin account row, the system prevents me from locking or deleting my own account.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
