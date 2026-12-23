# US-CMS-002-001 — Create, Update, and Soft-Hide Craft Villages

- **Epic:** Content Management (`CMS`)
- **Parent PRD:** `PRD-CMS-002` (`REQ_17`) — Craft Village Data Management
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Admin

## User Story
> **As a** Admin,  
> **I want to** add, edit, and soft-hide craft village profiles with coordinates and experience details,  
> **So that** the interactive map and AI Trip Planner always have accurate, verified data.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Save & Sync**: Given I add or edit a craft village with valid Lat/Lng and required fields, when I save, then the data updates immediately on the Interactive Map (`REQ_06`) and AI Trip Planner (`REQ_14`).
2. **Happy Path — Soft Delete**: Given a village with linked community posts, when I remove/hide it, then the system performs a soft delete (hides it) instead of hard deletion.
3. **Edge Case — Invalid Coordinates (400)**: Given out-of-range Latitude/Longitude or missing required fields, then saving is blocked with validation errors.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
