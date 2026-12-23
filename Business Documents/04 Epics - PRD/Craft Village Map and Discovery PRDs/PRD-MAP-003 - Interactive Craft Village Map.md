# PRD-MAP-003 — Interactive Craft Village Map

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Requirement ID:** `REQ_06`
- **Target Roles:** Guest, Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Display an interactive map of Vietnam with markers for all approved craft villages, smooth zoom/pan, quick preview drawer/popup, and navigation to the village detail page.

### Success Metrics (KPIs)
- 100% of approved villages with valid Lat/Lng rendered on map
- Marker tap opens preview card in < 100ms

## 2. Scope
### In-Scope
- Vietnam map displaying markers at approved Latitude/Longitude coordinates
- Smooth zoom and pan interactions
- Marker click opens quick info card (Name, Region, Province/City, Thumbnail, Suggested Cost/Duration, 'Xem chi tiết' button)

### Out-of-Scope
- Turn-by-turn GPS navigation inside the app
- Offline vector map tile caching

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-MAP-003-001` — Explore Interactive Map and Marker Preview](../../05%20User%20Stories/Craft%20Village%20Map%20and%20Discovery/PRD-MAP-003%20-%20Interactive%20Craft%20Village%20Map/US-MAP-003-001%20-%20Explore%20Interactive%20Map%20and%20Marker%20Preview.md)
