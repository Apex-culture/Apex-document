# PRD List — Epic AV-4: Social Feed & Community Sharing

> **Project:** Apex Culture — **Mạng xã hội Làng nghề Truyền thống & AI Trip Planner** (*Traditional Craft Village Social Network & AI Trip Planner*)  
> **Scope Baseline:** Streamlined 20-REQ Edition — 5 Epics, 3 Core Authenticated Roles (`Member`, `Artisan`, `Admin`) + `Guest`, 3 Sprints  
> **Jira Epic:** `AV-4` — Social Feed & Community Sharing (`REQ_08` – `REQ_13`)  
> **Repository Root:** `Apex-document/Business Documents/`  
> **Last Updated:** 2026-12-24  
> **Document Purpose:** Master index of Product Requirements Documents (PRDs) under Epic `AV-4`, written as the Single Source of Truth for AI Coding Agents and Full-Stack Engineers across `Apex-Backend` and `Apex-Frontend`.

---

## 1. Product Vision & Target Users (Updated Scope)

**Apex Culture** is a **Traditional Craft Village Social Network & AI Trip Planner** connecting cultural travelers, local craft enthusiasts, and verified craft village artisans across Vietnam (North – Central – South). Users discover craft villages on an interactive map, share real-world visit stories with authentic proof, interact through comments/likes/bookmarks/shares, and generate personalized visit itineraries via an AI Trip Planner grounded directly in the `craft_villages` database.

### 1.1. Target Users & Roles (3 Core Roles + Guest)

| Role | System Enum (`users.role`) | Target User Profile | Core Capabilities |
| :--- | :--- | :--- | :--- |
| **Guest** | *(Unauthenticated)* | First-time visitors and casual explorers browsing without signing in. | Search/filter/view `craft_villages` & map (`REQ_04`–`REQ_07`), browse published Social Feed (`REQ_08`), read comments (`REQ_11`), and copy/share public links (`REQ_12`). Prompted to log in for any write action. |
| **Member** | `MEMBER` | Cultural travelers, young explorers, and community contributors who want to experience craft villages, share reviews, ask travel tips, save favorite spots, and plan itineraries. | Register/Login/Profile (`REQ_01`–`REQ_03`), create & manage posts (`REQ_09`–`REQ_10`), write/edit/delete comments (`REQ_11`), like/bookmark/share (`REQ_12`), report violations (`REQ_13`), chat & save AI itineraries (`REQ_14`–`REQ_15`). |
| **Artisan** | `ARTISAN` | Craft village representatives & household artisans who register with business household registration proof (`giấy đăng ký hộ kinh doanh`) and receive the **`Nghệ nhân xác thực`** (*Verified Artisan*) badge upon Admin approval (`REQ_01`, `REQ_16`). | All `Member` capabilities, plus displays the **`Nghệ nhân`** / **`Nghệ nhân xác thực`** badge on profile, posts, and comments, and receives prioritized post moderation (`REQ_09`). |
| **Admin** | `ADMIN` | Platform administrators managing trust, safety, and data accuracy via Web Admin CMS. | Manage users & approve Verified Artisans (`REQ_16`), manage `craft_villages` data (`REQ_17`), moderate posts & grant `'Đã xác thực'` badge (`REQ_18`), resolve community reports (`REQ_19`), view Dashboard analytics (`REQ_20`). |

> **Important Scope Note:** Only the **3 core authenticated roles (`MEMBER`, `ARTISAN`, `ADMIN`) + `Guest`** exist in the system. Legacy roles/features from early discovery drafts (such as `Teacher`, `Quiz`, `Learning Packs`, or `Heritage Badges`) are **NOT** part of this product scope.

---

## 2. Epic `AV-4` (Social Feed & Community Sharing) Registry

### 2.1. PRDs Detailed in This Folder

