# PRD-AV2-001 — User and Artisan Registration

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV2-001` |
| **Epic** | `AV-2` — User & Account Management |
| **Requirement / Jira** | `REQ_01` / `AV-7` & `AV-8` — *"As a new user, I want to register an account using my email, full name, and password so that I can publish posts, comment, save craft villages, and create experience itineraries."* / *"As an artisan, I want to register an account using my email, phone number, full name, password, craft village type, and upload an image of my business household registration certificate."* |
| **Priority / Sprint** | **Must** — Sprint 1 |
| **Owner** | MN — Manh Nguyen (`manh.nguyen@hodfords.com`) |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Aligned with 20-REQ / 3-Role Team Scope & `Apex-Backend` Prisma Schema) |
| **Target Repositories** | `Apex-Backend` (NestJS/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + Auth UI) |

---

## 1. Business Objective & Problem Statement

To build a trustworthy cultural social network for Vietnamese traditional craft villages, **Apex Culture** needs a low-friction registration experience for everyday travelers (`MEMBER`) alongside a verifiable onboarding path for genuine craft village representatives (`ARTISAN`). Without a unified registration flow that supports optional artisan verification proof (`giấy đăng ký hộ kinh doanh`), unverified users could impersonate authentic artisans or legitimate travelers would face unnecessary friction.

**Goal:** Deliver a unified, secure **Account Registration** flow (`AV-7` & `AV-8`) that:
- Lets new users register a **Member** account using **Full Name**, **Email**, **Password**, and **Confirm Password** (with show/hide password toggle).
- Provides a toggle/checkbox option **`"I am a Craft Village Representative / Artisan"`** that dynamically reveals Artisan verification fields: **Phone Number**, **Craft Village Type**, and a **file upload field** for the **business household registration certificate image**.
- Validates inputs, prevents duplicate emails, securely hashes passwords, stores the user in `users` with default role `MEMBER` (and creates a `PENDING` `artisan_profiles` record flagged for Admin approval when Artisan is selected), displays a registration success message, and redirects to the **Login page**.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_01` / `AV-7`, `AV-8`)
- Entry point: **`"Register"`** button on the navigation bar (and link from the Login page).
- **Standard Member Registration (`AV-7`):**
  - Form fields: `Full Name`, `Email`, `Password`, `Confirm Password` (both password inputs have show/hide password toggle).
  - Optional checkbox/toggle: **`"I am a Craft Village Representative / Artisan"`** (unchecked by default).
- **Artisan Registration (`AV-8`):**
  - When `"I am a Craft Village Representative / Artisan"` is selected, reveal and require:
    - `Phone Number`
    - `Craft Village Type` (selected from `craft_types` / Craft Village Type dropdown)
    - `Business Household Registration Certificate Image` (file upload with image preview, format & size validation).
- **Server-Side Processing:**
  - Normalize email (`trim().toLowerCase()`) and check for duplicate email (`409 CONFLICT` if already registered).
  - Hash password securely (`bcrypt` / `argon2`) before saving to `users`.
  - Always assign default `users.role = 'MEMBER'` at registration time (least-privilege security; `ARTISAN` role is granted only after Admin approval in `REQ_16`).
  - When Artisan option is selected, create a linked `artisan_profiles` record with `verification_status = 'PENDING'`, craft type/name, phone number, and uploaded `business_license_url`.
- **Post-Registration Feedback:** Display a clear registration success message (noting pending Admin verification if Artisan was selected) and redirect to the **Login page** (`PRD-AV2-002`).

### 2.2. Out-of-Scope
- Social OAuth login (Google/Facebook/Apple) and email OTP verification (deferred beyond Sprint 1 baseline).
- Admin review/approval workflow for Artisan verification (`REQ_16` — Web Admin CMS).
- Forgot password / password reset flow (separate backlog item).

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Access Register page via `"Register"` button | ✅ | ❌ *(Redirect to Homepage)* | ❌ *(Redirect to Homepage)* | ❌ *(Redirect to Admin Dashboard)* |
| Register standard Member account (`AV-7`) | ✅ | — | — | — |
| Register Artisan account with certificate (`AV-8`) | ✅ | — | — | — |
| Receive `ARTISAN` role immediately on signup | ❌ *(Default `MEMBER`, flagged `PENDING`)* | — | — | — |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["Guest clicks 'Register' on Navigation Bar"] --> B["Render Registration Form:<br/>Full Name, Email, Password, Confirm Password (show/hide toggle),<br/>Checkbox: 'I am a Craft Village Representative / Artisan'"]
    B --> C{"Artisan option selected?"}
    C -- "No (AV-7 Member)" --> D["User fills basic fields & clicks 'Register'"]
    C -- "Yes (AV-8 Artisan)" --> E["Reveal Phone Number, Craft Village Type,<br/>and Business Household Registration Certificate upload"]
    E --> F["User fills all fields, uploads certificate & clicks 'Register'"]
    D --> G["Client-side validation (required, email, password match)"]
    F --> G
    G -- "Invalid" --> H["Show inline field errors"]
    G -- "Valid" --> I["POST /api/v1/auth/register (with uploaded certificate URL / multipart)"]
    I --> J{"Duplicate email in users table?"}
    J -- "Yes" --> K["Return 409 EMAIL_ALREADY_EXISTS -> Display inline error"]
    J -- "No" --> L["Hash password & INSERT into users (role = MEMBER)"]
    L --> M{"Is Artisan request?"}
    M -- "Yes" --> N["INSERT into artisan_profiles (verification_status = PENDING,<br/>craft_type, phone_number, business_license_url)"]
    M -- "No" --> O["Return 201 Created"]
    N --> O
    O --> P["Display Registration Success Message & Redirect to Login Page (AV-9)"]
