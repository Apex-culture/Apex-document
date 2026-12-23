# US-SOC-001-001 — Browse Community Social Feed

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Parent PRD:** `PRD-SOC-001` (`REQ_08`) — Community Social Feed
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Guest / Member / Artisan

## User Story
> **As a** Guest / Member / Artisan,  
> **I want to** browse a social feed of published craft village stories, photos, and experiences,  
> **So that** I can learn from real visits and authentic artisan stories.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Feed Display & Pagination**: Given I open the Home/Feed view, then published posts appear sorted by newest/featured, each showing author (with 'Nghệ nhân' badge if applicable), timestamp, village & region tags, title, media, like count, and comment count, with smooth Load More pagination.
2. **Happy Path — Open Post Detail**: Given a post card in the feed, when I tap it, then the full post detail view opens.
3. **Edge Case — Empty or Offline Feed**: Given no published posts match or network fails, then an Empty or Error state with Retry is displayed.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
