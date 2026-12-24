# US-AV2-001-003 — Registration Form Validation and Duplicate Email Handling

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-001-003` |
| **Parent PRD** | [PRD-AV2-001 - User and Artisan Registration](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20User%20and%20Artisan%20Registration.md) |
| **REQ / Jira** | `REQ_01` / `AV-7`, `AV-8` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest` |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Dependencies** | `US-AV2-001-001`, `US-AV2-001-002`, `AV-29`–`AV-30` |

---

## 1. User Story

> **As a** user registering a Member or Artisan account,  
> **I want** immediate, clear validation feedback on invalid fields, mismatched passwords, and already-registered emails,  
> **So that** I can fix mistakes quickly without losing my entered data.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Email Format & Normalization | Email MUST match standard RFC format and be normalized (`trim().toLowerCase()`) before duplicate check and storage. |
| **BR-02** | Duplicate Email Guard | If an account with the normalized email already exists in `users`, `POST /api/v1/auth/register` MUST return `409 Conflict` (`EMAIL_ALREADY_EXISTS`) and MUST NOT create a duplicate user or orphaned `artisan_profiles` record. |
| **BR-03** | Full Name Rules | `Full Name` is required, trimmed, `2–100` characters, and cannot be whitespace-only. |
| **BR-04** | Password Policy & Match | `Password` MUST be at least `8` characters (recommended: letters + numbers). `Confirm Password` MUST exactly match `Password`. |
| **BR-05** | Phone Number Format (Artisan) | When Artisan mode is enabled, `Phone Number` MUST be a valid Vietnamese phone number format (10 digits starting with `0` or `+84` equivalent). |
| **BR-06** | Dual Validation | Both client-side validation (fast feedback) and server-side DTO validation (`class-validator`, returning `400 VALIDATION_ERROR`) MUST be enforced. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Duplicate Email Submission (`409 Conflict`)
- **Given** an account with email `minhanh@example.com` already exists in `users`
- **When** a user submits the registration form with `MinhAnh@example.com`
- **Then** the backend returns `409 Conflict` (`EMAIL_ALREADY_EXISTS`)
- **And** the UI highlights the `Email` field with `"Email này đã được đăng ký. Vui lòng sử dụng email khác hoặc đăng nhập."` while keeping other non-password inputs intact.

### AC-2: Password & Confirm Password Mismatch
- **Given** the user enters `Password123!` in `Password` and `Password456!` in `Confirm Password`
- **When** the user blurs the field or clicks `"Register"`
- **Then** submission is blocked and an inline error `"Mật khẩu xác nhận không khớp"` appears under `Confirm Password`.

### AC-3: Weak Password or Invalid Email
- **Given** the user enters an invalid email (e.g., `abc@`) or a password shorter than 8 characters
- **When** the user attempts to submit
- **Then** inline validation errors explain each requirement clearly and focus moves to the first invalid field.

### AC-4: Server-Side Validation Fallback (`400 VALIDATION_ERROR`)
- **Given** an API client sends malformed payload directly to `POST /api/v1/auth/register`
- **When** NestJS `ValidationPipe` processes the request
- **Then** the server returns `400 Bad Request` with structured field-level error details in the standard envelope.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Empty:** Helper hints under Password field showing minimum length requirement.
- **Loading:** Inputs locked/read-only while request is in flight.
- **Loaded:** Green check/neutral border when validation errors are resolved.
- **Error:** Crimson (`#C0392B`) input border + concise Vietnamese helper text directly beneath each offending input.

---

## 5. Technical Contract

- **Duplicate Email Error (`409 Conflict`):**
  ```json
  {
    "success": false,
    "error": {
      "code": "EMAIL_ALREADY_EXISTS",
      "message": "Email này đã được đăng ký."
    }
  }
  ```
- **Validation Error (`400 Bad Request`):**
  ```json
  {
    "success": false,
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Dữ liệu đăng ký không hợp lệ.",
      "details": [
        { "field": "email", "message": "Email không đúng định dạng" },
        { "field": "password", "message": "Mật khẩu phải có ít nhất 8 ký tự" }
      ]
    }
  }
  ```
