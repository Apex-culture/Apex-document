# US-UAM-003-001 — View Personal Profile and Tabs

- **Epic:** User and Account Management (`UAM`)
- **Parent PRD:** `PRD-UAM-003` (`REQ_03`) — Personal Profile Management
- **Priority:** Should | **Target Sprint:** Sprint 1
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** view my personal profile with my authored posts and saved villages,  
> **So that** I can quickly revisit my contributions and bookmarked destinations.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Profile & Verification Badge**: Given I am signed in, when I open 'Hồ sơ cá nhân', then I see my Avatar, Name, Bio, the 'Nghệ nhân xác thực' badge (if verified Artisan), and the two tabs 'Bài viết của tôi' and 'Đã lưu'.
2. **Edge Case — Empty Tabs**: Given I have not published posts or saved any villages yet, when I switch tabs, then a friendly Empty state with a call-to-action to explore or create a post is shown.
3. **Edge Case — Guest Access (401)**: Given I am a Guest, when I open Profile, then I see a prompt to sign in instead of user-specific data.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
