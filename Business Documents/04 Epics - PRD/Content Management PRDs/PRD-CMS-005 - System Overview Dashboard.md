# PRD-CMS-005 — System Overview Dashboard

- **Epic:** Content Management (`CMS`)
- **Requirement ID:** `REQ_20`
- **Target Roles:** Admin
- **Priority:** Should | **Sprint:** Sprint 3
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Display real-time CMS operational metrics: total villages (by North/Central/South), total users, total posts (Published/Pending), unresolved reports, and Top 5 villages by views and posts.

### Success Metrics (KPIs)
- Dashboard metrics load directly from Database on page load

## 2. Scope
### In-Scope
- KPI cards: Total Villages (North/Central/South breakdown), Total Users, Total Posts (Published/Pending), Pending Reports
- Top 5 Craft Villages by views and shared posts

### Out-of-Scope
- Exporting PDF/Excel financial reports

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-CMS-005-001` — View CMS System Overview Metrics](../../05%20User%20Stories/Content%20Management/PRD-CMS-005%20-%20System%20Overview%20Dashboard/US-CMS-005-001%20-%20View%20CMS%20System%20Overview%20Metrics.md)
