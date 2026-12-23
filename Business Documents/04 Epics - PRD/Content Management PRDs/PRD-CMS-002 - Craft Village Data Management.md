# PRD-CMS-002 — Craft Village Data Management

- **Epic:** Content Management (`CMS`)
- **Requirement ID:** `REQ_17`
- **Target Roles:** Admin
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow Admins to create, edit, and soft-hide craft village profiles (map coordinates, region, hours, activities, cost) feeding the Interactive Map and AI Trip Planner.

### Success Metrics (KPIs)
- 100% coordinate & required-field validation before save
- Immediate sync to Map (`REQ_06`) and AI Trip Planner (`REQ_14`)

## 2. Scope
### In-Scope
- CRUD form for Name, Region, Craft Type, Province/City, Lat/Lng, Opening Hours, Estimated Cost, Activities, Thumbnail
- Validation of coordinates and required fields
- Soft delete (hide) when a village has linked community posts

### Out-of-Scope
- GIS polygon boundary drawing

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-CMS-002-001` — Create, Update, and Soft-Hide Craft Villages](../../05%20User%20Stories/Content%20Management/PRD-CMS-002%20-%20Craft%20Village%20Data%20Management/US-CMS-002-001%20-%20Create,%20Update,%20and%20Soft-Hide%20Craft%20Villages.md)
