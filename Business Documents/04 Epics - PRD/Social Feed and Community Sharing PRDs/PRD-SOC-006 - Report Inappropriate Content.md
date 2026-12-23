# PRD-SOC-006 — Report Inappropriate Content

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Requirement ID:** `REQ_13`
- **Target Roles:** Member, Artisan
- **Priority:** Should | **Sprint:** Sprint 3
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow signed-in users to report inaccurate cultural info, spam, inappropriate language, or copyright violations on posts and comments, preventing duplicate reports by the same user.

### Success Metrics (KPIs)
- Zero duplicate reports from the same user on the same target
- 100% of submitted reports enter `Pending` queue for Admin

## 2. Scope
### In-Scope
- 'Báo cáo vi phạm' (Report) button on other users' posts and comments
- Reason modal: Inaccurate village info, Spam/Ads, Inappropriate language, Copyright violation + optional notes
- Save to `reports` table with `Pending` status and duplicate-report prevention

### Out-of-Scope
- Automated AI auto-takedown without Admin review

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-SOC-006-001` — Report Inaccurate or Inappropriate Posts and Comments](../../05%20User%20Stories/Social%20Feed%20and%20Community%20Sharing/PRD-SOC-006%20-%20Report%20Inappropriate%20Content/US-SOC-006-001%20-%20Report%20Inaccurate%20or%20Inappropriate%20Posts%20and%20Comments.md)
