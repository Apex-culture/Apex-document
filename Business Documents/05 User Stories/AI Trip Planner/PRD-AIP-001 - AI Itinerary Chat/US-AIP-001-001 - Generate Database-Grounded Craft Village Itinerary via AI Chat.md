# US-AIP-001-001 — Generate Database-Grounded Craft Village Itinerary via AI Chat

- **Epic:** AI Trip Planner (`AIP`)
- **Parent PRD:** `PRD-AIP-001` (`REQ_14`) — AI Itinerary Chat
- **Priority:** Must | **Target Sprint:** Sprint 3
- **Actor / Role:** Member / Artisan

## User Story
> **As a** Member / Artisan,  
> **I want to** chat my preferences (village/region, duration, budget) to the AI Trip Planner,  
> **So that** I receive a realistic Morning/Noon/Afternoon itinerary grounded in verified database records.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Generate Itinerary**: Given I open 'AI Lập lịch trình' (or tap 'Lập plan đi nơi này' on a village) and send a valid prompt, then a typing indicator appears, Backend queries `craft_villages` (address, hours, activities, cost), and the AI returns a structured Morning/Noon/Afternoon schedule with clickable links to each village detail page.
2. **Happy Path — Quick Prompts**: Given I tap a suggested quick prompt chip, then it populates or submits the query immediately.
3. **Edge Case — Village Not in Database & Empty Input**: Given an empty/over-limit message, submission is blocked; given a village not yet in `craft_villages`, the AI responds politely and suggests available craft villages from the database.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
