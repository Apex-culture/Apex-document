# PRD-SOC-001 — Community Social Feed

- **Epic:** Social Feed and Community Sharing (`SOC`)
- **Requirement ID:** `REQ_08`
- **Target Roles:** Guest, Member, Artisan
- **Priority:** Must | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Display a paginated feed of published craft village stories, photos, and experiences sorted by newest or most featured.

### Success Metrics (KPIs)
- Smooth pagination / Load More with zero duplicate items
- Only `Published` posts appear on the public feed

## 2. Scope
### In-Scope
- Feed of published posts sorted by newest or featured
- Post card showing Author (with 'Nghệ nhân' badge if verified), timestamp, Village & Region tags, Title, Photo/Video, Like count, Comment count
- Pagination / Load More and navigation to full post detail

### Out-of-Scope
- Algorithmic personalized ML feed ranking

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-SOC-001-001` — Browse Community Social Feed](../../05%20User%20Stories/Social%20Feed%20and%20Community%20Sharing/PRD-SOC-001%20-%20Community%20Social%20Feed/US-SOC-001-001%20-%20Browse%20Community%20Social%20Feed.md)
