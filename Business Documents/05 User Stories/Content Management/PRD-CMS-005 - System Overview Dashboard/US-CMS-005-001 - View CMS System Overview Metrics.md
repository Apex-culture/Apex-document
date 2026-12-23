# US-CMS-005-001 — View CMS System Overview Metrics

- **Epic:** Content Management (`CMS`)
- **Parent PRD:** `PRD-CMS-005` (`REQ_20`) — System Overview Dashboard
- **Priority:** Should | **Target Sprint:** Sprint 3
- **Actor / Role:** Admin

## User Story
> **As a** Admin,  
> **I want to** view an overview dashboard of villages, users, posts, pending reports, and top 5 villages,  
> **So that** I can monitor platform operations and moderation workload at a glance.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Live Metrics & Top 5**: Given I open the CMS Dashboard, then I see accurate database counts for Villages (North/Central/South), Users, Posts (Published/Pending), Unresolved Reports, and the Top 5 villages by views and shared posts.
2. **Edge Case — Database Load Error**: Given a backend error while fetching metrics, then an Error state with a Retry option is shown.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
