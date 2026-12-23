# PRD-AV4-001 — Post Comments and Discussion

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV4-001` |
| **Epic** | `AV-4` — Social Feed & Community Sharing |
| **Requirement / Jira** | `REQ_11` / `AV-18` — *"Là 1 người dùng, tôi muốn viết, chỉnh sửa và xóa bình luận dưới mỗi bài viết để hỏi thêm kinh nghiệm đi trải nghiệm hoặc góp ý thông tin."* |
| **Priority / Sprint** | **Must** — Sprint 1 *(Report resolution queue linked to `REQ_13` & `REQ_19` in Sprint 3)* |
| **Owner** | NT |
| **Status** | Ready for Development |
| **Version** | v2.0 (2026-12-23 — Updated to 20-REQ / 3-Role Target User Scope) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

In **Apex Culture (Mạng xã hội Làng nghề Truyền thống & AI Trip Planner)**, Members and Verified Artisans publish real-world travel stories, craft workshop experiences, and cultural notes (`REQ_08`, `REQ_09`). Readers preparing for a craft village visit need a direct way to ask practical questions (e.g., visiting hours, workshop tips, how to reach the artisan's house, seasonal craft schedules) or contribute factual cultural feedback.

**Goal:** Deliver a fast, reliable, safe **Comments Section** at the bottom of every `PUBLISHED` Post Detail page where:
- **Members**, **Artisans**, and **Admins** can read, post, edit, and delete their own comments, and report inappropriate/inaccurate comments written by other users.
- **Guests** can read all public comments freely and see a clear **`'Đăng nhập để bình luận'`** (*"Log in to comment"*) prompt to convert them into registered community members.
- Verified **Artisans** are visually distinguished with the **`'Nghệ nhân xác thực'`** (*Verified Artisan*) badge so travelers immediately recognize authoritative answers from local craftspeople.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_11` / `AV-18`)
- Display the **Comments Section** at the bottom of the Post Detail page with:
  1. Total active comment count (`Bình luận (N)`).
  2. Paginated list of active comments (showing author avatar, display name, `'Nghệ nhân xác thực'` badge if verified Artisan, timestamp, `'Đã chỉnh sửa'` label if edited, comment text, and contextual actions).
  3. New comment input box with character limit (`1..500` chars) and `'Gửi'` (*Send*) button for logged-in users.
- Persist new comments to the `comments` table and display them immediately while atomically updating `posts.comments_count`.
- Show read-only comments + **`'Đăng nhập để bình luận'`** prompt for unauthenticated Guests.
- Allow comment authors to **edit** (inline, marks `is_edited = true`) and **delete** (with confirmation dialog, soft delete) their own comments.
- Display the **`'Báo cáo vi phạm'`** (*Report*) button on comments written by other users, persisting reports to the shared **`reports`** table (aligned 100% with `REQ_13` & `REQ_19`).

### 2.2. Out-of-Scope (Post-MVP / Future Iterations)
- Multi-level nested/threaded replies (`parent_comment_id`).
- Image/video/sticker uploads inside comments.
- Real-time WebSocket comment streaming and @mention push notifications.
- Liking individual comments (Like applies to Posts under `REQ_12` / `PRD-AV4-002`).
- Comments directly on Craft Village Detail pages without a post *(Note: Craft Village Detail `REQ_07` displays community posts tagged with that village; users comment under those posts. If village-level comments are added in a later sprint, `comments` can be extended cleanly without breaking `post_id`.)*

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Read comments & total count on a `PUBLISHED` post | ✅ | ✅ | ✅ | ✅ |
| Create a new comment | ❌ *(Shows `'Đăng nhập để bình luận'`)* | ✅ | ✅ *(Shows `'Nghệ nhân xác thực'` badge if verified)* | ✅ |
| Edit own comment (`comment.user_id === currentUser.id`) | ❌ | ✅ | ✅ | ✅ |
| Edit another user's comment | ❌ | ❌ (`403`) | ❌ (`403`) | ❌ (`403`) |
| Delete own comment (`comment.user_id === currentUser.id`) | ❌ | ✅ | ✅ | ✅ |
| Delete/Hide another user's comment | ❌ | ❌ (`403`) | ❌ (`403`) | ✅ *(Moderation `REQ_19`)* |
| Report another user's comment (`'Báo cáo vi phạm'`) | ❌ *(Hidden / login prompt)* | ✅ *(Max 1 report per comment)* | ✅ *(Max 1 report per comment)* | ❌ *(Moderates directly)* |
| Report own comment | ❌ | ❌ (`400`) | ❌ (`400`) | ❌ |

