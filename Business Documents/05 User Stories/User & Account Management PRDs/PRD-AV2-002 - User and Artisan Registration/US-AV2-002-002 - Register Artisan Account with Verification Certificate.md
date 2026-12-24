# US-AV2-002-002 — Register Artisan Account with Verification Certificate

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-002-002` |
| **Parent PRD** | [PRD-AV2-002 - User and Artisan Registration](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-002%20-%20User%20and%20Artisan%20Registration.md) |
| **REQ / Jira** | `REQ_01` / `AV-8` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest` -> `Member` *(Pending `Artisan` verification)* |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Dependencies** | `REQ_16` (Admin Artisan Verification CMS), `craft_types` table, File Storage Service, `AV-29`–`AV-30` |

---

## 1. User Story

> **As an** artisan (`Guest` representing a traditional craft village),  
> **I want to** register an account using my email, phone number, full name, password, craft village type, and upload an image of my business household registration certificate,  
> **So that** my account is flagged for Admin verification and I can earn the Verified Artisan (`Nghệ nhân xác thực`) status on Apex Culture.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Artisan Fields Toggle | When the user checks **`"I am a Craft Village Representative / Artisan"`**, the form MUST reveal and require: **Phone Number**, **Craft Village Type**, and **Business Household Registration Certificate Image** upload. |
| **BR-02** | Least-Privilege Role | Upon registration, the account MUST still be saved to `users` with default `role = 'MEMBER'`. It MUST NEVER be granted `role = 'ARTISAN'` until an Admin approves the verification request (`REQ_16`). |
| **BR-03** | Pending Verification Flag | The backend MUST create an `artisan_profiles` record linked to `users.id` with `verification_status = 'PENDING'`, the selected `craft_name` / craft village type, phone number, and uploaded `business_license_url` inside a single atomic DB transaction. |
| **BR-04** | Certificate Upload Rules | Accepted image formats: `JPEG`, `PNG`, `WebP`; maximum file size `5 MB`. UI MUST display a thumbnail preview and allow replacing/removing the selected image before submission. |
| **BR-05** | Privacy Protection | `phone_number` and `business_license_url` are strictly private (Decree 13/2023/ND-CP) and MUST only be accessible to the account owner and `ADMIN` reviewers (`REQ_16`). |
| **BR-06** | Post-Registration Flow | Upon success (`201 Created`), display a success message confirming registration and noting that Artisan verification is pending Admin approval, then redirect to the **Login page** (`AV-9`). |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Reveal Artisan Verification Fields
- **Given** a `Guest` user is on the Registration page
- **When** the user checks **`"I am a Craft Village Representative / Artisan"`**
- **Then** the form dynamically reveals `Phone Number`, `Craft Village Type` (populated from `GET /api/v1/craft-types`), and the file upload field for the **Business Household Registration Certificate Image**.

### AC-2: Happy Path — Register Artisan Account with Certificate
- **Given** the Artisan option is selected
- **When** the user enters valid `Full Name`, `Email`, `Phone Number`, `Password`, `Confirm Password`, selects a `Craft Village Type`, uploads a valid certificate image (`<= 5 MB`, JPG/PNG/WebP), and clicks **`"Register"`**
- **Then** the backend validates uniqueness of `email`, hashes the password, stores the certificate image, creates the `users` record (`role = 'MEMBER'`) and the `artisan_profiles` record (`verification_status = 'PENDING'`, `business_license_url`) atomically, and returns `201 Created`
- **And** the UI displays a registration success message (informing the user that their Artisan verification is pending Admin review) and redirects to the **Login page**.

### AC-3: Invalid Certificate File Type or Size
- **Given** the Artisan option is selected
- **When** the user selects a non-image file (e.g., `.pdf`, `.exe`) or an image exceeding `5 MB`
- **Then** the UI rejects the file immediately and displays a clear inline error (`"Chỉ hỗ trợ ảnh JPG, PNG, WebP dung lượng tối đa 5MB"`).

### AC-4: Missing Required Artisan Fields
- **Given** the Artisan option is checked
- **When** the user leaves `Phone Number`, `Craft Village Type`, or the certificate image empty and clicks **`"Register"`**
- **Then** submission is blocked and inline validation messages highlight each missing required field.

### AC-5: Unchecking Artisan Option
- **Given** the user previously checked the Artisan option and filled Artisan fields
- **When** the user unchecks `"I am a Craft Village Representative / Artisan"` and submits
- **Then** the Artisan-only fields are hidden and not validated/submitted; a standard `MEMBER` account is created without an `artisan_profiles` record.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Empty (Artisan section expanded):** Dashed antique-gold (`#D6B85A`) / jade upload dropzone with clear instructions (`"Tải lên ảnh Giấy đăng ký hộ kinh doanh (JPG/PNG/WebP, tối đa 5MB)"`).
- **Loading:** Upload/submit progress indicator while certificate uploads and registration completes; submit button disabled.
- **Loaded (File Selected & Success):** Selected certificate thumbnail preview with `"Đổi ảnh"` / `"Xóa"` controls; success toast confirming registration + pending Admin verification before redirect to Login.
- **Error:** Inline validation messages for invalid phone, missing craft type, or invalid file format/size; upload failure retry option.

---

## 5. Technical Contract

- **Craft Types Endpoint:** `GET /api/v1/craft-types` (`@Public()`)
- **Registration Endpoint:** `POST /api/v1/auth/register` (`@Public()`, `multipart/form-data` or JSON with uploaded `business_license_url`)
- **Request Fields (Artisan Mode):**
  - `full_name`: `"Nguyễn Văn Bảy"`
  - `email`: `"nghenhan.bay@example.com"`
  - `phone_number`: `"0905123456"`
  - `password`: `"Password123!"`
  - `confirm_password`: `"Password123!"`
  - `is_artisan`: `true`
  - `craft_name` / `craft_type_id`: `"Gốm sứ truyền thống"`
  - `business_license_image` *(file)* or `business_license_url` *(string)*
- **Success Response (`201 Created`):**
  ```json
  {
    "success": true,
    "data": {
      "id": "usr_uuid_02",
      "full_name": "Nguyễn Văn Bảy",
      "email": "nghenhan.bay@example.com",
      "role": "MEMBER",
      "artisan_verification_status": "PENDING"
    }
  }
  ```
