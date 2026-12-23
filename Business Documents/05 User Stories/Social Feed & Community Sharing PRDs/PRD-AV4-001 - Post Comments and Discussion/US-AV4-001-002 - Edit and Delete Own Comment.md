# US-AV4-001-002 — Edit and Delete Own Comment

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-001-002` |
| **Parent PRD** | [PRD-AV4-001 - Post Comments and Discussion](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) |
| **REQ / Jira** | `REQ_11` / `AV-18` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` *(Own comments; `Admin` may also delete any comment for moderation `REQ_19`)* |
| **Owner** | NT |
| **Dependencies** | `US-AV4-001-001` (Comments list & creation), `REQ_02` / `AV-9` (JWT Auth), `AV-29` (FE `HttpService`) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan` who commented on a post,  
> **I want to** edit or delete my own comments,  
> **So that** I can correct typos, update craft village visit details, or remove comments I no longer want shown.

---

## 2. Preconditions & Entry Points

- User is authenticated (`MEMBER`, `ARTISAN`, or `ADMIN`) with `users.status === 'ACTIVE'`.
- User is viewing the Comments section of a `PUBLISHED` Post Detail page containing at least one active comment where `comment.user_id === currentUser.id` (`is_owner === true`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Own Comment Controls | Comments where `is_owner === true` display **`'Chỉnh sửa'`** (*Edit*) and **`'Xóa'`** (*Delete*) actions. Own comments MUST NEVER display `'Báo cáo vi phạm'` (*Report*). |
| **BR-02** | Strict Ownership on Edit | ONLY the original author (`comment.user_id === req.user.sub`) may edit a comment. Even `ADMIN` MUST NOT edit another user's comment text (`403 FORBIDDEN`). |
| **BR-03** | Ownership & Moderation on Delete | A comment may be deleted by its author (`comment.user_id === req.user.sub`) OR by an `ADMIN` (`req.user.role === 'ADMIN'`, supporting `REQ_19` report resolution). All other users receive `403 FORBIDDEN`. |
| **BR-04** | Edit Validation | Trimmed non-empty string, `1..500` characters (`COMMENT_MAX_LENGTH = 500`). If trimmed text equals the current saved content, `'Lưu'` (*Save*) is disabled or exits edit mode without an unnecessary DB write. |
| **BR-05** | Edited Indicator | Saving modified text updates `content`, sets `is_edited = true`, and refreshes `updated_at`. UI displays **`'Đã chỉnh sửa'`** (*Edited*) next to the timestamp (consistent with `REQ_10`'s `'Đã chỉnh sửa'` pattern for edited posts). |
| **BR-06** | Delete Confirmation | Clicking `'Xóa'` MUST display a confirmation dialog before calling `DELETE` to prevent accidental deletion. |
| **BR-07** | Soft Delete & Atomic Count | Deleting sets `deleted_at = NOW()` (preserving audit history for `reports` in `REQ_19`) and atomically decrements `posts.comments_count` by `1` (clamped `>= 0`) inside `prisma.$transaction`. Already-deleted comments return `404 NOT_FOUND` without decrementing twice. |
| **BR-08** | Single Active Inline Editor | At most one comment can be in inline edit mode at a time to keep the comment list clean. |

---

## 4. User Flows

### 4.1. Happy Path — Edit Own Comment
1. Logged-in user locates their own comment (`is_owner === true`) and clicks **`'Chỉnh sửa'`** (*Edit*).
2. Comment switches to inline edit mode pre-filled with existing text, character counter (`N/500`), **`'Hủy'`** (*Cancel*), and **`'Lưu'`** (*Save*).
3. User edits text (e.g., `"mở cửa 7h"` -> `"mở cửa 8h sáng"`) and taps `'Lưu'`.
4. `'Lưu'` disables with loading state; Frontend sends `PATCH /api/v1/comments/:commentId` via `HttpService`.
5. Backend verifies JWT, active comment (`deleted_at === null`), `PUBLISHED` post, and ownership (`comment.user_id === req.user.sub`), validates Zod schema, updates `content` & `is_edited = true`, and returns `200 OK`.
6. Frontend closes edit mode, displays updated text + **`'· Đã chỉnh sửa'`**, and shows toast `"Đã cập nhật bình luận"`.

### 4.2. Alternate Flow — Cancel Edit
1. User enters edit mode, modifies text, then taps **`'Hủy'`**.
2. Inline editor closes and restores original saved text with zero API calls.

### 4.3. Happy Path — Delete Own Comment
1. Logged-in user clicks **`'Xóa'`** (*Delete*) on their own comment.
2. Confirmation modal appears:
   - Title: `"Xóa bình luận?"`
   - Message: `"Bình luận này sẽ bị xóa khỏi bài viết và không thể khôi phục."`
   - Actions: `'Hủy'` (Secondary) / `'Xóa'` (Destructive `#C0392B`).
3. User confirms `'Xóa'`. Frontend calls `DELETE /api/v1/comments/:commentId` via `HttpService`.
4. Backend verifies JWT, active comment, and permission (`owner || ADMIN`), soft-deletes (`deleted_at = NOW()`) and atomically decrements `posts.comments_count`, returning `200 OK`.
5. Frontend closes modal, removes the comment immediately, decrements `Bình luận (N-1)` (and syncs Feed store), and shows toast `"Đã xóa bình luận"`. If `N - 1 === 0`, transitions to Empty state.

