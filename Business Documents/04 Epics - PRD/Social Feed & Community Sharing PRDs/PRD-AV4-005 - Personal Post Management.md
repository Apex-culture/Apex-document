# PRD-AV4-005 — Personal Post Management

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV4-005` |
| **Epic** | `AV-4` — Social Feed & Community Sharing |
| **Requirement / Jira** | `REQ_10` / `AV-17` — *"Là 1 người đóng góp / đại diện nghệ nhân, tôi muốn xem danh sách bài viết của mình."* |
| **Priority / Sprint** | **Must** — Sprint 2 |
| **Owner** | TT |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Aligned with 20-REQ / 3-Role Team Scope & `Apex-Backend/prisma/schema.prisma`) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

After contributors (`Member`) and craft village representatives (`Artisan`) submit posts (`REQ_09`), they need full visibility and control over their published and personal content inside their Profile page (`REQ_03`). Without a dedicated management tab, authors cannot track whether their posts are `Published` or `Private`, fix typos or update photos on published stories, understand why a post was removed for policy violations, or delete outdated posts.

**Goal:** Deliver the **`"Bài viết của tôi"`** (*My Posts*) management experience inside User Profile where:
- Authors view all of their own posts along with clear status indicators (**`Published`** / **`Private`**, plus `Draft` / `Pending` / `Rejected` from `REQ_09`), and clearly see posts that were automatically removed due to confirmed community violation reports.
- Authors can **edit the content and images/media** of their own **`Published`** posts, updating the public Social Feed immediately with a **`"Đã chỉnh sửa"`** (*Edited*) label **without** waiting for Admin re-approval.
- When a post is automatically removed by the system due to a confirmed community violation report (`REQ_13` / `REQ_19`), the author clearly sees the **removal reason** (`rejection_or_hide_reason`).
- Authors can **delete** their own posts safely with a mandatory **confirmation dialog** before deletion.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 2 — `REQ_10` / `AV-17`)
- **Profile Tab `"Bài viết của tôi"`:**
  - Paginated list of the authenticated user's own posts (`GET /api/v1/users/me/posts`) with status filter tabs (`Tất cả`, `Đã đăng (Published)`, `Riêng tư (Private)`, `Bản nháp / Chờ duyệt`, `Bị gỡ do vi phạm`).
  - Status badges clearly distinguishing `Published`, `Private`, `Draft`, `Pending`, `Rejected`, and **Removed due to violation** (`HIDDEN` with violation reason).
- **Direct Edit of Published Posts (and Draft/Private Posts):**
  - Edit `title`, `content`, `media[]` (add/remove/reorder images/videos), and visibility (`PUBLISHED` <-> `PRIVATE`).
  - Saving edits on a `PUBLISHED` post updates it **directly on the Social Feed** (`REQ_08`), sets `is_edited = true` (displays **`"Đã chỉnh sửa"`** label), and does **NOT** reset status to `PENDING`.
- **Violation Removal Transparency:**
  - Posts automatically removed by the system after confirmed community reports (`REQ_19`) are removed from all public feeds/bookmarks and displayed in `"Bài viết của tôi"` with a clear **violation removal banner** showing the exact reason (`rejection_or_hide_reason`). Violation-removed posts cannot be re-published or edited by the author.
- **Delete Own Post:**
  - `'Xóa bài viết'` action opens a mandatory confirmation dialog before calling `DELETE /api/v1/posts/:postId` (soft delete: `deleted_at = NOW()`).

### 2.2. Out-of-Scope
- Creating brand-new posts and initial evidence submission (covered by `PRD-AV4-004` / `REQ_09`).
- Admin moderation decisions, resolving community reports, and triggering automatic violation removal (covered by `REQ_18` & `REQ_19`).
- Viewing edit revision history (diff log) publicly.

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| View Profile tab `"Bài viết của tôi"` | ❌ (`401`) | ✅ *(Own only)* | ✅ *(Own only)* | ✅ *(Own only)* |
| View violation removal reason (`rejection_or_hide_reason`) | ❌ | ✅ *(Own only)* | ✅ *(Own only)* | ✅ *(All via CMS)* |
| Edit content & media of own `PUBLISHED` / `PRIVATE` / `DRAFT` post | ❌ | ✅ *(Own only)* | ✅ *(Own only)* | ✅ *(Own only)* |
| Toggle own post visibility (`PUBLISHED` <-> `PRIVATE`) | ❌ | ✅ *(Own only)* | ✅ *(Own only)* | ✅ *(Own only)* |
| Edit or re-publish a violation-removed (`HIDDEN`) post | ❌ | ❌ (`403`) | ❌ (`403`) | ❌ *(Via CMS `REQ_18`)* |
| Delete own post (with confirmation dialog) | ❌ | ✅ *(Own only)* | ✅ *(Own only)* | ✅ *(Own only)* |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User opens Profile -> 'Bài viết của tôi'"] --> B["GET /api/v1/users/me/posts?status=&page=1&limit=10<br/>(requireAuth)"]
    B --> C["Render My Posts List with Status Badges:<br/>Published / Private / Draft / Pending / Violation Removed"]
    C --> V{"Post status = HIDDEN<br/>(Removed for Violation)?"}
    V -- "Yes" --> R["Display Violation Removal Notice + Exact Reason<br/>(Edit & Publish disabled; Delete still allowed)"]
    V -- "No" --> ACT{"Author Action"}
    ACT -- "Click 'Chỉnh sửa'" --> ED["Open Edit Form (Title, Content, Media, Published/Private)"]
    ED --> SAV["PATCH /api/v1/posts/:postId (requireAuth + Ownership)"]
    SAV --> PUB{"Was Post PUBLISHED?"}
    PUB -- "Yes" --> LIVE["Update live on Social Feed immediately<br/>Set is_edited = true ('Đã chỉnh sửa') — NO re-approval"]
    PUB -- "No" --> UPD["Update post in DB & refresh list"]
    ACT -- "Click 'Xóa'" --> CFM["Show Confirmation Dialog ('Xác nhận xóa bài viết?')"]
    CFM -- "Cancel" --> C
    CFM -- "Confirm" --> DEL["DELETE /api/v1/posts/:postId (Soft Delete)"]
    DEL --> REM["Remove from My Posts, Social Feed & Profile 'Đã lưu'"]
```

