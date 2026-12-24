# US-AV2-002-001 — Log In with Email and Password

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-002-001` |
| **Parent PRD** | [PRD-AV2-002 - User Login, Role-Based Redirect, and Logout](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout.md) |
| **REQ / Jira** | `REQ_02` / `AV-9` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest` -> `Member`, `Artisan`, `Admin` |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Dependencies** | `PRD-AV2-001` (`users` table), `AV-29`–`AV-30` (JWT Auth & FE `HttpService`) |

---

## 1. User Story

> **As a** registered user (`Member`, `Artisan`, or `Admin`),  
> **I want to** log in using my email and password with a show/hide password toggle,  
> **So that** the system verifies my credentials and grants access according to my account role.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Login Form Fields | Clicking **`"Log in"`** opens the login form displaying `Email` and `Password` fields, a show/hide password toggle, and a **`"Log in"`** submit button. |
| **BR-02** | Credential Verification | Backend normalizes email (`trim().toLowerCase()`), looks up `users`, verifies the password against `users.password_hash`, and reads `users.role` (`MEMBER` | `ARTISAN` | `ADMIN`). |
| **BR-03** | Anti-Enumeration Error | Wrong email OR wrong password MUST return the exact same error (`401 INVALID_CREDENTIALS` — `"Email hoặc mật khẩu không chính xác"`). Never reveal whether an email exists. |
| **BR-04** | Locked / Inactive Account | If `users.is_active === false` (or `deleted_at !== null`), reject login with `403 ACCOUNT_LOCKED` (`"Tài khoản của bạn đã bị khóa. Vui lòng liên hệ quản trị viên."`). |
| **BR-05** | Rate Limiting | `POST /api/v1/auth/login` is throttled to `10 requests / minute` per IP; exceeding returns `429 TOO_MANY_REQUESTS`. |
| **BR-06** | Token Persistence | On success, store `access_token` and `refresh_token` securely via `tokenStorage` and persist `token_hash` in `refresh_tokens`. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Open Login Form & Toggle Password Visibility
- **Given** a `Guest` user clicks **`"Log in"`** on the navigation bar
- **When** the Login page loads
- **Then** the form displays `Email` and `Password` inputs (password masked by default) with a functional show/hide password toggle.

### AC-2: Happy Path — Successful Login
- **Given** a registered, active user enters valid `Email` and `Password`
- **When** the user clicks **`"Log in"`** (or presses `Enter`)
- **Then** the app calls `POST /api/v1/auth/login`, verifies the hashed password, identifies `users.role`, returns `200 OK` with `access_token`, `refresh_token`, and `user` profile
- **And** triggers role-based redirection (`US-AV2-002-002`).

### AC-3: Invalid Credentials (`401`)
- **Given** a user enters an unregistered email or incorrect password
- **When** the user clicks **`"Log in"`**
- **Then** the backend returns `401 INVALID_CREDENTIALS` and the UI displays `"Email hoặc mật khẩu không chính xác"` without clearing the `Email` field.

### AC-4: Locked Account (`403`) & Rate Limit (`429`)
- **Given** the user's account has `is_active = false`, **Then** `POST /api/v1/auth/login` returns `403 ACCOUNT_LOCKED` and shows a clear locked-account message.
- **Given** more than 10 login attempts occur within 1 minute, **Then** the API returns `429 TOO_MANY_REQUESTS` and the UI prompts the user to try again shortly.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Empty (Initial):** Clean login card (`#FFFDF5` on `#FAF6E9`) with Email, Password + eye toggle, Jade `#17634B` `"Log in"` button, and link to `"Register"`.
- **Loading:** `"Log in"` button shows spinner and disables double submission.
- **Loaded (Success):** Tokens saved; immediate navigation to role-appropriate landing page.
- **Error:** Crimson (`#C0392B`) alert banner for `401`/`403`/`429` or inline validation for empty/malformed email/password.

---

## 5. Technical Contract

- **Endpoint:** `POST /api/v1/auth/login` (`@Public()`, `@Throttle({ limit: 10, ttl: 60000 })`)
- **Request Body:**
  ```json
  {
    "email": "minhanh@example.com",
    "password": "Password123!"
  }
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "access_token": "eyJhbGciOi...",
      "refresh_token": "eyJhbGciOi...",
      "user": {
        "id": "usr_uuid_01",
        "email": "minhanh@example.com",
        "full_name": "Nguyễn Minh Anh",
        "role": "MEMBER",
        "avatar_url": null,
        "is_verified_artisan": false
      }
    }
  }
  ```
