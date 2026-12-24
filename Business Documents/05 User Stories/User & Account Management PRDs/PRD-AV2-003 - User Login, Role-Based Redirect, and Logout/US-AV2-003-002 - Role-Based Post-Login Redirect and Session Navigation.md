# US-AV2-003-002 — Role-Based Post-Login Redirect and Session Navigation

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-003-002` |
| **Parent PRD** | [PRD-AV2-003 - User Login, Role-Based Redirect, and Logout](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-003%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout.md) |
| **REQ / Jira** | `REQ_02` / `AV-9` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Dependencies** | `US-AV2-003-001`, `REQ_08` (Homepage Feed), `REQ_20` (Admin Dashboard) |

---

## 1. User Story

> **As a** logged-in user (`Member`, `Artisan`, or `Admin`),  
> **I want** the system to redirect me automatically to the appropriate workspace for my role and display my username and a `"Log out"` button in the top corner,  
> **So that** I can immediately start using features matching my permissions and clearly see my active account.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Role-Based Redirect | After login: `MEMBER` and `ARTISAN` redirect to the **Homepage** (`/`). `ADMIN` redirects to the **Admin Dashboard** (`/admin` or Web Admin CMS root). |
| **BR-02** | `returnUrl` Support | If a `MEMBER`/`ARTISAN` arrived at `/login` via a protected-action prompt (e.g., `"Save Village"`, `"Comment"`) with a safe relative `returnUrl` (starting with `/` and not `//`), redirect back to `returnUrl` instead of default Homepage. |
| **BR-03** | Header User State | Once authenticated, the top navigation corner replaces `"Log in"` / `"Register"` with the user's display name (`user.full_name`) and a visible **`"Log out"`** button. |
| **BR-04** | Session Hydration | On app reload / cold start, if a valid token exists, call `GET /api/v1/auth/me` (refreshing silently via `POST /api/v1/auth/refresh` if access token expired) to restore role, username, and header state. |
| **BR-05** | Route Guarding | `MEMBER` and `ARTISAN` users attempting to navigate directly to Admin Dashboard routes MUST be blocked (`403` / redirected to Homepage). |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Member / Artisan Login Redirect
- **Given** a user with `role = 'MEMBER'` or `role = 'ARTISAN'` logs in successfully without a `returnUrl`
- **When** `POST /api/v1/auth/login` returns `200 OK`
- **Then** the user is redirected to the **Homepage**, and the top corner displays their username (`full_name`) and a **`"Log out"`** button.

### AC-2: Admin Login Redirect
- **Given** a user with `role = 'ADMIN'` logs in successfully
- **When** `POST /api/v1/auth/login` returns `200 OK`
- **Then** the user is redirected to the **Admin Dashboard**, and the top corner displays their username and a **`"Log out"`** button.

### AC-3: Post-Login Return to Triggered Action (`returnUrl`)
- **Given** a `Guest` clicked `"Save Village"` on a Craft Village Detail page and was sent to `/login?returnUrl=/villages/thanh-ha`
- **When** the user logs in as `MEMBER`
- **Then** the app redirects back to `/villages/thanh-ha` (and ignores external/unsafe `returnUrl` values such as `https://evil.com`).

### AC-4: Unauthorized Admin Route Access
- **Given** a logged-in `MEMBER` or `ARTISAN` manually navigates to `/admin`
- **When** the route guard evaluates `user.role`
- **Then** access is denied and the user is redirected to the Homepage with an insufficient-permissions notice.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Loading:** Lightweight header skeleton while `GET /api/v1/auth/me` hydrates session on initial page load (avoids flashing `"Log in"` then switching to username).
- **Loaded:** Top corner displays user avatar/name (`#183F32`, with antique-gold badge if `is_verified_artisan`) + clear `"Log out"` button (`>= 44×44px` touch target).
- **Empty (Guest):** Top corner displays `"Log in"` and `"Register"` buttons.
- **Error (Expired/Invalid Session):** Automatically clears stale tokens, falls back to Guest header state, and shows a non-intrusive session-expired toast.

---

## 5. Technical Contract

- **Session Hydration Endpoint:** `GET /api/v1/auth/me` (`Bearer JWT`)
- **Token Refresh Endpoint:** `POST /api/v1/auth/refresh` (`@Public()`, `@Throttle({ limit: 20, ttl: 60000 })`)
- **Success Response (`GET /api/v1/auth/me` — `200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "id": "usr_uuid_01",
      "email": "minhanh@example.com",
      "full_name": "Nguyễn Minh Anh",
      "role": "MEMBER",
      "avatar_url": null,
      "is_verified_artisan": false
    }
  }
  ```
