# US-MAP-004-001 — View Craft Village Experience Details

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Parent PRD:** `PRD-MAP-004` (`REQ_07`) — Craft Village Detail Page
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Guest / Member / Artisan

## User Story
> **As a** Guest / Member / Artisan,  
> **I want to** view complete information about a craft village (history, hours, activities, estimated cost, community posts),  
> **So that** I can prepare well for a real-life cultural visit.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Complete Village Profile**: Given I open a craft village detail page, then I see the cover image, name, 'Đã xác thực' badge (if verified), address, region, opening hours, suggested duration, estimated cost, experience activities, and tagged community posts; the village view count increments automatically.
2. **Happy Path — Quick Actions**: Given I am on the detail page, when I tap 'Lập lịch trình với AI', then the AI Trip Planner opens pre-loaded with this village's context; when I tap 'Lưu làng nghề', then it bookmarks the village (or prompts login if Guest).
3. **Edge Case — Non-Commercial Compliance**: Given any village detail page, no shopping cart, retail checkout, or 'Buy Now' button is ever displayed.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
