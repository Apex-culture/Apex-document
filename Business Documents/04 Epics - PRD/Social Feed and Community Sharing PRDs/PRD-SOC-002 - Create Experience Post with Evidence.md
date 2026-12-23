# PRD-SOC-002 — Create Experience Post with Evidence

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Requirement ID:** `REQ_09`
- **Target Roles:** Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow signed-in Members and Artisans to create posts with media and attach real-world reference/evidence for Admin verification.

### Success Metrics (KPIs)
- 100% of submitted posts include evidence/reference metadata before review
- Clear status tracking (`Draft` / `Pending`)

## 2. Scope
### In-Scope
- Post creation form: Title, Related Village (or propose new village + Region), Content, Photo/Video upload
- 'Nguồn tham khảo / Minh chứng thực tế' (Reference / Field Evidence: real photo, interviewed artisan name, or source link)
- 'Lưu nháp' (Save Draft) and 'Gửi duyệt' (Submit for Review) actions

### Out-of-Scope
- Auto-publishing unverified Member posts without moderation

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-SOC-002-001` — Create and Submit Craft Village Post with Evidence](../../05%20User%20Stories/Social%20Feed%20and%20Community%20Sharing/PRD-SOC-002%20-%20Create%20Experience%20Post%20with%20Evidence/US-SOC-002-001%20-%20Create%20and%20Submit%20Craft%20Village%20Post%20with%20Evidence.md)