### 4.4. Error Flows
- **Unauthorized Edit/Delete (`403 FORBIDDEN`):** Direct API call on another user's comment is rejected with `"Bạn không có quyền thao tác trên bình luận này."`.
- **Stale / Already Deleted (`404 NOT_FOUND`):** UI removes stale comment and shows `"Bình luận không còn tồn tại."`.
- **Network / 500 Failure:** Unsaved edit text is preserved (or delete modal closes without removing the comment) and `HttpService` shows error toast.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Controls:** `'Chỉnh sửa'` (`#17634B`) and `'Xóa'` (`#C0392B`) inline or via `⋯` action menu (`>= 44×44px` touch target).
- **Inline Editor:** `#FAF6E9` input field with `#17634B` focus border, `12px` radius, live counter `N/500`, `'Hủy'` secondary button (`#FFFDF5`, `#E6DEC5` border), `'Lưu'` primary button (`#17634B`).
- **Edited Label:** `Inter 12px Regular #5C6660` (`"5 phút trước · Đã chỉnh sửa"`).
- **Delete Dialog (`zIndex: 30`):** `#FFFDF5` card, `16px` radius, `shadows.soft`, destructive `'Xóa'` button in `#C0392B`.

---

## 6. Technical Contract (Backend & Frontend)

### 6.1. `PATCH /api/v1/comments/:commentId`
- **Auth:** `requireAuth`
- **Request Body (Zod Schema `updateCommentSchema`):**
  ```ts
  export const updateCommentSchema = z.object({
    content: z
      .string({ required_error: 'Nội dung bình luận không được để trống.' })
      .trim()
      .min(1, 'Nội dung bình luận không được để trống.')
      .max(500, 'Bình luận tối đa 500 ký tự.'),
  });
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "comment": {
        "id": "cm_01j9abc124",
        "post_id": "post_01j9xyz789",
        "content": "Làng gốm Thanh Hà mở cửa từ 8h sáng và có workshop nặn gốm cuối tuần!",
        "is_edited": true,
        "created_at": "2026-12-23T08:20:00.000Z",
        "updated_at": "2026-12-23T08:25:00.000Z",
        "is_owner": true,
        "has_reported": false,
        "author": {
          "id": "usr_member_01",
          "full_name": "Nguyễn Minh Anh",
          "avatar_url": null,
          "role": "MEMBER",
          "is_verified_artisan": false
        }
      }
    }
  }
  ```
- **Error Responses:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `403 FORBIDDEN` / `ACCOUNT_LOCKED`, `404 NOT_FOUND`.

### 6.2. `DELETE /api/v1/comments/:commentId`
- **Auth:** `requireAuth`
- **Transaction Guard:** Uses `updateMany({ where: { id: commentId, deleted_at: null }, data: { deleted_at: new Date() } })` inside `prisma.$transaction`; decrements `posts.comments_count` ONLY when `updated.count === 1` (prevents double-decrement under concurrent delete requests).
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "deleted_comment_id": "cm_01j9abc124",
      "post_id": "post_01j9xyz789",
      "comments_count": 12
    }
  }
  ```
- **Error Responses:** `401 UNAUTHORIZED`, `403 FORBIDDEN` / `ACCOUNT_LOCKED`, `404 NOT_FOUND`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Edit Own Comment):**  
   **Given** a logged-in user viewing their own comment,  
   **When** they click `'Chỉnh sửa'`, enter valid updated text (`1..500` chars), and click `'Lưu'`,  
   **Then** `PATCH /api/v1/comments/:commentId` returns `200 OK`, persists `is_edited = true`, and displays the updated content with `'Đã chỉnh sửa'`.

2. **AC-02 (Edit Ownership Protection):**  
   **Given** User B sends `PATCH /api/v1/comments/:commentId` for User A's comment,  
   **When** evaluated by backend authorization,  
   **Then** the API returns `403 FORBIDDEN` and does not modify the comment.

3. **AC-03 (Delete Own Comment with Confirmation):**  
   **Given** a logged-in user clicks `'Xóa'` on their own comment and confirms the dialog,  
   **When** `DELETE /api/v1/comments/:commentId` succeeds,  
   **Then** `deleted_at` is set, `posts.comments_count` decrements by `1`, and the comment disappears immediately from the UI.

4. **AC-04 (Cancel Delete):**  
   **Given** the delete confirmation dialog is open,  
   **When** the user clicks `'Hủy'`,  
   **Then** no API request is sent and the comment remains intact.

5. **AC-05 (Delete Permission Check):**  
   **Given** a non-admin User B sends `DELETE /api/v1/comments/:commentId` on User A's comment,  
   **When** processed by backend,  
   **Then** the API returns `403 FORBIDDEN`. An `ADMIN` deleting the same comment succeeds (`200 OK`).

6. **AC-06 (Concurrent Delete Idempotency):**  
   **Given** two simultaneous `DELETE` requests arrive for the same comment,  
   **When** processed in transaction,  
   **Then** one returns `200 OK` (decrementing count once) and the other returns `404 NOT_FOUND`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-CMT-09` | `Member` edits own comment with valid text | `200 OK`, `is_edited = true`, `'Đã chỉnh sửa'` persists on reload |
| `TC-CMT-10` | `Member` clears text in edit mode | `'Lưu'` disabled; API returns `400 VALIDATION_ERROR` |
| `TC-CMT-11` | `Member B` calls `PATCH` on `Member A`'s comment | `403 FORBIDDEN` |
| `TC-CMT-12` | `Artisan` deletes own comment via confirm modal | `200 OK`, `deleted_at` set, excluded from `GET`, `comments_count - 1` |
| `TC-CMT-13` | `Member B` calls `DELETE` on `Member A`'s comment | `403 FORBIDDEN` |
| `TC-CMT-14` | `Admin` calls `DELETE` on reported comment | `200 OK`, soft-deleted for moderation |
| `TC-CMT-15` | Double `DELETE` on same comment | 1st `200 OK`, 2nd `404 NOT_FOUND`, count never negative |
