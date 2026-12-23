# PRD-AIP-002 — Follow-up Chat and Save Itinerary

- **Epic:** AI Trip Planner (`AIP`)
- **Requirement ID:** `REQ_15`
- **Target Roles:** Member, Artisan
- **Priority:** Should | **Sprint:** Sprint 3
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Persist chat session history so users can refine itineraries with follow-up messages (sending 3–5 recent messages as context) and save favorite itineraries to 'Lịch trình của tôi'.

### Success Metrics (KPIs)
- Context window of 3–5 recent messages passed accurately
- Strict user-level isolation for chat history and saved itineraries

## 2. Scope
### In-Scope
- Session chat history persisted in Database; 3–5 recent messages sent for follow-up refinement
- 'Lưu lịch trình này' button below AI itinerary responses
- 'Lịch trình của tôi' section in Profile to view or delete saved plans

### Out-of-Scope
- Collaborative multi-user itinerary editing

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-AIP-002-001` — Refine AI Itinerary and Save to Personal Profile](../../05%20User%20Stories/AI%20Trip%20Planner/PRD-AIP-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AIP-002-001%20-%20Refine%20AI%20Itinerary%20and%20Save%20to%20Personal%20Profile.md)
