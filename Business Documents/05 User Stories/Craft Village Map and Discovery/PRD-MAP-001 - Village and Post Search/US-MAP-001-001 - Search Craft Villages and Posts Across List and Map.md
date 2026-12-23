# US-MAP-001-001 — Search Craft Villages and Posts Across List and Map

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Parent PRD:** `PRD-MAP-001` (`REQ_04`) — Village and Post Search
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Guest / Member / Artisan

## User Story
> **As a** Guest / Member / Artisan,  
> **I want to** search craft villages and posts by keyword (village name, craft product, or province/city),  
> **So that** I can quickly find relevant cultural destinations in both List and Map views.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Autocomplete & Synced Search**: Given I type a keyword (e.g., 'Gốm Thanh Hà', 'Đà Nẵng', 'Nón lá') into the search bar, then autocomplete suggests matching villages/posts; when I submit the search, both the List view and Map markers update to show only matching published items.
2. **Edge Case — No Search Results (Empty State)**: Given a keyword with zero matches, when search completes, then the UI displays a clear empty message and suggests featured craft villages.
3. **Edge Case — Vietnamese Diacritics**: Given a user types without Vietnamese accents (e.g., 'gom thanh ha'), when searching, then matching villages like 'Gốm Thanh Hà' are still returned.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
