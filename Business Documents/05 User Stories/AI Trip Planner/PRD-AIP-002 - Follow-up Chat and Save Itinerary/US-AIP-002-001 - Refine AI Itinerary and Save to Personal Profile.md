# US-AIP-002-001 — Refine AI Itinerary and Save to Personal Profile

- **Epic:** AI Trip Planner (`AIP`)
- **Parent PRD:** `PRD-AIP-002` (`REQ_15`) — Follow-up Chat and Save Itinerary
- **Priority:** Should | **Target Sprint:** Sprint 3
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** send follow-up messages to adjust my itinerary and save the final plan to my profile,  
> **So that** I can refine my trip and view or delete it anytime during my actual visit.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Follow-up Refinement**: Given an active AI chat session, when I send a follow-up (e.g., 'Đổi sang đi buổi chiều thôi'), then the backend includes the last 3–5 messages as context and returns an updated itinerary.
2. **Happy Path — Save & Manage Itinerary**: Given an AI itinerary response, when I tap 'Lưu lịch trình này', then it is saved to 'Lịch trình của tôi' in my profile where I can view or delete it.
3. **Edge Case — Data Isolation (403)**: Given another user's session or itinerary ID, access is denied so each user only views their own history and saved plans.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
