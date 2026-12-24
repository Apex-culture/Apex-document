# US-AV4-005-002 — Edit Published Post Directly with Edited Label

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-005-002` |
| **Parent PRD** | [PRD-AV4-005 - Personal Post Management](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management.md) |
| **REQ / Jira** | `REQ_10` / `AV-17` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 2) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | TT |
| **Dependencies** | `US-AV4-005-001` (My Posts List), `PRD-AV4-003` / `REQ_08` (Social Feed & Post Detail), `US-AV4-004-001` (Media Upload) |

---

## 1. User Story

> **As a** contributor (`Member`) or artisan representative (`Artisan`),  
> **I want to** edit the content, images/media, or visibility (`Published` / `Private`) of my own post—and have edits to a `Published` post update directly on the Social Feed with an **`"Đã chỉnh sửa"`** label without waiting for Admin re-approval,  
> **So that** I can quickly fix mistakes or enrich my story with new photos without interrupting readers.

---

## 2. Preconditions & Entry Points

- **Entry Point:** Author clicks **`'Chỉnh sửa'`** on their own post inside Profile -> `"Bài viết của tôi"` (or from the overflow menu on their own Post Detail page).
- **Eligibility:** Post belongs to `req.user.sub`, `deleted_at IS NULL`, and `status` is NOT `HIDDEN` (violation-removed).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Ownership & Lock Guard | Only the post author (`post.author_id === req.user.sub`) may edit the post (`403 FORBIDDEN` otherwise). Violation-removed (`HIDDEN`) posts CANNOT be edited (`403 POST_REMOVED_FOR_VIOLATION`). |
| **BR-02** | Editable Fields | Author can edit `title` (`5..200` chars), `content` (`20..10,000` chars), `media[]` (add new uploaded images/videos, remove existing media, reorder, update captions — same limits as `REQ_09`: max `10` images / `1` video), and visibility (`PUBLISHED` <-> `PRIVATE`). |
| **BR-03** | Direct Live Update (No Re-Approval) | When saving edits to a **`PUBLISHED`** post, `status` MUST remain **`PUBLISHED`** (do NOT reset to `PENDING`), changes appear immediately on the Social Feed (`REQ_08`) and Post Detail page, and `is_edited` is set to `true` with `edited_at = NOW()`. |
| **BR-04** | `"Đã chỉnh sửa"` Label | Whenever `post.is_edited === true`, both the Social Feed Post Card (`REQ_08`), Post Detail page, and `"Bài viết của tôi"` display the subtle label **`"Đã chỉnh sửa"`** next to the post timestamp. |
| **BR-05** | Visibility Toggle (`Published` <-> `Private`) | Author can switch a `PUBLISHED` post to `PRIVATE` (immediately hidden from public feeds, visible only to author in `"Bài viết của tôi"`). Switching a previously published (`published_at !== null`) `PRIVATE` post back to `PUBLISHED` restores it immediately without re-approval. |
| **BR-06** | Atomic Media Sync | Updating `media[]` replaces/syncs `post_media` rows inside `prisma.$transaction` alongside updating `posts`. |

---

## 4. User Flows

### 4.1. Happy Path — Edit a Published Post
1. Author clicks **`'Chỉnh sửa'`** on a `PUBLISHED` post in `"Bài viết của tôi"`.
2. Frontend calls `GET /api/v1/users/me/posts/:postId` and pre-populates Title, Content, current Photos/Videos, and Visibility (`Published`).
3. Author fixes a typo in `content`, removes 1 old photo, and uploads 1 new photo via `POST /api/v1/media/upload`.
4. Author clicks **`'Lưu thay đổi'`**.
5. Frontend sends `PATCH /api/v1/posts/:postId`.
6. Backend verifies ownership + non-violation status + Zod validation, updates `posts` (`status` stays `PUBLISHED`, `is_edited = true`, `edited_at = NOW()`) and syncs `post_media` in `prisma.$transaction`.
7. Backend returns `200 OK` with updated post.
8. Frontend shows toast `"Đã cập nhật bài viết!"`, updates the post immediately in `"Bài viết của tôi"` and Social Feed store with the **`"Đã chỉnh sửa"`** badge.

### 4.2. Alternate Flow — Switch Published Post to Private
1. Author opens Edit form on a `PUBLISHED` post and switches visibility to **`Riêng tư (Private)`**, then clicks `'Lưu thay đổi'`.
2. Backend updates `status = 'PRIVATE'`.
3. Post disappears immediately from public Social Feed (`REQ_08`) and displays badge `'Riêng tư'` in `"Bài viết của tôi"`.

### 4.3. Error Flows
- **Empty/Invalid Content:** `'Lưu thay đổi'` blocked with inline validation error (`400 VALIDATION_ERROR`).
- **Editing Another User's Post:** Backend returns `403 FORBIDDEN`.
- **Editing Violation-Removed Post:** Backend returns `403 POST_REMOVED_FOR_VIOLATION` with message `"Không thể chỉnh sửa bài viết đã bị xóa do vi phạm."`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Edit Form:** Reuses the composer layout (`#FFFDF5` card on `#FAF6E9` canvas) with visibility toggle (`Công khai / Published` vs `Riêng tư / Private`) and `'Hủy'` / `'Lưu thay đổi'` buttons.
- **Edited Label:** `Inter 12px #5C6660` — `· Đã chỉnh sửa` next to relative timestamp on Post Card and Post Detail.
- **4 Required UI States:**
  - **Loading:** Form skeleton while loading existing post; button spinner on save.
  - **Loaded:** Pre-filled form with media preview & add/remove controls.
  - **Empty:** N/A (editing existing post).
  - **Error:** Non-destructive error toast preserving unsaved edits.

