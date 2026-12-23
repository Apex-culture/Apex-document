# PRD-MAP-001 — Village and Post Search

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Requirement ID:** `REQ_04`
- **Target Roles:** Guest, Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Provide fast keyword search (including Vietnamese accent-insensitive matching) across craft villages, products, provinces/cities, and published posts, synchronized between List and Map views.

### Success Metrics (KPIs)
- Autocomplete response < 300ms
- 100% synchronization between List results and Map markers

## 2. Scope
### In-Scope
- Search input with autocomplete suggestions for matching villages and posts
- Query published villages and posts by village name, province/city, or post title
- Synchronized filtering on both List view and Map markers, plus featured suggestions when no match

### Out-of-Scope
- Voice search
- Search history analytics dashboard

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-MAP-001-001` — Search Craft Villages and Posts Across List and Map](../../05%20User%20Stories/Craft%20Village%20Map%20and%20Discovery/PRD-MAP-001%20-%20Village%20and%20Post%20Search/US-MAP-001-001%20-%20Search%20Craft%20Villages%20and%20Posts%20Across%20List%20and%20Map.md)
