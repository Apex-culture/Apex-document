# PRD-CMS-004 — Community Report Resolution

- **Epic:** Content Management (`CMS`)
- **Requirement ID:** `REQ_19`
- **Target Roles:** Admin
- **Priority:** Should | **Sprint:** Sprint 3
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow Admins to inspect community reports on posts/comments and either hide/remove violating content (`Resolved`) or dismiss the report (`Dismissed`).

### Success Metrics (KPIs)
- Violating content hidden from user UI immediately upon resolution

## 2. Scope
### In-Scope
- 'Quản lý Báo cáo' table showing target type (Post/Comment), reason, reporter, and status (`Pending`/`Resolved`/`Dismissed`)
- Direct view of reported content + actions: Hide/Remove content or Dismiss report

### Out-of-Scope
- Automated user suspension rules engine

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-CMS-004-001` — Review and Resolve Community Reports](../../05%20User%20Stories/Content%20Management/PRD-CMS-004%20-%20Community%20Report%20Resolution/US-CMS-004-001%20-%20Review%20and%20Resolve%20Community%20Reports.md)
