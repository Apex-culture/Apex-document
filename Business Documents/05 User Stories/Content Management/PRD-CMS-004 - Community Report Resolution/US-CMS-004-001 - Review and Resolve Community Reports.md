# US-CMS-004-001 — Review and Resolve Community Reports

- **Epic:** Content Management (`CMS`)
- **Parent PRD:** `PRD-CMS-004` (`REQ_19`) — Community Report Resolution
- **Priority:** Should | **Target Sprint:** Sprint 3
- **Actor / Role:** Admin

## User Story
> **As a** Admin,  
> **I want to** review reported posts or comments and either hide violating content or dismiss invalid reports,  
> **So that** the community remains accurate and safe.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Hide Violating Content**: Given a `Pending` report, when I inspect the content and choose Hide/Remove, then the report status becomes `Resolved` and the content is immediately hidden from public UI (with the reason visible to the author).
2. **Happy Path — Dismiss Report**: Given a false/invalid report, when I choose Dismiss, then the report status becomes `Dismissed` and the content remains visible.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
