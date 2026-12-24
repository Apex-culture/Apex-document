# PRD-AV3-001 — Craft Village Detail and Trip Preparation

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV3-001` |
| **Epic** | `AV-3` — Craft Village Map & Discovery |
| **Requirement / Jira** | `REQ_07` / `AV-14` — *"As a user, I want to view complete details of a craft village (history, address, opening hours, hands-on activities, estimated cost, and community reviews) to prepare for my trip."* |
| **Priority / Sprint** | **Must** — Sprint 1 |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Standardized to English; aligned with 20-REQ / 3-Role Team Scope & `PRD-AV4-001` / `PRD-AV4-002`) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

Travelers planning a visit to a Vietnamese traditional craft village need verified, practical trip-preparation details in one place—history, exact address, opening hours, suggested duration, estimated cost, hands-on activities, and authentic community stories/reviews. Without a unified detail page, users jump between scattered blogs and cannot seamlessly launch an AI Trip Planner or bookmark villages for later.

**Goal:** Deliver a comprehensive **Craft Village Detail Page** (`craft_villages`) that:
- Presents complete cultural and trip-planning metadata clearly, with a **`"Verified"`** (`'Đã xác thực'`) badge when verified by Admin (`REQ_17`).
- Provides 2 prominent quick-action buttons: **`"Plan Trip with AI"`** (opens AI Chatbot pre-loaded with this village's context) and **`"Save Village"`** (unified bookmarking synced with `REQ_12` / Profile `'Đã lưu'`).
- Displays **community-shared posts and photos** tagged with this village below the info section.
- Automatically increments **`view_count`** upon visit.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_07` / `AV-14`)
- Display complete village details:
  - `Cover Image`
  - `Village Name`
  - **`"Verified"`** badge (only when `is_verified === true`)
  - `History` (`history_timeline` / `overview`)
  - `Address` & `Region`
  - `Opening Hours`
  - `Suggested Duration`
  - `Estimated Cost` *(informational trip-planning estimate only)*
  - List of `Hands-on Activities`
- Quick-action buttons:
  - **`"Plan Trip with AI"`**: opens AI Chatbot pre-loaded with this village's context (`village_id`, `slug`, `name`, `address`, `region`, `opening_hours`, `suggested_duration`, `estimated_cost`, `hands_on_activities`).
  - **`"Save Village"`**: toggles bookmark via unified Bookmark API (`REQ_12` / `US-AV4-002-002`), prompting login for Guests.
- Below the info section: display `PUBLISHED` **community-shared posts and photos** tagged with this village (`GET /api/v1/posts?village_id=:villageId`).
- Automatically increment **`view_count`** on visit (`POST /api/v1/villages/:id/view`).

### 2.2. Out-of-Scope
- Online ticket booking, tour checkout, e-commerce cart, or payment gateways.
- Internal AI Chatbot conversation logic (owned by `REQ_14`–`REQ_15`; this PRD covers context handoff only).
- Writing comments directly on a village page without a post (per `PRD-AV4-001`, comments live under tagged posts).

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| View Craft Village Detail page (`PUBLISHED`) | ✅ | ✅ | ✅ | ✅ |
| View tagged community posts & photos | ✅ | ✅ | ✅ | ✅ |
| Increment `view_count` upon visit | ✅ | ✅ | ✅ | ✅ |
| Click `"Plan Trip with AI"` | ✅ *(Configurable)* | ✅ | ✅ | ✅ |
| Click `"Save Village"` (Bookmark toggle) | ❌ *(Login Prompt)* | ✅ | ✅ | ✅ |
| View `DRAFT` / hidden village | ❌ (`404`) | ❌ (`404`) | ❌ (`404`) | ❌ *(Via CMS `REQ_17`)* |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User selects Craft Village from Map/List/Post Tag"] --> B["GET /api/v1/villages/:slug (optionalAuth)"]
    B --> C{"Exists & PUBLISHED?"}
    C -- "No" --> E404["Render 404 Not Found State"]
    C -- "Yes" --> D["Render Village Detail:<br/>Cover, Name, Verified badge, History, Address, Region,<br/>Opening Hours, Duration, Estimated Cost, Hands-on Activities"]
    D --> V["Fire-and-forget: POST /api/v1/villages/:id/view<br/>(Increment view_count; failure must not break page)"]
    D --> P["GET /api/v1/posts?village_id=:id<br/>Render tagged Community Posts & Photos"]
    D --> ACT{"Quick Action Click"}
    ACT -- "'Plan Trip with AI'" --> AI["Open AI Chatbot pre-loaded with village context (REQ_14)"]
    ACT -- "'Save Village'" --> BM{"Authenticated?"}
    BM -- "No (Guest)" --> LP["Show Login Prompt Modal -> REQ_02"]
    BM -- "Yes" --> TOG["Toggle Bookmark (REQ_12 / US-AV4-002-002)"]
