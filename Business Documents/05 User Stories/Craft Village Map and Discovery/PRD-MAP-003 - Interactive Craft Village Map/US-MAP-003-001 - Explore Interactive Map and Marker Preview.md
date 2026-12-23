# US-MAP-003-001 — Explore Interactive Map and Marker Preview

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Parent PRD:** `PRD-MAP-003` (`REQ_06`) — Interactive Craft Village Map
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Guest / Member / Artisan

## User Story
> **As a** Guest / Member / Artisan,  
> **I want to** view traditional craft villages on an interactive Vietnam map and tap markers for quick details,  
> **So that** I can visually discover locations and open their full profile.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Map & Marker Preview**: Given I open the Map screen, then all approved craft villages appear at their coordinates with smooth zoom/pan; when I tap a marker, a quick info card appears showing Name, Region, Province/City, Thumbnail, suggested cost/duration, and a 'Xem chi tiết' button.
2. **Happy Path — Navigate to Detail**: Given the marker preview card is open, when I tap 'Xem chi tiết', then the app navigates to that village's detail page.
3. **Edge Case — Map Load Failure**: Given a network or data error while loading markers, then an Error state with a 'Retry' button is displayed.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