> **Account Lock Guard (`REQ_16`):** If a user account has `status = 'LOCKED'`, `requireAuth` rejects all write requests with `403 ACCOUNT_LOCKED`.

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User opens PUBLISHED Post Detail Page (REQ_08)"] --> B["GET /api/v1/posts/:postId/comments"]
    B --> C{"Is User Logged In?"}

    C -- "No (Guest)" --> G1["Render comments list (read-only)<br/>Show 'Đăng nhập để bình luận' prompt"]
    G1 --> G2["Guest clicks 'Đăng nhập để bình luận'"]
    G2 --> G3["Redirect to Login (REQ_02) with returnUrl<br/>Return to Post Detail after sign-in"]

    C -- "Yes (Member / Artisan / Admin)" --> U1["Render comments list + Input Box"]
    U1 --> ACT1["Write New Comment"]
    U1 --> ACT2["Own Comment: Edit / Delete"]
    U1 --> ACT3["Other User's Comment: 'Báo cáo vi phạm'"]

    ACT1 --> C1["Trim & validate 1..500 chars"]
    C1 --> C2["POST /api/v1/posts/:postId/comments"]
    C2 --> C3["Insert into comments + increment posts.comments_count"]
    C3 --> C4["Prepend immediately to list & update count"]

    ACT2 --> E1{"Edit or Delete?"}
    E1 -- "Edit" --> E2["Inline editor -> PATCH /api/v1/comments/:id"]
    E2 --> E3["Update content + set is_edited=true ('Đã chỉnh sửa')"]
    E1 -- "Delete" --> D1["Confirm Dialog -> DELETE /api/v1/comments/:id"]
    D1 --> D2["Soft delete (deleted_at) + decrement posts.comments_count"]

    ACT3 --> R1["Open Report Popup (4 reasons + optional note)"]
    R1 --> R2["POST /api/v1/reports (target_type='COMMENT')"]
    R2 --> R3["Insert into reports (PENDING) -> Admin CMS (REQ_19)"]
```

---

## 5. Data Model Specification (PostgreSQL + Prisma)

> **Table Naming Alignment:** Directly matches the 20-REQ specification (`users`, `posts`, `comments`, `reports`).

### 5.1. Prisma Models

```prisma
enum ReportTargetType {
  POST
  COMMENT
}

enum ReportReason {
  INACCURATE_INFO      // Thông tin làng nghề chưa chính xác
  SPAM_AD              // Spam / Quảng cáo
  INAPPROPRIATE_LANGUAGE // Ngôn từ không phù hợp
  COPYRIGHT_VIOLATION  // Vi phạm bản quyền
}

enum ReportStatus {
  PENDING
  RESOLVED
  DISMISSED
}

model Comment {
  id         String    @id @default(cuid())
  post_id    String
  user_id    String
  content    String    @db.VarChar(500)
  is_edited  Boolean   @default(false)
  created_at DateTime  @default(now())
  updated_at DateTime  @updatedAt
  deleted_at DateTime?

  post Post @relation(fields: [post_id], references: [id], onDelete: Cascade)
  user User @relation(fields: [user_id], references: [id], onDelete: Cascade)

  @@index([post_id, deleted_at, created_at(sort: Desc)])
  @@index([user_id])
  @@map("comments")
}

