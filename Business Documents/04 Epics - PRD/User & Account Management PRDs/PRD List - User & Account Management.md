# PRD List — Epic AV-2: User & Account Management

> **Project:** Apex Culture — **Mạng xã hội Làng nghề Truyền thống & AI Trip Planner** (*Traditional Craft Village Social Network & AI Trip Planner*)  
> **Scope Baseline:** Streamlined 20-REQ Edition — 5 Epics, 3 Core Authenticated Roles (`Member`, `Artisan`, `Admin`) + `Guest`, 3 Sprints  
> **Jira Epic:** `AV-2` — User & Account Management (`REQ_01` – `REQ_03`)  
> **Repository Root:** `Apex-document/Business Documents/`  
> **Last Updated:** 2026-12-24  
> **Document Purpose:** Master index of Product Requirements Documents (PRDs) under Epic `AV-2`, aligned with `PRD List - Craft Village Map & Discovery.md` and `PRD List - Social Feed & Community Sharing.md` as the Single Source of Truth for AI Coding Agents and Full-Stack Engineers across `Apex-Backend` and `Apex-Frontend`.

---

## 1. Product Vision & Target Users (Aligned with Team Baseline)

**Apex Culture** enables cultural travelers (`Member`) and craft village representatives (`Artisan`) to register (with optional business household registration proof for Admin verification), authenticate securely with role-based routing, and maintain a personal profile showcasing their bio, verification badge, authored posts, and saved craft villages.

| Role | System Enum (`users.role`) | Core Capabilities in Epic `AV-2` |
| :--- | :--- | :--- |
| **Guest** | *(Unauthenticated)* | Can access `"Register"` (`AV-7`, `AV-8`) and `"Log in"` (`AV-9`) screens; prompted to authenticate when accessing Personal Profile (`AV-10`). |
| **Member** | `MEMBER` | Default role upon registration (`AV-7`, `AV-8`). Logs in and redirects to Homepage (`AV-9`), logs out securely, views & updates Personal Profile (`full_name`, `avatar_url`, `bio`), and browses `"My Posts"` & `"Saved"` tabs (`AV-10`). |
| **Artisan** | `ARTISAN` | Registers initially as `MEMBER` with `artisan_profiles.verification_status = PENDING` and uploaded business household registration certificate (`AV-8`); upgraded to `ARTISAN` and displays `"Verified Artisan"` (*Nghệ nhân xác thực*) badge upon Admin approval (`REQ_16`). Redirects to Homepage on login (`AV-9`). |
| **Admin** | `ADMIN` | Logs in via the same authentication flow (`AV-9`), redirects automatically to the **Admin Dashboard** (Web Admin CMS), and manages user accounts / Artisan verification (`REQ_16`). |

---

## 2. Epic `AV-2` (User & Account Management) Registry

### 2.1. PRDs Owned by `NA` — Nguyễn Thị Ngọc Anh — Sprint 1

| PRD ID | PRD Document | REQ ID | Jira Story | Priority | Sprint | Owner | Linked User Stories |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV2-001** | [PRD-AV2-001 - Personal Profile Management.md](./PRD-AV2-001%20-%20Personal%20Profile%20Management.md) | `REQ_03` | `AV-10` | **Should** | Sprint 1 | NA | • [US-AV2-001-001](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management/US-AV2-001-001%20-%20View%20Personal%20Profile%20and%20Tabs.md)<br>• [US-AV2-001-002](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management/US-AV2-001-002%20-%20Update%20Display%20Name%20Avatar%20and%20Bio.md) |

### 2.2. PRDs Owned by `MN` — Manh Nguyen (`manh.nguyen@hodfords.com`) — Sprint 1