| PRD ID | PRD Document | REQ ID | Jira Story | Priority | Sprint | Owner | Linked User Stories |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV4-001** | [PRD-AV4-001 - Post Comments and Discussion.md](./PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) | `REQ_11` | `AV-18` | **Must** | Sprint 1 | NT | • [US-AV4-001-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion/US-AV4-001-001%20-%20View%20Comments%20List%20and%20Post%20a%20New%20Comment.md)<br>• [US-AV4-001-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion/US-AV4-001-002%20-%20Edit%20and%20Delete%20Own%20Comment.md)<br>• [US-AV4-001-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion/US-AV4-001-003%20-%20Report%20Comment%20from%20Another%20User.md) |
| **PRD-AV4-002** | [PRD-AV4-002 - Post and Village Engagement.md](./PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) | `REQ_12` | `AV-19` | **Should** | Sprint 1 | NT | • [US-AV4-002-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement/US-AV4-002-001%20-%20Toggle%20Like%20on%20Posts.md)<br>• [US-AV4-002-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement/US-AV4-002-002%20-%20Bookmark%20Favorite%20Posts%20and%20Craft%20Villages.md)<br>• [US-AV4-002-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement/US-AV4-002-003%20-%20Share%20Post%20and%20Craft%20Village%20Links.md) |
| **PRD-AV4-003** | [PRD-AV4-003 - Community Social Feed and Post Detail.md](./PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) | `REQ_08` | `AV-15` | **Must** | Sprint 1 | LN | • [US-AV4-003-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-001%20-%20Browse%20and%20Sort%20Social%20Feed%20on%20Homepage.md)<br>• [US-AV4-003-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-002%20-%20Paginate%20Feed%20with%20Load%20More.md)<br>• [US-AV4-003-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-003%20-%20View%20Full%20Post%20Detail%20Content.md) |
| **PRD-AV4-004** | [PRD-AV4-004 - Post Creation and Evidence Attachment.md](./PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment.md) | `REQ_09` | `AV-16` | **Must** | Sprint 1 | TT | • [US-AV4-004-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment/US-AV4-004-001%20-%20Compose%20Post%20with%20Village%20Selection%20or%20Proposal%20and%20Media%20Upload.md)<br>• [US-AV4-004-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment/US-AV4-004-002%20-%20Attach%20Reference%20Sources%20and%20Real-World%20Evidence.md)<br>• [US-AV4-004-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment/US-AV4-004-003%20-%20Save%20Draft%20or%20Submit%20Post%20for%20Moderation.md) |
| **PRD-AV4-005** | [PRD-AV4-005 - Personal Post Management.md](./PRD-AV4-005%20-%20Personal%20Post%20Management.md) | `REQ_10` | `AV-17` | **Must** | Sprint 2 | TT | • [US-AV4-005-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management/US-AV4-005-001%20-%20View%20My%20Posts%20List%20with%20Status%20and%20Violation%20Removal%20Reason.md)<br>• [US-AV4-005-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management/US-AV4-005-002%20-%20Edit%20Published%20Post%20Directly%20with%20Edited%20Label.md)<br>• [US-AV4-005-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management/US-AV4-005-003%20-%20Delete%20Own%20Post%20with%20Confirmation%20Dialog.md) |

### 2.2. Sibling Requirements in Epic `AV-4` (Integration Context)

| REQ ID | Jira Story | Summary | Sprint | Owner | Relationship to `PRD-AV4-001` & `PRD-AV4-002` |
| :--- | :---: | :--- | :---: | :---: | :--- |
| `REQ_08` | `AV-15` | Xem bảng tin chia sẻ làng nghề (Social Feed) | Sprint 1 | LN | Renders Post Cards (hosting Like, Bookmark, Share from `REQ_12`/`AV-19`) and Post Detail Page (hosting Comments section from `REQ_11`/`AV-18` & Action Bar from `REQ_12`/`AV-19`). |
| `REQ_09` | `AV-16` | Đăng bài chia sẻ trải nghiệm & Kèm nguồn minh chứng | Sprint 1 | TT | Creates `posts` records (with `Draft` / `Pending` -> `Published` lifecycle) that serve as parent targets for comments, likes, bookmarks, and shares. |
| `REQ_10` | `AV-17` | Quản lý bài viết (`Draft`, `Published`, `Hidden`) | Sprint 2 | TT | Controls `post.status`. Only `PUBLISHED` posts accept comments, likes, bookmarks, and public sharing; if a post becomes `HIDDEN` (via violation moderation), it is hidden from feeds and gracefully excluded from Profile `'Đã lưu'`. |
| `REQ_13` | *(Sprint 3)* | Báo cáo nội dung / bình luận không phù hợp hoặc sai sự thật | Sprint 3 | TBD | Shares the unified **`reports`** table (supporting both `POST` and `COMMENT` targets, 4 standard reasons, duplicate prevention) triggered by the `'Báo cáo vi phạm'` button specified in `REQ_11` / `US-AV4-001-003`. |

