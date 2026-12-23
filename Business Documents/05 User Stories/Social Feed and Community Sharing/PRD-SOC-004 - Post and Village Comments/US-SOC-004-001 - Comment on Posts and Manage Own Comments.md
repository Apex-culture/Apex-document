# US-SOC-004-001 — Comment on Posts and Manage Own Comments

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Parent PRD:** `PRD-SOC-004` (`REQ_11`) — Post and Village Comments
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Member / Artisan / Guest

## User Story
> **As a** Member / Artisan / Guest,  
> **I want to** read, write, edit, and delete comments on craft village posts,  
> **So that** I can ask travel questions and share feedback with the community.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Post, Edit & Delete Comment**: Given I am signed in on a post detail page, when I enter a non-empty comment within character limits and tap 'Gửi', then it saves to `comments` and appears immediately; I can also edit or delete my own comments.
2. **Happy Path — Guest Read-Only**: Given I am a Guest, when viewing the comments section, then I can read existing comments and see a 'Đăng nhập để bình luận' prompt instead of an active submit action.
3. **Edge Case — Empty or Over-Limit Comment (400)**: Given an empty comment or text exceeding the max length, when tapping 'Gửi', then submission is blocked with a validation hint.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