| PRD ID | PRD Document | REQ ID | Jira Story | Priority | Sprint | Owner | Linked User Stories |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV2-002** | [PRD-AV2-002 - User and Artisan Registration.md](./PRD-AV2-002%20-%20User%20and%20Artisan%20Registration.md) | `REQ_01` | `AV-7`, `AV-8` | **Must** | Sprint 1 | MN | • [US-AV2-002-001](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20and%20Artisan%20Registration/US-AV2-002-001%20-%20Register%20New%20Member%20Account.md)<br>• [US-AV2-002-002](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20and%20Artisan%20Registration/US-AV2-002-002%20-%20Register%20Artisan%20Account%20with%20Verification%20Certificate.md)<br>• [US-AV2-002-003](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20and%20Artisan%20Registration/US-AV2-002-003%20-%20Registration%20Form%20Validation%20and%20Duplicate%20Email%20Handling.md) |
| **PRD-AV2-003** | [PRD-AV2-003 - User Login, Role-Based Redirect, and Logout.md](./PRD-AV2-003%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout.md) | `REQ_02` | `AV-9` | **Must** | Sprint 1 | MN | • [US-AV2-003-001](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-003%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout/US-AV2-003-001%20-%20Log%20In%20with%20Email%20and%20Password.md)<br>• [US-AV2-003-002](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-003%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout/US-AV2-003-002%20-%20Role-Based%20Post-Login%20Redirect%20and%20Session%20Navigation.md)<br>• [US-AV2-003-003](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-003%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout/US-AV2-003-003%20-%20Log%20Out%20Securely%20and%20Terminate%20Session.md) |

### 2.3. Cross-Epic Dependencies

| REQ / Jira | Epic | Dependency Impact |
| :--- | :--- | :--- |
| `AV-29`, `AV-30` (HS) | Set up Project | Shared BE foundation (NestJS, Prisma, PostgreSQL, JWT Guards, `/api/v1` envelope, throttling) and FE `HttpService` / `tokenStorage`. |
| `REQ_07` (`AV-14`) | Craft Village Map & Discovery | Redirects Guests to Login (`PRD-AV2-003`) with `returnUrl` when clicking `"Save Village"`. |
| `REQ_08` – `REQ_12` (`AV-15`–`AV-19`) | Social Feed & Community Sharing | Supplies authored posts (`"My Posts"` tab) and bookmarked posts & craft villages (`"Saved"` tab) for `PRD-AV2-001`; requires authenticated sessions from `PRD-AV2-003`. |
| `REQ_14` – `REQ_15` | AI Trip Planner | Authenticated users save AI-generated experience itineraries linked to `users.id`. |
| `REQ_16` | Content Management (CMS) | Admin reviews pending `artisan_profiles` (`verification_status = PENDING`) submitted in `PRD-AV2-002`, grants `ARTISAN` / `"Verified Artisan"` badge displayed in `PRD-AV2-001`, and can lock/deactivate `users` (`is_active = false`). |

---

## 3. Shared Engineering & Contract Standards

1. **API Base Path:** `/api/v1` (NestJS + TypeScript + `class-validator` + Prisma ORM + PostgreSQL).
2. **Response Envelope:**
   - **Success:** `{ "success": true, "data": { ... } }`
   - **Error:** `{ "success": false, "error": { "code": "...", "message": "...", "details": ... } }`
3. **Authentication & Security:**
   - Passwords MUST be hashed with a strong one-way algorithm (`bcrypt` / `argon2`, never stored or logged in plaintext).
   - Access tokens (short-lived JWT) + rotating refresh tokens persisted as hashes in `refresh_tokens` (`revoked_at` set on logout).
   - Rate-limiting (`@Throttle`) enforced on `POST /api/v1/auth/login` and `POST /api/v1/auth/refresh`.
4. **UI/UX Tokens (`Apex-Frontend/DESIGN.md`):** *Imperial Jade & Gold* (`#FAF6E9` canvas, `#FFFDF5` cards, `#17634B` jade green, `#183F32` deep green, `#D6B85A` antique gold, `#C0392B` error). Every screen handles all **4 UI states**: `Loading`, `Loaded`, `Empty`, `Error`.
5. **Data Privacy (Decree 13/2023/ND-CP):** `password_hash`, `phone_number`, and `business_license_url` MUST NEVER be exposed in public projections; `business_license_url` is strictly accessible only to the owning user and `ADMIN` reviewers (`REQ_16`).
