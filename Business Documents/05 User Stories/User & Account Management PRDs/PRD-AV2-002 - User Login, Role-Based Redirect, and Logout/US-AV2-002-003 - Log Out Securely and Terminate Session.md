# US-AV2-002-003 — Log Out Securely and Terminate Session

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-002-003` |
| **Parent PRD** | [PRD-AV2-002 - User Login, Role-Based Redirect, and Logout](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout.md) |
| **REQ / Jira** | `REQ_02` / `AV-9` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Dependencies** | `US-AV2-002-001`, `US-AV2-002-002`, `refresh_tokens` table, `AV-29`–`AV-30` |

---

## 1. User Story

> **As a** logged-in user (`Member`, `Artisan`, or `Admin`),  
> **I want to** click the `"Log out"` button to terminate my session and revoke my token,  
> **So that** my account remains secure when I finish using the system and I am returned cleanly to the Homepage.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Server-Side Revocation | Clicking **`"Log out"`** MUST call `POST /api/v1/auth/logout` with the current `refresh_token` so the backend sets `refresh_tokens.revoked_at = NOW()`. |
| **BR-02** | Revoked Token Rejection | Once revoked, any subsequent call to `POST /api/v1/auth/refresh` with that refresh token MUST fail with `401 INVALID_TOKEN`. |
| **BR-03** | Client-Side Cleanup | Regardless of whether the logout API succeeds or fails (e.g., offline or already-expired access token), the client MUST clear `access_token`, `refresh_token`, and cached user/personalized queries (e.g., `is_liked`, `is_bookmarked`, Profile data). |
| **BR-04** | Post-Logout Redirect | After terminating the session, the user MUST be redirected to the **Homepage** (`/`) in `Guest` state (top corner reverts to `"Log in"` and `"Register"`). |
| **BR-05** | Protected Route Invalidation | Pressing browser Back after logout MUST NOT grant access to protected actions or Admin Dashboard routes. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Log Out from Member / Artisan / Admin Session
- **Given** a `Member`, `Artisan`, or `Admin` is logged in
- **When** the user clicks the **`"Log out"`** button in the top corner
- **Then** the app calls `POST /api/v1/auth/logout` with the Bearer token and `refresh_token`, the backend revokes the refresh token in `refresh_tokens`, the client clears local tokens and cached user state, and redirects to the **Homepage**
- **And** the top navigation bar reverts to `"Log in"` and `"Register"`.

### AC-2: Revoked Refresh Token Cannot Be Reused
- **Given** a user has logged out
- **When** a client attempts to call `POST /api/v1/auth/refresh` using the previously issued `refresh_token`
- **Then** the backend returns `401 Unauthorized` (`INVALID_TOKEN`).

### AC-3: Resilient Logout When Offline or Token Expired
- **Given** the user's access token has already expired or the network temporarily fails when clicking `"Log out"`
- **When** `POST /api/v1/auth/logout` fails with `401` or network error
- **Then** the client still clears all local tokens & user cache and redirects cleanly to the **Homepage** as `Guest` (never traps the user in a logged-in state).

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Loading:** Brief disabled/loading state on `"Log out"` button while revoking token.
- **Loaded (Success):** Redirects to Homepage with a brief confirmation toast (`"Bạn đã đăng xuất thành công."`).
- **Empty (Post-Logout Guest State):** Top bar displays `"Log in"` / `"Register"`; personalized flags (`is_liked`, `is_bookmarked`) reset to `false`.
- **Error:** Fails safely by clearing local session and redirecting to Homepage without blocking the user.

---

## 5. Technical Contract

- **Endpoint:** `POST /api/v1/auth/logout` (`Bearer JWT`)
- **Request Body:**
  ```json
  {
    "refresh_token": "eyJhbGciOi..."
  }
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "message": "Logged out successfully"
    }
  }
  ```