model Report {
  id          String           @id @default(cuid())
  reporter_id String
  target_type ReportTargetType
  target_id   String           // References posts.id or comments.id
  reason      ReportReason
  note        String?          @db.VarChar(300)
  status      ReportStatus     @default(PENDING)
  created_at  DateTime         @default(now())
  updated_at  DateTime         @updatedAt

  reporter User @relation(fields: [reporter_id], references: [id], onDelete: Cascade)

  @@unique([reporter_id, target_type, target_id])
  @@index([status, target_type, created_at(sort: Desc)])
  @@index([target_type, target_id])
  @@map("reports")
}
```

### 5.2. Required Fields on Related Tables
- **`posts` (`REQ_08`–`REQ_10`, `REQ_18`):** `status` (`DRAFT` | `PENDING` | `PUBLISHED` | `REJECTED` | `HIDDEN`), `comments_count Int @default(0)`.
- **`users` (`REQ_01`–`REQ_03`, `REQ_16`):** `role` (`MEMBER` | `ARTISAN` | `ADMIN`), `full_name`, `avatar_url`, `is_verified_artisan Boolean @default(false)`, `status` (`ACTIVE` | `LOCKED`).

### 5.3. Data Integrity & Privacy Rules
1. **Soft Delete (`deleted_at`):** Deleting a comment sets `deleted_at = NOW()` so Admin moderation (`REQ_19`) retains audit evidence for linked `reports` while all public queries strictly filter `deleted_at: null`.
2. **Atomic Counter Synchronization:** Comment creation and soft deletion MUST execute inside `prisma.$transaction` so `posts.comments_count` stays exact and never drops below `0`.
3. **Author Projection Privacy:** Public comment responses MUST ONLY expose `{ id, full_name, avatar_url, role, is_verified_artisan }` — never `email`, `phone`, `password_hash`, or `business_license_url`.
4. **Shared `reports` Table (`REQ_11` + `REQ_13` + `REQ_19`):** Using one unified `reports` table from Sprint 1 guarantees zero schema refactoring when full post reporting (`REQ_13`) and CMS report resolution (`REQ_19`) ship in Sprint 3.

---

## 6. RESTful API Contract Summary (`/api/v1`)

| Method | Endpoint | Auth Middleware | Description | Success Status |
| :--- | :--- | :--- | :--- | :---: |
| `GET` | `/api/v1/posts/:postId/comments` | `optionalAuth` | List active comments for a `PUBLISHED` post (paginated, newest first) + total count + `is_owner`, `has_reported` flags when authenticated. | `200 OK` |
| `POST` | `/api/v1/posts/:postId/comments` | `requireAuth` | Create a new comment under a `PUBLISHED` post and increment `posts.comments_count`. | `201 Created` |
| `PATCH` | `/api/v1/comments/:commentId` | `requireAuth` | Edit content of authenticated user's own active comment (`is_edited = true`). | `200 OK` |
| `DELETE` | `/api/v1/comments/:commentId` | `requireAuth` | Soft-delete own comment (or any comment if `ADMIN`) and decrement `posts.comments_count`. | `200 OK` |
| `POST` | `/api/v1/reports` | `requireAuth` | Submit a violation report (`target_type: "COMMENT"`, `target_id: commentId`, `reason`, `note?`). *(Also supports `POST /api/v1/comments/:commentId/report` as a convenience route delegating to the same Report service.)* | `201 Created` |

### Standard Error Codes
| HTTP Status | `error.code` | When Triggered |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Empty/whitespace-only comment, length `> 500`, invalid report `reason`, or `note > 300` chars. |
| `400` | `CANNOT_REPORT_OWN_CONTENT` | User tries to report their own comment. |
| `401` | `UNAUTHORIZED` / `INVALID_TOKEN` | Missing, invalid, or expired JWT token. |
| `403` | `FORBIDDEN` / `ACCOUNT_LOCKED` | Editing/deleting another user's comment (non-admin), or account locked by Admin. |
| `404` | `NOT_FOUND` | Post does not exist or `status !== 'PUBLISHED'`; comment does not exist or is already deleted. |
| `409` | `ALREADY_REPORTED` | User has already reported this comment (`@@unique([reporter_id, target_type, target_id])`). |
| `429` | `RATE_LIMITED` | Exceeds comment creation limit (`10 comments / minute` per user). |

---

## 7. Frontend & UI/UX Requirements

1. **Design System (`DESIGN.md` & `@apex/shared`):**
   - Comments card sits on `#FAF6E9` cream canvas using `#FFFDF5` surface, `1px #E6DEC5` border, `16px` radius.
   - Verified Artisan badge (`Nghệ nhân xác thực`): `#F6EBC9` pill (`colors.brand.goldSoft`) with `#183F32` SemiBold text and `#D6B85A` star/verified icon.
   - `'Gửi'` button: `#17634B` (`colors.brand.jadeGreen`), `#FFFDF5` text. Destructive `'Xóa'` / `'Báo cáo vi phạm'`: `#C0392B` (`colors.semantic.error`).
2. **4 Required UI States:** `Loading` (`#F3EBD3` skeletons), `Loaded` (count + list + Load More), `Empty` (`"Chưa có bình luận nào. Hãy hỏi thêm kinh nghiệm trải nghiệm hoặc góp ý thông tin!"`), and `Error` (`"Không thể tải bình luận."` + `'Thử lại'` button).
3. **`HttpService` Integration:** All requests go through the shared FE `HttpService` with automatic Bearer token injection, `401` redirect handling, and centralized error toast feedback.

---

## 8. Linked User Stories

| Story ID | Title | Priority | Link |
| :--- | :--- | :---: | :--- |
| `US-AV4-001-001` | View Comments List and Post a New Comment | P1 (Must) | [Open Story](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion/US-AV4-001-001%20-%20View%20Comments%20List%20and%20Post%20a%20New%20Comment.md) |
| `US-AV4-001-002` | Edit and Delete Own Comment | P1 (Must) | [Open Story](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion/US-AV4-001-002%20-%20Edit%20and%20Delete%20Own%20Comment.md) |
| `US-AV4-001-003` | Report Comment from Another User | P2 (Must/Shared with `REQ_13`) | [Open Story](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion/US-AV4-001-003%20-%20Report%20Comment%20from%20Another%20User.md) |