### 2.3. Cross-Epic Dependencies

| REQ / Jira | Epic | Dependency Impact |
| :--- | :--- | :--- |
| `AV-29`, `AV-30` (HS) | Set up Project | Shared BE foundation (Framework, architecture, middleware, JWT auth, PostgreSQL/Prisma DB connection, API Service) and FE foundation (`HttpService` & centralized error handling). |
| `REQ_01`, `REQ_02` (`AV-9`) | User & Account Management | Registration (`MEMBER` / pending `ARTISAN`), Login/Logout, JWT issuance, and post-login redirect (`returnUrl`) after Guest is prompted to log in. |
| `REQ_03` (`AV-10`) | User & Account Management | User Profile page displaying `'Nghệ nhân xác thực'` badge (for verified Artisans) and 2 core tabs: **`'Bài viết của tôi'`** and **`'Đã lưu'`** (populated by `REQ_12` bookmarks). |
| `REQ_07` (`AV-14`) | Craft Village Map & Discovery | Craft Village Detail page (`craft_villages`) hosting the **`'Lưu làng nghề'`** button (synced with `REQ_12` bookmarks) and Share link action. |
| `REQ_16`, `REQ_19` | Content Management (CMS) | Admin verifies `ARTISAN` accounts (`REQ_16`) and reviews/resolves `reports` (`Pending` -> `Resolved` / `Dismissed`) in CMS (`REQ_19`). |

---

## 3. Shared Engineering & Contract Standards

1. **API Base Path:** `/api/v1` (Node.js + Express + TypeScript + Zod + Prisma ORM + PostgreSQL).
2. **Standard Response Envelope:**
   - **Success:** `{ "success": true, "data": { ... }, "meta": { "page": 1, "limit": 20, "total": 42, "has_more": true } }`
   - **Error:** `{ "success": false, "error": { "code": "...", "message": "...", "details": ... } }`
3. **Authentication Middleware:**
   - `optionalAuth`: Reads Bearer JWT if present (sets `req.user`), otherwise proceeds as Guest (`req.user = undefined`). Used on public reads (`GET` comments, feed, post detail, village detail).
   - `requireAuth`: Requires valid active (non-locked) user JWT; returns `401 UNAUTHORIZED` / `401 INVALID_TOKEN` if missing/expired, or `403 ACCOUNT_LOCKED` if account is locked by Admin (`REQ_16`).
4. **Frontend Communication:** All FE API calls go through the centralized `HttpService` (injects Bearer token, intercepts `401`, normalizes API errors into user-friendly Vietnamese toasts).
5. **UI/UX Consistency (`Apex-Frontend/DESIGN.md`):**
   - Design tokens imported from `@apex/shared` (*Imperial Jade & Gold*: `#FAF6E9` canvas, `#FFFDF5` cards, `#17634B` jade green, `#183F32` deep green, `#D6B85A` antique gold, `#C0392B` error/heart).
   - Every UI section/screen handles all **4 UI states**: `Loading`, `Loaded`, `Empty`, `Error`.
6. **Data Privacy (Decree 13/2023/ND-CP):** Public author projections on posts and comments MUST NEVER expose `email`, `phone`, `password_hash`, or `business_license_url`. Expose only `{ id, full_name, avatar_url, role, is_verified_artisan }`.
