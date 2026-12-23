# PRD-CMS-003 — Post Moderation and Verified Badge

- **Epic:** Content Management (`CMS`)
- **Requirement ID:** `REQ_18`
- **Target Roles:** Admin
- **Priority:** Must | **Sprint:** Sprint 2
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow Admins to review `Pending` posts with author-provided evidence, approve them (optionally toggling 'Đã xác thực thông tin'), or reject them with a mandatory reason.

### Success Metrics (KPIs)
- Zero posts published without Admin review
- 100% of rejected posts include a clear author-facing reason

## 2. Scope
### In-Scope
- 'Kiểm duyệt bài viết' queue listing `Pending` posts and field evidence
- Approve action with optional 'Đã xác thực thông tin' (Verified Badge) toggle -> transitions to `Published`
- Reject action requiring a mandatory rejection reason sent to the author

### Out-of-Scope
- Automated external fact-checking APIs

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-CMS-003-001` — Review, Approve, and Reject Community Posts](../../05%20User%20Stories/Content%20Management/PRD-CMS-003%20-%20Post%20Moderation%20and%20Verified%20Badge/US-CMS-003-001%20-%20Review,%20Approve,%20and%20Reject%20Community%20Posts.md)