---

## 6. Technical Contract (Backend & Frontend)

### `PATCH /api/v1/posts/:postId`
- **Auth:** `requireAuth` (must match `post.author_id`)
- **Request Body (`updatePostSchema`):**
  ```json
  {
    "title": "Trải nghiệm làm nón lá tại làng Chuông (Cập nhật)",
    "content": "Nội dung đã được bổ sung thêm giờ mở cửa của xưởng...",
    "status": "PUBLISHED",
    "media": [
      { "media_type": "IMAGE", "url": "https://cdn.apex.vn/posts/non-la-new.webp", "caption": "Xưởng đan nón", "sort_order": 0 }
    ]
  }
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "post": {
        "id": "post_01",
        "title": "Trải nghiệm làm nón lá tại làng Chuông (Cập nhật)",
        "content": "Nội dung đã được bổ sung thêm giờ mở cửa của xưởng...",
        "status": "PUBLISHED",
        "is_edited": true,
        "edited_at": "2026-12-24T04:15:00.000Z",
        "media": [
          { "id": "m_02", "media_type": "IMAGE", "url": "https://cdn.apex.vn/posts/non-la-new.webp", "caption": "Xưởng đan nón", "sort_order": 0 }
        ],
        "updated_at": "2026-12-24T04:15:00.000Z"
      }
    }
  }
  ```
- **Error Responses:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `403 FORBIDDEN`, `403 POST_REMOVED_FOR_VIOLATION`, `404 NOT_FOUND`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Direct Live Update on Published Post):**  
   **Given** an author editing their own `PUBLISHED` post's text and photos,  
   **When** they click `'Lưu thay đổi'`,  
   **Then** `PATCH /api/v1/posts/:postId` returns `200 OK`, keeps `status = 'PUBLISHED'` (no Admin re-approval), sets `is_edited = true`, and immediately updates the Social Feed with the **`"Đã chỉnh sửa"`** label.

2. **AC-02 (Toggle Visibility to Private):**  
   **Given** an author switching their `PUBLISHED` post to `PRIVATE`,  
   **When** saved,  
   **Then** `status` becomes `PRIVATE`, public `GET /api/v1/posts/:postId` returns `404 NOT_FOUND` for other users, and it shows `'Riêng tư'` in `"Bài viết của tôi"`.

3. **AC-03 (Ownership Enforcement):**  
   **Given** User B attempts to call `PATCH /api/v1/posts/:postId` for User A's post,  
   **When** processed by backend,  
   **Then** backend returns `403 FORBIDDEN` and leaves the post untouched.

4. **AC-04 (Block Editing Violation-Removed Post):**  
   **Given** a post with `status = 'HIDDEN'` (removed for violation),  
   **When** the author calls `PATCH /api/v1/posts/:postId`,  
   **Then** backend rejects with `403 POST_REMOVED_FOR_VIOLATION`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-EDT-01` | Author edits text & replaces photo of a `PUBLISHED` post | `200 OK`, remains `PUBLISHED`, live on feed with `"Đã chỉnh sửa"` label |
| `TC-EDT-02` | Author switches `PUBLISHED` post to `PRIVATE` | Hidden from public feed; visible as `'Riêng tư'` in `"Bài viết của tôi"` |
| `TC-EDT-03` | Non-owner calls `PATCH /api/v1/posts/:postId` | `403 FORBIDDEN` |
| `TC-EDT-04` | Author attempts to edit a violation-removed (`HIDDEN`) post | `403 POST_REMOVED_FOR_VIOLATION` |
| `TC-EDT-05` | Save with empty content (`< 20` chars) | `400 VALIDATION_ERROR`; previous DB data unchanged |
