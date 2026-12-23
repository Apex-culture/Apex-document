# US-SOC-003-001 — Edit and Delete Own Posts

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Parent PRD:** `PRD-SOC-003` (`REQ_10`) — Manage My Posts
- **Priority:** Must | **Target Sprint:** Sprint 2
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** view my posts by status, edit published posts, see hidden reasons, and delete my posts,  
> **So that** I can keep my shared stories accurate and manage my content.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Edit Published Post**: Given I open 'Bài viết của tôi' and edit a `Published` post, when I save changes, then the feed updates immediately with the 'Đã chỉnh sửa' badge without requiring re-approval.
2. **Happy Path — View Hidden Reason & Delete**: Given a post was hidden by Admin for a violation, then the reason is clearly displayed; when I tap Delete on any of my posts and confirm in the dialog, then the post is removed.
3. **Edge Case — Unauthorized Edit/Delete (403)**: Given another user's post ID, any attempt to edit or delete returns HTTP 403 Forbidden.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
