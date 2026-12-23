# US-MAP-002-001 — Filter Villages and Posts by Region and Craft Type

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Parent PRD:** `PRD-MAP-002` (`REQ_05`) — Region and Craft Type Filtering
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Guest / Member / Artisan

## User Story
> **As a** Guest / Member / Artisan,  
> **I want to** filter craft villages and posts by Region (North, Central, South) and Craft Type simultaneously,  
> **So that** I can narrow down destinations matching my travel area and craft interests.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Multi-Criteria Filtering & Auto-Pan**: Given I select a Region (e.g., 'Miền Trung') and/or Craft Type (e.g., 'Gốm'), when applied, then both the post/village list and map markers update synchronously and the map auto-pans/zooms to that region.
2. **Happy Path — Clear Filters**: Given active filters are applied, when I tap 'Xóa bộ lọc', then all default published villages and markers are restored.
3. **Edge Case — Combined Filter Yields No Results**: Given a combination of Region and Craft Type with no matching villages, then an Empty state with 'Xóa bộ lọc' CTA is displayed.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
