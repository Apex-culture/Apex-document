# PRD-MAP-002 — Region and Craft Type Filtering

- **Epic:** Craft Village Map and Discovery (`MAP`)
- **Requirement ID:** `REQ_05`
- **Target Roles:** Guest, Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow users to filter villages and posts by Region (North, Central, South) and Craft Type (Pottery, Silk, Bamboo & Rattan, Wood, etc.) with auto-pan/zoom on the Map.

### Success Metrics (KPIs)
- Multi-criteria filter combination works seamlessly across List & Map
- One-tap 'Xóa bộ lọc' restores default dataset

## 2. Scope
### In-Scope
- Filter bar for Region (All / North / Central / South) and Craft Type
- Combined multi-filter execution synchronized across List and Map markers
- Auto-pan/zoom map viewport to selected region and 'Xóa bộ lọc' reset button

### Out-of-Scope
- Saving custom filter presets per user

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-MAP-002-001` — Filter Villages and Posts by Region and Craft Type](../../05%20User%20Stories/Craft%20Village%20Map%20and%20Discovery/PRD-MAP-002%20-%20Region%20and%20Craft%20Type%20Filtering/US-MAP-002-001%20-%20Filter%20Villages%20and%20Posts%20by%20Region%20and%20Craft%20Type.md)
