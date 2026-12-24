# PRD List — Epic AV-3: Craft Village Map & Discovery

> **Project:** Apex Culture — **Mạng xã hội Làng nghề Truyền thống & AI Trip Planner** (*Traditional Craft Village Social Network & AI Trip Planner*)  
> **Scope Baseline:** Streamlined 20-REQ Edition — 5 Epics, 3 Core Authenticated Roles (`Member`, `Artisan`, `Admin`) + `Guest`, 3 Sprints  
> **Jira Epic:** `AV-3` — Craft Village Map & Discovery (`REQ_04` – `REQ_07`)  
> **Repository Root:** `Apex-document/Business Documents/`  
> **Last Updated:** 2026-12-23  
> **Document Purpose:** Master index of Product Requirements Documents (PRDs) under Epic `AV-3`, aligned with `PRD List - Social Feed & Community Sharing.md` as the Single Source of Truth for AI Coding Agents and Full-Stack Engineers across `Apex-Backend` and `Apex-Frontend`.

---

## 1. Product Vision & Target Users (Aligned with Team Baseline)

**Apex Culture** connects cultural travelers, local craft enthusiasts, and verified craft village artisans across Vietnam (North – Central – South). Under Epic `AV-3`, users search, filter, locate on an interactive map, and inspect complete `craft_villages` detail pages to prepare for real-world visits and launch AI-assisted itineraries.

| Role | System Enum (`users.role`) | Core Capabilities in Epic `AV-3` |
| :--- | :--- | :--- |
| **Guest** | *(Unauthenticated)* | Browse/search/filter craft villages, view full Craft Village Detail pages, view tagged community posts, increment `view_count`, and click `"Plan Trip with AI"` (login policy configurable). Prompted to log in for `"Save Village"`. |
| **Member** | `MEMBER` | All `Guest` capabilities + bookmark/unbookmark craft villages (`"Save Village"`, synced with `REQ_12` / Profile `'Đã lưu'`). |
| **Artisan** | `ARTISAN` | All `Member` capabilities. |
| **Admin** | `ADMIN` | All `Member` capabilities + manages `craft_villages` records & verification status via Web Admin CMS (`REQ_17`). |

---

## 2. Epic `AV-3` (Craft Village Map & Discovery) Registry

### 2.1. PRDs Owned by `LN` — Lê Minh Nhật (`minhnhatle218@gmail.com`) — Sprint 1

| PRD ID | PRD Document | REQ ID | Jira Story | Priority | Sprint | Owner | Linked User Stories |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV3-001** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation.md](./PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) | `REQ_07` | `AV-14` | **Must** | Sprint 1 | LN | • [US-AV3-001-001](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-001%20-%20View%20Craft%20Village%20Detail%20Information.md)<br>• [US-AV3-001-002](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-002%20-%20Quick%20Actions%20Plan%20Trip%20with%20AI%20and%20Save%20Village.md)<br>• [US-AV3-001-003](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-003%20-%20View%20Tagged%20Community%20Posts%20and%20Increment%20View%20Count.md) |

### 2.2. PRDs Owned by `NA` — Nguyễn Thị Ngọc Anh — Sprint 1

| PRD ID | PRD Document | REQ ID | Jira Story | Priority | Sprint | Owner | Linked User Stories |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV3-002** | [PRD-AV3-002 - Interactive Craft Village Map.md](./PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map.md) | `REQ_06` | `AV-13` | **Must** | Sprint 1 | NA | • [US-AV3-002-001](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map/US-AV3-002-001%20-%20Display%20Approved%20Craft%20Village%20Markers%20with%20Zoom%20and%20Pan.md)<br>• [US-AV3-002-002](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map/US-AV3-002-002%20-%20Preview%20Village%20Quick%20Info%20Drawer%20and%20Navigate%20to%20Detail.md) |

### 2.3. Sibling Requirements in Epic `AV-3` (Integration Context)

| REQ ID | Jira Story | Summary | Sprint | Relationship to `PRD-AV3-001` & `PRD-AV3-002` |
| :--- | :---: | :--- | :---: | :--- |
| `REQ_04` – `REQ_05` | *(Epic `AV-3`)* | Search and filter `craft_villages` by Region & Craft Type | Sprint 1 | Synchronizes filtered markers on the Interactive Map (`PRD-AV3-002`) and navigates into Craft Village Detail (`PRD-AV3-001`). |

### 2.4. Cross-Epic Dependencies

| REQ / Jira | Epic | Dependency Impact |
| :--- | :--- | :--- |
| `REQ_08` / `AV-15` (LN) | Social Feed & Community Sharing | Renders the tagged community posts & photos below the village details using the shared Post Card component. |
| `REQ_12` / `AV-19` (NT) | Social Feed & Community Sharing | Owns the unified Bookmark (`bookmarks`) & Share link flows (`US-AV4-002-002`, `US-AV4-002-003`) integrated into the `"Save Village"` button. |
| `REQ_14` – `REQ_15` | AI Trip Planner | Receives pre-loaded village context when user clicks **`"Plan Trip with AI"`**. |
| `REQ_17` | Content Management (CMS) | Admin creates/edits `craft_villages` data (`opening_hours`, `estimated_cost`, `hands_on_activities`, `is_verified`). |
| `AV-29`, `AV-30` (HS) | Set up Project | Shared BE foundation (JWT, Prisma, PostgreSQL, `/api/v1` envelope) and FE `HttpService`. |

---

## 3. Shared Engineering & Contract Standards

1. **API Base Path:** `/api/v1` (Node.js + Express + TypeScript + Zod + Prisma ORM + PostgreSQL).
2. **Response Envelope:**
   - Success: `{ "success": true, "data": { ... }, "meta": { "page": 1, "limit": 20, "total": 42, "has_more": true } }`
   - Error: `{ "success": false, "error": { "code": "...", "message": "...", "details": ... } }`
3. **Auth Middleware:** `optionalAuth` for public reads (`GET` village detail, tagged posts); `requireAuth` for write mutations (`Save Village`, returns `401` / `403 ACCOUNT_LOCKED`).
4. **UI/UX Tokens (`Apex-Frontend/DESIGN.md`):** *Imperial Jade & Gold* (`#FAF6E9`, `#FFFDF5`, `#17634B`, `#183F32`, `#D6B85A`, `#C0392B`). Every view handles all **4 UI states**: `Loading`, `Loaded`, `Empty`, `Error`.
5. **Privacy (Decree 13/2023/ND-CP):** Public author projections on tagged posts expose only `{ id, full_name, avatar_url, role, is_verified_artisan }`.
