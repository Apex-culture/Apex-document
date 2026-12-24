# PRD-AV2-002 — User Login, Role-Based Redirect, and Logout

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV2-002` |
| **Epic** | `AV-2` — User & Account Management |
| **Requirement / Jira** | `REQ_02` / `AV-9` — *"As a registered user, I want to log in with my email and password to access the system according to my permissions, and log out securely when finished."* |
| **Priority / Sprint** | **Must** — Sprint 1 |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Aligned with 20-REQ / 3-Role Team Scope & `Apex-Backend` Auth Module) |
| **Target Repositories** | `Apex-Backend` (NestJS/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + Auth UI) |

---

## 1. Business Objective & Problem Statement

Registered **Members**, **Artisans**, and **Admins** need a fast, secure way to authenticate into **Apex Culture**, land immediately on the workspace matching their permissions, see their active account state clearly, and terminate their session safely when finished. Without strict role-based routing and server-side token revocation on logout, users risk unauthorized access or lingering sessions on shared devices.

**Goal:** Deliver a complete **Login & Logout** experience (`AV-9`) that:
- Displays a clean login form with **Email** and **Password** fields (including a show/hide password toggle).
- Validates credentials against `users`, verifies the hashed password, checks account active status (`is_active`), and identifies the user's role (`MEMBER`, `ARTISAN`, `ADMIN`).
- Redirects **Member / Artisan** to the **Homepage** (or `returnUrl` if prompted from a protected action) and **Admin** to the **Admin Dashboard**, while displaying the user's name and a **`"Log out"`** button in the top navigation bar.
- Revokes the active session/refresh token on the backend, clears client-side tokens, and redirects to the **Homepage** when clicking **`"Log out"`**.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_02` / `AV-9`)
- **Login Entry & Form:**
  - Clicking **`"Log in"`** opens the Login form with `Email` and `Password` fields + show/hide password toggle.
- **Credential Verification & Token Issuance:**
  - Validate email format, verify hashed password against `users.password_hash`, reject inactive/locked accounts (`is_active = false` -> `403 ACCOUNT_LOCKED`), and issue JWT `access_token` + `refresh_token` (stored hashed in `refresh_tokens`).
  - Rate-limit login attempts (`10 requests / minute` per IP, returning `429 TOO_MANY_REQUESTS`).
- **Role-Based Post-Login Redirect & Header State:**
  - `MEMBER` / `ARTISAN` -> Redirect to **Homepage** (or safe internal `returnUrl` if redirected from an auth-gated action like `"Save Village"` or `"Comment"`).
  - `ADMIN` -> Redirect to **Admin Dashboard**.
  - Top-right navigation corner displays the authenticated user's display name (`full_name`) and a **`"Log out"`** button.
- **Secure Logout:**
  - Clicking **`"Log out"`** calls `POST /api/v1/auth/logout` to revoke the refresh token (`revoked_at = now()`), clears local auth storage (`tokenStorage`), resets cached user queries, and redirects to the **Homepage**.

### 2.2. Out-of-Scope
- Multi-factor authentication (MFA / 2FA) and passwordless magic links.
- "Log out from all devices" session management dashboard (Sprint 2+ enhancement).
- Forgot password / reset password email flow.

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Open Login page & submit credentials | ✅ | ❌ *(Already logged in)* | ❌ *(Already logged in)* | ❌ *(Already logged in)* |
| Post-login landing destination | — | **Homepage** (or `returnUrl`) | **Homepage** (or `returnUrl`) | **Admin Dashboard** |
| View username & `"Log out"` in top corner | ❌ *(Shows `"Log in"` / `"Register"`)* | ✅ | ✅ | ✅ |
| Click `"Log out"` to terminate session | ❌ | ✅ -> Homepage | ✅ -> Homepage | ✅ -> Homepage |
| Access Admin Dashboard | ❌ (`401`) | ❌ (`403 FORBIDDEN`) | ❌ (`403 FORBIDDEN`) | ✅ |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User clicks 'Log in'"] --> B["Display Login Form:<br/>Email + Password (with show/hide toggle)"]
    B --> C["User enters credentials & clicks 'Log in'"]
    C --> D["POST /api/v1/auth/login"]
    D --> E{"Valid email & hashed password?"}
    E -- "No" --> F["Return 401 INVALID_CREDENTIALS<br/>Show generic error (no email enumeration)"]
    E -- "Yes" --> G{"Account active (is_active = true)?"}
    G -- "No" --> H["Return 403 ACCOUNT_LOCKED<br/>Show locked account message"]
    G -- "Yes" --> I["Issue access_token + refresh_token<br/>Save tokenHash in refresh_tokens"]
    I --> J{"Check users.role"}
    J -- "MEMBER / ARTISAN" --> K["Redirect to Homepage (or safe returnUrl)"]
    J -- "ADMIN" --> L["Redirect to Admin Dashboard"]
    K --> M["Top corner shows Username + 'Log out' button"]
    L --> M
    M --> N["User clicks 'Log out'"]
    N --> O["POST /api/v1/auth/logout (revoke refresh_token)<br/>Clear local tokens & query cache"]
    O --> P["Redirect to Homepage (Guest navigation state)"]
