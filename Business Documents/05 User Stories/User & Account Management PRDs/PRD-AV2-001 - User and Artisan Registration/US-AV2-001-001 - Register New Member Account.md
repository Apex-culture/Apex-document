# US-AV2-001-001 — Register New Member Account

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-001-001` |
| **Parent PRD** | [PRD-AV2-001 - User and Artisan Registration](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20User%20and%20Artisan%20Registration.md) |
| **REQ / Jira** | `REQ_01` / `AV-7` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest` -> `Member` |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Dependencies** | `AV-29`–`AV-30` (BE Base & FE `HttpService`), `PRD-AV2-002` (Login Page redirect target) |

---

## 1. User Story

> **As a** new user (`Guest`),  
> **I want to** register an account using my email, full name, and password,  
> **So that** I can publish posts, comment, save craft villages, and create experience itineraries.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Navigation Entry | Clicking the **`"Register"`** button on the navigation bar navigates to the Registration page. |
| **BR-02** | Required Member Fields | The registration form MUST display: **Full Name**, **Email**, **Password**, **Confirm Password** (both with show/hide password toggle), and the optional checkbox **`"I am a Craft Village Representative / Artisan"`** (unchecked by default). |
| **BR-03** | Default Role Assignment | Every newly registered account is saved to the `users` table with default `role = 'MEMBER'` and `is_active = true`. Client-supplied role overrides MUST be ignored. |
| **BR-04** | Password Security | Passwords MUST be hashed on the server (`bcrypt` / `argon2`) before persisting to `users.password_hash`. Plaintext passwords MUST NEVER be stored or returned in API responses. |
| **BR-05** | Post-Registration Flow | Upon successful registration (`201 Created`), display a clear registration success message and redirect the user to the **Login page** (`AV-9`). |
| **BR-06** | Authenticated Guard | Users who are already logged in visiting `/register` are redirected to the Homepage (or Admin Dashboard for `ADMIN`). |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Open Registration Form from Navigation Bar
- **Given** a `Guest` user is browsing Apex Culture
- **When** the user clicks the **`"Register"`** button on the navigation bar
- **Then** the system displays the registration form containing `Full Name`, `Email`, `Password` (with show/hide toggle), `Confirm Password` (with show/hide toggle), and the unchecked option `"I am a Craft Village Representative / Artisan"`.

### AC-2: Happy Path — Register Standard Member Account
- **Given** the `Guest` user is on the Registration page with `"I am a Craft Village Representative / Artisan"` unchecked
- **When** the user enters a valid `Full Name`, unique `Email`, valid `Password`, matching `Confirm Password`, and clicks **`"Register"`**
- **Then** the app sends `POST /api/v1/auth/register`, the backend checks for duplicate emails, hashes the password, saves the user in `users` with `role = 'MEMBER'`, and returns `201 Created`
- **And** the UI displays a registration success message and redirects to the **Login page**.

### AC-3: Show/Hide Password Toggle
- **Given** the user is typing in `Password` or `Confirm Password`
- **When** the user clicks the eye icon toggle on either field
- **Then** the field switches between masked (`••••••`) and plain text visibility without clearing the entered text.

### AC-4: Server / Network Error Handling
- **Given** the API fails with a network error or `5xx`
- **When** the user submits the form
- **Then** the submit button re-enables, form inputs remain preserved, and a user-friendly Vietnamese error toast/banner is shown.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Empty (Initial):** Clean centered card (`#FFFDF5` on `#FAF6E9` canvas) with clear field labels, placeholders, and Jade `#17634B` primary `"Register"` CTA.
- **Loading:** `"Register"` button displays a loading spinner and is disabled while submitting to prevent duplicate requests.
- **Loaded (Success):** Success banner/toast (`"Đăng ký tài khoản thành công! Vui lòng đăng nhập."`) followed by redirect to Login.
- **Error:** Inline field validation errors (`#C0392B`) or API error banner with inputs preserved.

---

## 5. Technical Contract

- **Endpoint:** `POST /api/v1/auth/register` (`@Public()`)
- **Request Body (`application/json`):**
  ```json
  {
    "full_name": "Nguyễn Minh Anh",
    "email": "minhanh@example.com",
    "password": "Password123!",
    "confirm_password": "Password123!",
    "is_artisan": false
  }
  ```
- **Success Response (`201 Created`):**
  ```json
  {
    "success": true,
    "data": {
      "id": "usr_uuid_01",
      "full_name": "Nguyễn Minh Anh",
      "email": "minhanh@example.com",
      "role": "MEMBER",
      "artisan_verification_status": null
    }
  }
  ```
