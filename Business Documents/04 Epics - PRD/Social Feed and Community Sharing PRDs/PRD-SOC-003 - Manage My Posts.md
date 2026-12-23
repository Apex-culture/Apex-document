# PRD-SOC-003 — Manage My Posts

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Requirement ID:** `REQ_10`
- **Target Roles:** Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 2
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow authors to view their posts by status (Draft, Published, Hidden), edit published posts directly (with 'Đã chỉnh sửa' label), view violation reasons if hidden, and delete their own posts.

### Success Metrics (KPIs)
- Authors can only edit/delete their own posts (strict ownership check)
- Zero accidental deletions (confirmation modal required)

## 2. Scope
### In-Scope
- 'Bài viết của tôi' list with status badges (`Draft`, `Published`, `Hidden`)
- Edit content/media of `Published` posts directly with 'Đã chỉnh sửa' label
- Display Admin moderation reason on `Hidden` posts
- Delete own post with confirmation dialog

### Out-of-Scope
- Full revision history diff viewer

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-SOC-003-001` — Edit and Delete Own Posts](../../05%20User%20Stories/Social%20Feed%20and%20Community%20Sharing/PRD-SOC-003%20-%20Manage%20My%20Posts/US-SOC-003-001%20-%20Edit%20and%20Delete%20Own%20Posts.md)
