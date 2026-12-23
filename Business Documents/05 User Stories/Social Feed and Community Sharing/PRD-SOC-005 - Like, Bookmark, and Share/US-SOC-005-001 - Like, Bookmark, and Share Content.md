# US-SOC-005-001 — Like, Bookmark, and Share Content

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Parent PRD:** `PRD-SOC-005` (`REQ_12`) — Like, Bookmark, and Share
- **Priority:** Should | **Target Sprint:** Sprint 1
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** like, bookmark, and share craft village posts,  
> **So that** I can save favorite places for later and share links with friends.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Like & Bookmark**: Given I am signed in, when I tap Like, the like count updates in the database; when I tap Bookmark, the item is added to/removed from my 'Đã lưu' tab.
2. **Happy Path — Share Link**: Given any post, when I tap Share, the link is copied to clipboard and a 'Đã sao chép liên kết' message is shown.
3. **Edge Case — Guest Like/Bookmark (401)**: Given I am a Guest, when I tap Like or Bookmark, the system prompts me to sign in.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
