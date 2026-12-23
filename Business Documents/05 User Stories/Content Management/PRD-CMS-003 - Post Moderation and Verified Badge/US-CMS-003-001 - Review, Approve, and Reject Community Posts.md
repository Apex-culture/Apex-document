# US-CMS-003-001 — Review, Approve, and Reject Community Posts

- **Epic:** Content Management (`CMS`)
- **Parent PRD:** `PRD-CMS-003` (`REQ_18`) — Post Moderation and Verified Badge
- **Priority:** Must | **Target Sprint:** Sprint 2
- **Actor / Role:** Admin

## User Story
> **As a** Admin,  
> **I want to** inspect pending posts and their evidence, approve them with an optional verified badge, or reject with a reason,  
> **So that** only accurate and respectful cultural content is published.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Approve with Verified Badge**: Given a `Pending` post with valid evidence, when I click 'Phê duyệt' (optionally enabling 'Đã xác thực thông tin'), then the post status becomes `Published` and appears on the public feed.
2. **Happy Path — Reject with Reason**: Given a post that fails verification, when I click 'Từ chối' and enter a reason, then the post is rejected and the author sees the reason.
3. **Edge Case — Reject Without Reason (400)**: Given I click 'Từ chối' with an empty reason field, then the system blocks submission and requires a reason.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
