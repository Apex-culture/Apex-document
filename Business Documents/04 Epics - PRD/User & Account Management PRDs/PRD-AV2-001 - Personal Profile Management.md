# PRD-AV2-001 — Personal Profile Management

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV2-001` |
| **Epic** | `AV-2` — User & Account Management |
| **Requirement / Jira** | `REQ_03` / `AV-10` — *"As a Member / Artisan, I want to view and update my avatar and bio, and review my published posts or saved craft villages."* |
| **Priority / Sprint** | **Should** — Sprint 1 |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Aligned with 20-REQ / 3-Role Team Scope) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Mobile & Web Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

Authenticated Members and Artisan representatives need a dedicated **Personal Profile** hub to manage how their identity appears to the community (display name, avatar, short bio, and `"Verified Artisan"` badge) and to quickly revisit their authored posts and bookmarked craft villages without searching through the public feed again.

**Goal:** Deliver a **Personal Profile Management** flow accessible from the top-right corner (and Profile tab) that:
- Displays basic user info (`Avatar`, `Name`, `Bio`, and `"Verified Artisan"` badge when verified) alongside 2 tabs: **`"My Posts"`** (*Bài viết của tôi*) and **`"Saved"`** (*Đã lưu*).
- Allows editing `display_name` (`full_name`), `avatar_url`, and short `bio`, then clicking **`"Save Changes"`** (*Lưu thay đổi*) to persist to the database with a success notification.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_03` / `AV-10`)
- Entry point from the top-right corner (and Mobile Profile tab) opening `"Personal Profile"`.
- Display basic profile card: `Avatar`, `Display Name`, `Short Bio`, and `"Verified Artisan"` badge (if `role === 'ARTISAN'` / `is_verified_artisan === true`).
- Two profile content tabs:
  - **`"My Posts"`**: lists posts authored by the current user (`Published`, `Draft`, `Pending`, `Hidden`).
  - **`"Saved"`**: lists bookmarked craft villages and posts (`REQ_12`).
- Edit profile form allowing updates to `full_name` (display name), `avatar_url`, and `bio` with `"Save Changes"` button, database persistence, and success feedback.

### 2.2. Out-of-Scope
- Changing email address or password from the profile edit form.
- Public follower/following counts or direct messaging.
- E-commerce storefronts or Artisan product catalogs.

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Access Personal Profile page | ❌ *(Login Prompt)* | ✅ | ✅ | ✅ |
| See `"Verified Artisan"` badge | ❌ | ❌ | ✅ *(If verified)* | ❌ |
| View `"My Posts"` & `"Saved"` tabs | ❌ | ✅ | ✅ | ✅ |
| Edit & save own Display Name, Avatar, Bio | ❌ (`401`) | ✅ | ✅ | ✅ |
| Edit another user's profile | ❌ (`401`) | ❌ (`403`) | ❌ (`403`) | ❌ *(Via CMS `REQ_16`)* |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User taps Profile icon (top-right corner)"] --> B{"Authenticated?"}
    B -- "No (Guest)" --> L["Prompt Sign In / Demo Login (REQ_02)"]
    B -- "Yes" --> C["GET /api/v1/users/me (requireAuth)"]
    C --> D["Render Avatar, Name, Bio, 'Verified Artisan' badge (if applicable)<br/>+ 2 Tabs: 'My Posts' & 'Saved'"]
    D --> T{"User switches tab"}
    T -- "'My Posts'" --> MP["GET /api/v1/posts/me"]
    T -- "'Saved'" --> SV["GET /api/v1/bookmarks/me"]
    D --> E["User edits Display Name / Avatar / Bio & clicks 'Save Changes'"]
    E --> V{"Valid inputs?"}
    V -- "No" --> ERR["Show inline validation error (400)"]
    V -- "Yes" --> P["PATCH /api/v1/users/me"]
    P --> OK["Update DB & show success message"]
```

---

## 5. Data Model Specification (`users`)

- `id: String @id @default(uuid())`
- `full_name: String` *(Display Name, required, 2–80 chars)*
- `avatar_url: String?` *(Optional image URL / uploaded media path)*
- `bio: String?` *(Optional short bio, max 300 chars)*
- `role: UserRole` (`MEMBER | ARTISAN | ADMIN`)
- `is_verified_artisan: Boolean @default(false)` *(Controls `"Verified Artisan"` badge)*

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Endpoint | Auth | Purpose |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/users/me` | `requireAuth` | Fetch current user profile (`id`, `full_name`, `avatar_url`, `bio`, `role`, `is_verified_artisan`). |
| `PATCH` | `/api/v1/users/me` | `requireAuth` | Update `full_name`, `avatar_url`, and `bio` for the authenticated user. |
| `GET` | `/api/v1/posts/me` | `requireAuth` | Fetch user's authored posts for `"My Posts"` tab. |
| `GET` | `/api/v1/bookmarks/me` | `requireAuth` | Fetch user's saved craft villages & posts for `"Saved"` tab. |