```

---

## 5. Data Model Alignment (`users` & `refresh_tokens`)

Aligned with `Apex-Backend/prisma/schema.prisma`:

- **`users` (`User` model):**
  - Read: `id`, `email`, `password_hash`, `full_name`, `role`, `avatar_url`, `is_active`, `deleted_at`.
  - Joined optional `artisan_profiles.verification_status` to compute `is_verified_artisan: boolean` in the auth user payload.
- **`refresh_tokens` (`RefreshToken` model):**
  - `id: UUID` (PK)
  - `user_id: UUID` (FK -> `users.id`)
  - `token_hash: String @unique`
  - `expires_at: DateTime`
  - `revoked_at: DateTime?` (populated on `POST /api/v1/auth/logout` or token rotation via `POST /api/v1/auth/refresh`).

---

## 6. REST API Contract Summary (`/api/v1`)

Aligned with `Apex-Backend/src/modules/auth/controllers/auth.controller.ts`:

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/login` | `@Public()` | Authenticate with email & password (throttled: 10 req/min). Returns `access_token`, `refresh_token`, and `user` (including `role`). |
| `POST` | `/api/v1/auth/refresh` | `@Public()` | Rotate refresh token and issue a new token pair (throttled: 20 req/min). |
| `POST` | `/api/v1/auth/logout` | `Bearer JWT` | Revoke the user's refresh token in `refresh_tokens` and confirm logout. |
| `GET` | `/api/v1/auth/me` | `Bearer JWT` | Retrieve the current authenticated user's profile and role on app startup/reload. |

---

## 7. User Stories Registry

| Story ID | Title | Jira | Priority | Linked File |
| :--- | :--- | :---: | :---: | :--- |
| `US-AV2-002-001` | Log In with Email and Password | `AV-9` | Must | [US-AV2-002-001](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout/US-AV2-002-001%20-%20Log%20In%20with%20Email%20and%20Password.md) |
| `US-AV2-002-002` | Role-Based Post-Login Redirect and Session Navigation | `AV-9` | Must | [US-AV2-002-002](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout/US-AV2-002-002%20-%20Role-Based%20Post-Login%20Redirect%20and%20Session%20Navigation.md) |
| `US-AV2-002-003` | Log Out Securely and Terminate Session | `AV-9` | Must | [US-AV2-002-003](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20Login%2C%20Role-Based%20Redirect%2C%20and%20Logout/US-AV2-002-003%20-%20Log%20Out%20Securely%20and%20Terminate%20Session.md) |

---

## 8. Non-Functional Requirements & Open Questions

- **Security:**
  - Generic error message on wrong email or password (`"Email hoặc mật khẩu không chính xác"`) to prevent user enumeration.
  - Validate `returnUrl` to allow only relative internal paths (prevent Open Redirect attacks).
  - Never log passwords or raw JWT/refresh tokens.
- **Performance:** Login and logout API responses complete in < 1s under normal load.
- **Accessibility:** Keyboard-accessible form (`Enter` submits), clear focus rings, accessible toggle button for show/hide password (`aria-label`).
- **Open Questions:**
  - [ ] Confirm whether `ADMIN` login from Mobile app should display an informational notice directing to Web Admin CMS or redirect to Homepage.
  - [ ] Confirm exact access token TTL (e.g., 15m) and refresh token TTL (e.g., 7d) across `Apex-Backend` and `Apex-Frontend`.
