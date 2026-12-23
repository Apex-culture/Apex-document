# US-SOC-002-001 — Create and Submit Craft Village Post with Evidence

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Parent PRD:** `PRD-SOC-002` (`REQ_09`) — Create Experience Post with Evidence
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** create a post with photos/videos and attach real-world evidence/references,  
> **So that** Admin can verify cultural accuracy before publishing.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Submit for Review**: Given I am signed in and tap 'Tạo bài viết mới', when I fill Title, select/propose a Village & Region, write Content, upload media, provide 'Nguồn tham khảo / Minh chứng thực tế', and tap 'Gửi duyệt', then the post is saved with status `Pending` and visible in my profile.
2. **Happy Path — Save Draft**: Given I am composing a post, when I tap 'Lưu nháp', then the post is saved with status `Draft` without entering the moderation queue.
3. **Edge Case — Missing Required Fields or Guest (400/401)**: Given missing title/content/evidence or an unauthenticated user, then submission is blocked with clear validation or login prompt.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
