# US-AV2-001-002 — Update Display Name, Avatar, and Bio

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-001-002` |
| **Parent PRD** | [PRD-AV2-001 - Personal Profile Management](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management.md) |
| **REQ / Jira** | `REQ_03` / `AV-10` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `US-AV2-001-001`, `REQ_02` (JWT Auth) |

---

## 1. User Story

> **As a** Member / Artisan,  
> **I want to** edit my display name, avatar, and short bio and click `"Save Changes"`,  
> **So that** my personal profile stays up to date in the database.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Editable Fields | Users may edit `full_name` (Display Name), `avatar_url` (Avatar), and `bio` (Short Bio). |
| **BR-02** | Input Validation | `full_name` is required (2–80 characters, trimmed); `bio` max length is 300 characters; `avatar_url` must be a valid image URL or uploaded asset path. |
| **BR-03** | Ownership Enforcement | Updates apply strictly to `req.user.id` from the verified JWT token; users cannot modify another user's profile or elevate their own `role`. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Save Valid Profile Changes
- **Given** I am signed in and editing my `"Personal Profile"`
- **When** I update my Display Name, Avatar, and/or Short Bio with valid values and click **`"Save Changes"`** (*Lưu thay đổi*)
- **Then** the app sends `PATCH /api/v1/users/me`, persists the changes in PostgreSQL, updates the UI state immediately, and displays a success message.

### AC-2: Validation Error — Blank or Oversized Input (`400`)
- **Given** I clear the Display Name field or enter a Bio exceeding 300 characters
- **When** I click `"Save Changes"`
- **Then** submission is blocked (or API returns `400 VALIDATION_ERROR`) and an inline validation message is shown without losing my current edits.

### AC-3: Expired Session / Locked Account (`401` / `403`)
- **Given** my JWT token has expired or my account was locked by Admin
- **When** I click `"Save Changes"`
- **Then** `PATCH /api/v1/users/me` returns `401` or `403 ACCOUNT_LOCKED` and prompts re-authentication.

### AC-4: Network / Server Error (`5xx`)
- **Given** the network drops or server returns `500`
- **When** I click `"Save Changes"`
- **Then** a clear error alert is displayed and form inputs remain editable so I can retry.

---

## 4. Technical Contract

- **Endpoint:** `PATCH /api/v1/users/me` (`requireAuth`)
- **Request Body:** `{ full_name?: string, avatar_url?: string | null, bio?: string | null }`
- **Response (`200 OK`):** `{ success: true, data: { id, full_name, avatar_url, bio, role, is_verified_artisan } }`