```

---

## 5. Data Model Specification (`users`, `artisan_profiles`, `craft_types`)

Aligned with `Apex-Backend/prisma/schema.prisma`:

- **`users` (`User` model):**
  - `id: UUID` (PK)
  - `email: String @unique` (stored lowercase)
  - `password_hash: String` (bcrypt/argon2 hash)
  - `full_name: String`
  - `phone_number: String?` *(Note: ensure `phone_number` column is added to `users` or `artisan_profiles` in Prisma schema to support `AV-8`)*
  - `role: UserRole @default(MEMBER)` (`MEMBER` | `ARTISAN` | `ADMIN`)
  - `is_active: Boolean @default(true)`
  - `created_at`, `updated_at`
- **`artisan_profiles` (`ArtisanProfile` model — created when Artisan option is selected):**
  - `id: UUID` (PK)
  - `user_id: UUID @unique` (FK -> `users.id`)
  - `craft_name: String` *(mapped from selected `Craft Village Type` / `craft_types`)*
  - `business_license_url: String` *(URL of uploaded business household registration certificate image)*
  - `verification_status: VerificationStatus @default(PENDING)` (`PENDING` | `APPROVED` | `REJECTED`)
- **`craft_types` (`CraftType` model):**
  - Populates the `Craft Village Type` selector (`id`, `name`, `slug`).

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/craft-types` | `@Public()` | Fetch active list of Craft Village Types for the Artisan registration dropdown. |
| `POST` | `/api/v1/auth/register` | `@Public()` | Register a new `MEMBER` account (`AV-7`) or `MEMBER` + `PENDING` `ArtisanProfile` (`AV-8`). Supports `multipart/form-data` or pre-uploaded certificate image URL. |

---

## 7. User Stories Registry

| Story ID | Title | Jira | Priority | Linked File |
| :--- | :--- | :---: | :---: | :--- |
| `US-AV2-001-001` | Register New Member Account | `AV-7` | Must | [US-AV2-001-001](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20User%20and%20Artisan%20Registration/US-AV2-001-001%20-%20Register%20New%20Member%20Account.md) |
| `US-AV2-001-002` | Register Artisan Account with Verification Certificate | `AV-8` | Must | [US-AV2-001-002](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20User%20and%20Artisan%20Registration/US-AV2-001-002%20-%20Register%20Artisan%20Account%20with%20Verification%20Certificate.md) |
| `US-AV2-001-003` | Registration Form Validation and Duplicate Email Handling | `AV-7`, `AV-8` | Must | [US-AV2-001-003](../../05%20User%20Stories/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20User%20and%20Artisan%20Registration/US-AV2-001-003%20-%20Registration%20Form%20Validation%20and%20Duplicate%20Email%20Handling.md) |

---

## 8. Non-Functional Requirements & Open Questions

- **Security:** Password hashing with bcrypt (cost >= 10) or argon2id; server-side MIME & magic-byte validation for uploaded certificate images (JPEG/PNG/WebP, max 5 MB); never trust client-supplied `role` field.
- **Performance:** Registration API responds in < 1.5s (excluding large image upload latency).
- **Accessibility:** WCAG >= 4.5:1 contrast using *Imperial Jade & Gold* tokens (`Apex-Frontend/DESIGN.md`); accessible labels on show/hide password toggles and file upload dropzone.
- **Open Questions:**
  - [ ] Confirm whether `phone_number` should live on `users` or `artisan_profiles` in `Apex-Backend/prisma/schema.prisma`.
  - [ ] Confirm whether certificate image upload is sent inline as `multipart/form-data` to `POST /api/v1/auth/register` or via a dedicated pre-upload endpoint returning `business_license_url`.
  - [ ] Confirm whether `POST /api/v1/auth/register` should strictly redirect to the Login page (per `AV-7`/`AV-8` Step 5) instead of auto-logging in the user immediately.
