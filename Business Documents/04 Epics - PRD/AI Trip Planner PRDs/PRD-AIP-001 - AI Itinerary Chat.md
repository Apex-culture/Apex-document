# PRD-AIP-001 — AI Itinerary Chat

- **Epic:** AI Trip Planner (`AIP`)
- **Requirement ID:** `REQ_14`
- **Target Roles:** Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 3
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Provide an AI Trip Planner chatbot that parses user needs (village/region, days, budget), queries real `craft_villages` data from the Database (address, hours, activities, cost), and generates a Morning/Noon/Afternoon schedule with links to village details.

### Success Metrics (KPIs)
- 100% of recommended villages grounded in Database records (no hallucinated venues)
- Clear typing indicator and polite fallback when a village is not yet in DB

## 2. Scope
### In-Scope
- 'AI Lập lịch trình' chat entry on main UI and 'Lập plan đi nơi này' on Village Detail
- Quick prompt chips (e.g., 1-day Thanh Ha pottery plan, 2 Central villages weekend)
- Database-grounded AI generation (Morning / Noon / Afternoon) with village detail links

### Out-of-Scope
- Real-time flight/hotel booking API integration

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-AIP-001-001` — Generate Database-Grounded Craft Village Itinerary via AI Chat](../../05%20User%20Stories/AI%20Trip%20Planner/PRD-AIP-001%20-%20AI%20Itinerary%20Chat/US-AIP-001-001%20-%20Generate%20Database-Grounded%20Craft%20Village%20Itinerary%20via%20AI%20Chat.md)
