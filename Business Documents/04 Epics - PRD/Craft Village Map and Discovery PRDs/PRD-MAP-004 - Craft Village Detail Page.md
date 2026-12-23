# PRD-MAP-004 — Craft Village Detail Page

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Requirement ID:** `REQ_07`
- **Target Roles:** Guest, Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Provide complete cultural and practical experience details for a craft village (history, address, opening hours, activities, estimated cost, community reviews), quick actions for AI Trip Planner and Bookmark, and view count tracking.

### Success Metrics (KPIs)
- Page load < 2s
- View counter increments accurately on visit
- 100% compliance with non-commercial guidelines (no e-commerce)

## 2. Scope
### In-Scope
- Cover photo, Village Name, 'Đã xác thực' badge, Address, Region, Opening Hours, Suggested Duration, Estimated Cost, and Experience Activities
- Quick action buttons: 'Lập lịch trình với AI' (opens AI Chatbot with village context) and 'Lưu làng nghề' (Bookmark)
- Community shared posts/photos tagged with the village + automatic view count increment

### Out-of-Scope
- Direct ticket booking or online payment

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-MAP-004-001` — View Craft Village Experience Details](../../05%20User%20Stories/Craft%20Village%20Map%20and%20Discovery/PRD-MAP-004%20-%20Craft%20Village%20Detail%20Page/US-MAP-004-001%20-%20View%20Craft%20Village%20Experience%20Details.md)