```

---

## 5. Data Model Specification (`craft_villages` / `Village`)

> Fields to add/ensure on `craft_villages` (`Apex-Backend/prisma/schema.prisma` currently maps `Village` to `villages` without trip-prep fields):
- `is_verified: Boolean @default(false)`
- `address: String`
- `opening_hours: String?`
- `suggested_duration: String?`
- `estimated_cost: String?` *(informational trip estimate only — NOT e-commerce pricing)*
- `hands_on_activities: Json @default("[]")` *(array of activity titles/descriptions)*
- `view_count: Int @default(0)`
- Personalized flag returned by API (`optionalAuth`): `is_bookmarked: boolean` (always `false` for `Guest`).

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/villages/:slug` | `optionalAuth` | Fetch full `PUBLISHED` village detail including trip-prep metadata, `view_count`, and `is_bookmarked`. |
| `POST` | `/api/v1/villages/:id/view` | `optionalAuth` | Atomically increment `view_count` (`+1`). Errors do not block UI rendering. |
| `GET` | `/api/v1/posts?village_id=:id&page=1&limit=10` | `optionalAuth` | Fetch `PUBLISHED` community posts and photos tagged with this village (`REQ_08`). |
| `POST` | `/api/v1/bookmarks/toggle` *(or `/api/v1/explorer/saved/villages/:villageId`)* | `requireAuth` | Unified `"Save Village"` bookmark toggle aligned with `PRD-AV4-002` (`REQ_12`). |

---

## 7. User Stories Registry

| Story ID | Title | Priority | Linked File |
| :--- | :--- | :---: | :--- |
| `US-AV3-001-001` | View Craft Village Detail Information | Must | [US-AV3-001-001](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-001%20-%20View%20Craft%20Village%20Detail%20Information.md) |
| `US-AV3-001-002` | Quick Actions Plan Trip with AI and Save Village | Must | [US-AV3-001-002](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-002%20-%20Quick%20Actions%20Plan%20Trip%20with%20AI%20and%20Save%20Village.md) |
| `US-AV3-001-003` | View Tagged Community Posts and Increment View Count | Must | [US-AV3-001-003](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-003%20-%20View%20Tagged%20Community%20Posts%20and%20Increment%20View%20Count.md) |

---

## 8. Non-Functional Requirements & Open Questions

- **Performance:** Detail page renders in < 3s on mid-range mobile / 4G; cover image lazy-loaded/CDN optimized.
- **Accessibility:** WCAG >= 4.5:1 contrast using *Imperial Jade & Gold* tokens (`Apex-Frontend/DESIGN.md`); quick-action buttons >= `44×44px` touch target.
- **Open Questions:**
  - [ ] Confirm `view_count` deduplication strategy (increment every visit vs session/IP/user throttle).
  - [ ] Confirm whether `"Plan Trip with AI"` is accessible to `Guest` or requires login (`REQ_14`).
  - [ ] Confirm whether **community reviews** are represented solely by tagged `posts` (`REQ_08`/`REQ_09`) or a dedicated `reviews` entity later.
  - [ ] Align exact bookmark endpoint path between `PRD-AV4-002` and `Apex-Backend` (`/api/v1/bookmarks` vs `/api/v1/explorer/saved/villages/:villageId`).
