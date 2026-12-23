# PRD-SOC-004 — Post and Village Comments

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Requirement ID:** `REQ_11`
- **Target Roles:** Member, Artisan, Guest
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Enable signed-in users to write, edit, and delete their comments on posts/villages, while Guests can read comments and see a sign-in prompt.

### Success Metrics (KPIs)
- New comments appear immediately with accurate total count
- Guests cannot post comments

## 2. Scope
### In-Scope
- Comments section showing total count, comment list, and new comment input
- Create, edit, and delete own comments
- Guest read-only view with 'Đăng nhập để bình luận' prompt + 'Báo cáo vi phạm' on others' comments

### Out-of-Scope
- Nested multi-level threaded replies beyond 1 level

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-SOC-004-001` — Comment on Posts and Manage Own Comments](../../05%20User%20Stories/Social%20Feed%20and%20Community%20Sharing/PRD-SOC-004%20-%20Post%20and%20Village%20Comments/US-SOC-004-001%20-%20Comment%20on%20Posts%20and%20Manage%20Own%20Comments.md)
