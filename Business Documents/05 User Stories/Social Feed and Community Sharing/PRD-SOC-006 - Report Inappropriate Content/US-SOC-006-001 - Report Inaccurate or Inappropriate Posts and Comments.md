# US-SOC-006-001 — Report Inaccurate or Inappropriate Posts and Comments

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Parent PRD:** `PRD-SOC-006` (`REQ_13`) — Report Inappropriate Content
- **Priority:** Should | **Target Sprint:** Sprint 3
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** report posts or comments containing inaccurate cultural info, spam, or inappropriate content,  
> **So that** Admin can review and keep community information trustworthy.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Submit Report**: Given I tap 'Báo cáo vi phạm' on another user's post or comment, when I select a reason, add optional notes, and tap 'Gửi báo cáo', then a `Pending` report is saved and a confirmation notice appears.
2. **Edge Case — Duplicate Report Prevention (409/400)**: Given I have already reported the same post or comment, when I try to report it again, then the system blocks duplicate submission and informs me.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
