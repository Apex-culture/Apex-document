# PRD-UAM-003 — Personal Profile Management

- **Epic:** User and Account Management (`UAM`)
- **Requirement ID:** `REQ_03`
- **Target Roles:** Member, Artisan
- **Priority:** Should | **Sprint:** Sprint 1
- **ERD / Figma Status:** Pending

## 1. Overview & Objectives
Allow Members and Artisans to view their profile, verification badge, authored posts, saved villages, and update display name, avatar, and short bio.

### Success Metrics (KPIs)
- Profile update persistence rate 100%
- Zero unauthorized profile edits across user IDs

## 2. Scope
### In-Scope
- Personal Profile page accessible from top-right / profile tab
- Display Avatar, Name, Bio, 'Nghệ nhân xác thực' badge (for verified Artisans), and tabs: 'Bài viết của tôi' & 'Đã lưu'
- Edit display name, avatar, short bio and 'Lưu thay đổi' (Save changes)

### Out-of-Scope
- Public follower/following social graph
- Email change without re-verification

## 3. Non-Functional Requirements & Guardrails
- **Non-Commercial Positioning:** Strictly no e-commerce flows (cart, retail checkout, promo codes).
- **Cultural Integrity & Privacy:** Comply with Decree 13/2023/ND-CP on personal data protection and enforce `consent_verified` / `attribution_name` where applicable.
- **Usability & Accessibility:** Mobile response < 3s, WCAG >= 4.5:1 contrast, and Vietnamese accent-safe typography.

## 4. Decomposed User Stories
- [`US-UAM-003-001` — View Personal Profile and Tabs](../../05%20User%20Stories/User%20and%20Account%20Management/PRD-UAM-003%20-%20Personal%20Profile%20Management/US-UAM-003-001%20-%20View%20Personal%20Profile%20and%20Tabs.md)
- [`US-UAM-003-002` — Update Personal Profile](../../05%20User%20Stories/User%20and%20Account%20Management/PRD-UAM-003%20-%20Personal%20Profile%20Management/US-UAM-003-002%20-%20Update%20Personal%20Profile.md)
