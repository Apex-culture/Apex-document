# US-UAM-003-002 — Update Personal Profile

- **Epic:** User and Account Management (`UAM`)
- **Parent PRD:** `PRD-UAM-003` (`REQ_03`) — Personal Profile Management
- **Priority:** Should | **Target Sprint:** Sprint 1
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** edit my display name, avatar, and short bio,  
> **So that** my public profile accurately reflects my identity and craft background.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Save Profile Changes**: Given I am editing my profile, when I update my display name, avatar, or short bio and tap 'Lưu thay đổi', then the database is updated and a success notification is displayed.
2. **Edge Case — Blank Display Name (400)**: Given I clear the display name field and tap 'Lưu thay đổi', then the system blocks saving and shows a validation message.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