---

## 5. Data Model Specification (`posts` & `post_media`)

> Aligned with `Apex-Backend/prisma/schema.prisma` with 2 small schema additions for `REQ_10`:
- **`PostStatus` Enum:** `DRAFT | PENDING | PUBLISHED | PRIVATE | REJECTED | HIDDEN`
  - *(Add `PRIVATE` to existing enum so authors can switch published posts to private visibility without deleting them.)*
  - **`HIDDEN`** represents posts automatically removed due to confirmed violation reports (`REQ_19`), paired with `rejection_or_hide_reason: String?`.
- **`Post` Additional Fields:**
  - `is_edited: Boolean @default(false)` — flipped to `true` whenever a `PUBLISHED` post's `title`, `content`, or `media` is edited.
  - `edited_at: DateTime?` — timestamp of last content/media edit on a `PUBLISHED` post.
- **Soft Delete (`deleted_at: DateTime?`):**
  - Already present on `Post`. User deletion sets `deleted_at = NOW()`. All queries (`GET /api/v1/posts`, `GET /api/v1/users/me/posts`, bookmarks) filter `deleted_at IS NULL`.

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/users/me/posts?status=&page=1&limit=10` | `requireAuth` | List authenticated user's own non-deleted posts (including `PUBLISHED`, `PRIVATE`, `DRAFT`, `PENDING`, `REJECTED`, and violation-removed `HIDDEN` with `rejection_or_hide_reason`). |
| `GET` | `/api/v1/users/me/posts/:postId` | `requireAuth` | Fetch full detail of own post (including `media[]` & `evidences[]`) to prefill the Edit form. |
| `PATCH` | `/api/v1/posts/:postId` | `requireAuth` | Update own post's `title`, `content`, `media[]`, or `status` (`PUBLISHED` <-> `PRIVATE`). Direct live update with `is_edited = true` for `PUBLISHED` posts (no re-approval). |
| `DELETE` | `/api/v1/posts/:postId` | `requireAuth` | Soft-delete own post (`deleted_at = NOW()`). Returns `200 OK`. |

---

## 7. User Stories Registry

| Story ID | Title | Priority | Linked File |
| :--- | :--- | :---: | :--- |
| `US-AV4-005-001` | View My Posts List with Status and Violation Removal Reason | Must | [US-AV4-005-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management/US-AV4-005-001%20-%20View%20My%20Posts%20List%20with%20Status%20and%20Violation%20Removal%20Reason.md) |
| `US-AV4-005-002` | Edit Published Post Directly with Edited Label | Must | [US-AV4-005-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management/US-AV4-005-002%20-%20Edit%20Published%20Post%20Directly%20with%20Edited%20Label.md) |
| `US-AV4-005-003` | Delete Own Post with Confirmation Dialog | Must | [US-AV4-005-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management/US-AV4-005-003%20-%20Delete%20Own%20Post%20with%20Confirmation%20Dialog.md) |

---

## 8. Non-Functional Requirements & Open Questions

- **Authorization & Security:** Every `GET /me/posts/:postId`, `PATCH`, and `DELETE` MUST enforce strict ownership (`post.author_id === req.user.sub`); attempting to modify/delete another user's post returns `403 FORBIDDEN`.
- **Cross-Feature Consistency:**
  - Changing a post from `PUBLISHED` -> `PRIVATE` or soft-deleting it immediately hides it from Social Feed (`REQ_08`), Craft Village Detail (`REQ_07`), Comments (`REQ_11`), and Profile `'Đã lưu'` (`REQ_12`).
- **Open Questions:**
  - [ ] Confirm whether switching a `PRIVATE` post back to `PUBLISHED` updates directly (if previously approved via `published_at !== null`) or requires re-moderation. *(Recommended: direct restore if `published_at !== null`; `PENDING` if never published.)*
  - [ ] Confirm whether violation-removed posts (`HIDDEN`) remain visible in `"Bài viết của tôi"` indefinitely or auto-archive after 30 days.
