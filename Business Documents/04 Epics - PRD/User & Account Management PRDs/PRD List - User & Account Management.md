# PRD List — Epic AV-2: User & Account Management

> **Project:** Apex Culture — **Mạng xã hội Làng nghề Truyền thống & AI Trip Planner** (*Traditional Craft Village Social Network & AI Trip Planner*)  
> **Scope Baseline:** Streamlined 20-REQ Edition — 5 Epics, 3 Core Authenticated Roles (`Member`, `Artisan`, `Admin`) + `Guest`, 3 Sprints  
> **Jira Epic:** `AV-2` — User & Account Management (`REQ_01` – `REQ_03`)  
> **Repository Root:** `Apex-document/Business Documents/`  
> **Last Updated:** 2026-12-24  
> **Document Purpose:** Master index of Product Requirements Documents (PRDs) under Epic `AV-2`, aligned with `PRD List - Craft Village Map & Discovery.md` and `PRD List - Social Feed & Community Sharing.md` as the Single Source of Truth for AI Coding Agents and Full-Stack Engineers across `Apex-Backend` and `Apex-Frontend`.

---

## 1. Product Vision & Target Users (Aligned with Team Baseline)

**Apex Culture** enables cultural travelers (`Member`) and craft village representatives (`Artisan`) to register, authenticate securely, and maintain a personal profile showcasing their bio, verification badge, authored posts, and saved craft villages.

| Role | System Enum (`users.role`) | Core Capabilities in Epic `AV-2` |
| :--- | :--- | :--- |
| **Guest** | *(Unauthenticated)* | Can view Sign Up / Sign In screens; prompted to authenticate when accessing Personal Profile. |
| **Member** | `MEMBER` | Register, Sign In / Sign Out, view & update Personal Profile (`full_name`, `avatar_url`, `bio`), and browse `"My Posts"` & `"Saved"` tabs. |
| **Artisan** | `ARTISAN` | All `Member` capabilities + displays `"Verified Artisan"` (*Nghệ nhân xác thực*) badge upon Admin approval (`REQ_16`). |
| **Admin** | `ADMIN` | Authenticates into Web Admin CMS and manages user accounts / Artisan verification (`REQ_16`). |

---

## 2. Epic `AV-2` (User & Account Management) Registry

### 2.1. PRDs Owned by `NA` — Nguyễn Thị Ngọc Anh — Sprint 1

| PRD ID | PRD Document | REQ ID | Jira Story | Priority | Sprint | Owner | Linked User Stories |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV2-001** | [PRD-AV2-001 - Personal Profile Management.md](./PRD-AV2-001%20-%20Personal%20Profile%20Management.md) | `REQ_03` | `AV-10` | **Should** | Sprint 1 | NA | • [US-AV2-001-001](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management/US-AV2-001-001%20-%20View%20Personal%20Profile%20and%20Tabs.md)<br>• [US-AV2-001-002](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management/US-AV2-001-002%20-%20Update%20Display%20Name%20Avatar%20and%20Bio.md) |

### 2.2. Sibling Requirements in Epic `AV-2` (Integration Context)

| REQ ID | Summary | Sprint | Relationship to `PRD-AV2-001` |
| :--- | :--- | :---: | :--- |
| `REQ_01` | Account Registration (Member & Artisan with business household doc) | Sprint 1 | Creates the user record & `pending_artisan_verification` flag read by Personal Profile. |
| `REQ_02` | Login / Logout | Sprint 1 | Issues JWT session required by `requireAuth` on Personal Profile endpoints. |

### 2.3. Cross-Epic Dependencies

| REQ / Jira | Epic | Dependency Impact |
| :--- | :--- | :--- |
| `REQ_09` – `REQ_10` | Social Feed & Community Sharing | Supplies authored posts (`Draft` / `Published` / `Hidden`) rendered in the `"My Posts"` tab. |
| `REQ_12` / `AV-19` | Social Feed & Community Sharing | Supplies bookmarked posts & craft villages (`bookmarks`) rendered in the `"Saved"` tab. |
| `REQ_16` | Content Management (CMS) | Grants `ARTISAN` / `is_verified_artisan` status displayed as `"Verified Artisan"` badge. |
| `AV-29`, `AV-30` | Set up Project | Shared BE foundation (JWT, Prisma, PostgreSQL, `/api/v1` envelope) and FE `HttpService`. |
