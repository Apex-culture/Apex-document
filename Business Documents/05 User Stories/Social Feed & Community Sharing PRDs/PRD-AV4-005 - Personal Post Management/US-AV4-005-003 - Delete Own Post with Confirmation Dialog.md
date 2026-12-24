# US-AV4-005-003 — Delete Own Post with Confirmation Dialog

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-005-003` |
| **Parent PRD** | [PRD-AV4-005 - Personal Post Management](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management.md) |
| **REQ / Jira** | `REQ_10` / `AV-17` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 2) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | TT |
| **Dependencies** | `US-AV4-005-001` (My Posts List), `PRD-AV4-001` (Comments), `PRD-AV4-002` (Bookmarks), `PRD-AV4-003` (Social Feed) |

---

## 1. User Story

> **As a** contributor (`Member`) or artisan representative (`Artisan`),  
> **I want to** delete my own post after confirming in a confirmation dialog,  
> **So that** I can remove outdated or unwanted posts while being protected against accidental deletion.

---

## 2. Preconditions & Entry Points

- **Entry Point:** Author clicks **`'Xóa'`** (`Delete`) on their own post card in Profile -> `"Bài viết của tôi"` (or overflow menu on their own Post Detail page).
- **Auth Context:** Active authenticated owner (`requireAuth`, `post.author_id === req.user.sub`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Mandatory Confirmation Dialog | Clicking `'Xóa'` MUST open a confirmation modal (`"Xóa bài viết này?"`, body: `"Bài viết sẽ bị xóa khỏi bảng tin và trang cá nhân. Hành động này không thể hoàn tác."`) with **`'Hủy'`** and **`'Xóa bài viết'`** (destructive `#C0392B`). Never delete on a single tap without confirmation. |
| **BR-02** | Ownership Enforcement | Only the post author (`post.author_id === req.user.sub`) may delete via this endpoint (`403 FORBIDDEN` for other users). |
| **BR-03** | Soft Delete (`deleted_at`) | Deletion performs a **soft delete** by setting `posts.deleted_at = NOW()` so audit/report references remain intact without breaking FK constraints. |
| **BR-04** | Immediate Cascading Visibility Removal | Once `deleted_at` is set, the post MUST immediately disappear from: (1) Author's `"Bài viết của tôi"`, (2) Homepage Social Feed (`REQ_08`), (3) Craft Village Detail tagged posts (`REQ_07`), (4) Other users' Profile `'Đã lưu'` (`REQ_12`), and (5) Direct URL (`GET /api/v1/posts/:postId` returns `404 NOT_FOUND`). |
| **BR-05** | Idempotency & In-Flight Lock | Disable `'Xóa bài viết'` button while the `DELETE` request is in flight. Deleting an already soft-deleted post returns `404 NOT_FOUND`. |

---

## 4. User Flows

### 4.1. Happy Path — Confirm & Delete Own Post
1. Author clicks `'Xóa'` on a post in `"Bài viết của tôi"`.
2. Confirmation dialog opens: `"Xóa bài viết này?"` with `'Hủy'` and `'Xóa bài viết'`.
3. Author clicks **`'Xóa bài viết'`**. Button enters loading state.
4. Frontend sends `DELETE /api/v1/posts/:postId` via `HttpService`.
5. Backend verifies JWT + ownership + `deleted_at IS NULL`, sets `deleted_at = NOW()`, and returns `200 OK`.
6. Dialog closes, post is removed immediately from `"Bài viết của tôi"` and Social Feed store, and toast displays `"Đã xóa bài viết."`.

### 4.2. Alternate Flow — Cancel Deletion
1. Author clicks `'Xóa'`, then clicks **`'Hủy'`** (or taps outside the modal / presses `Esc`).
2. Dialog closes; no API request is sent and the post remains unchanged.

### 4.3. Error Flows
- **Network / `500` Failure:** Dialog closes or shows inline error; post remains in list; toast shows `"Không thể xóa bài viết. Vui lòng thử lại."`.
- **Non-Owner (`403 FORBIDDEN`):** Backend rejects unauthorized delete request.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Confirmation Modal:** `#FFFDF5` surface, `16px` radius, title in `Playfair Display 18px SemiBold #183F32`, body in `Inter 14px #4B5563`, `'Hủy'` outline button + `'Xóa bài viết'` solid `#C0392B` button (min `44×44px`).
- **4 Required UI States:**
  - **Loading:** Spinner inside `'Xóa bài viết'` button; modal backdrop locked during request.
  - **Loaded:** Post smoothly removed from list; if it was the last post, transition to Empty State (`US-AV4-005-001`).
  - **Empty:** Transitioned automatically when count reaches `0`.
  - **Error:** Toast error + list unchanged.

---

## 6. Technical Contract (Backend & Frontend)

### `DELETE /api/v1/posts/:postId`
- **Auth:** `requireAuth` (must match `post.author_id`)
- **Database Operation:**
  ```ts
  await prisma.post.update({
    where: { id: postId },
    data: { deletedAt: new Date() },
  });
  ```
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "deleted": true,
      "post_id": "post_01"
    }
  }
  ```
- **Error Responses:** `401 UNAUTHORIZED`, `403 FORBIDDEN`, `403 ACCOUNT_LOCKED`, `404 NOT_FOUND`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Confirmation Dialog Required):**  
   **Given** an author viewing their post in `"Bài viết của tôi"`,  
   **When** they click `'Xóa'`,  
   **Then** a confirmation dialog appears and NO `DELETE` API call is sent until they click `'Xóa bài viết'`.

2. **AC-02 (Confirm Delete — Happy Path):**  
   **Given** the confirmation dialog is open for the author's own post,  
   **When** the author clicks `'Xóa bài viết'`,  
   **Then** `DELETE /api/v1/posts/:postId` returns `200 OK`, sets `deleted_at = NOW()`, removes the post from `"Bài viết của tôi"` and Social Feed, and direct `GET /api/v1/posts/:postId` returns `404 NOT_FOUND`.

3. **AC-03 (Cancel Delete):**  
   **Given** the confirmation dialog is open,  
   **When** the author clicks `'Hủy'`,  
   **Then** the dialog closes and the post remains untouched.

4. **AC-04 (Ownership Protection):**  
   **Given** User B calls `DELETE /api/v1/posts/:postId` targeting User A's post,  
   **When** processed by backend,  
   **Then** backend returns `403 FORBIDDEN` and `deleted_at` remains `NULL`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-DEL-01` | Click `'Xóa'` then `'Hủy'` | Dialog closes; no API call; post still exists |
| `TC-DEL-02` | Click `'Xóa'` then `'Xóa bài viết'` | `200 OK`, `deleted_at` set, removed from My Posts & Social Feed |
| `TC-DEL-03` | Open deleted post URL (`GET /api/v1/posts/:postId`) | `404 NOT_FOUND` |
| `TC-DEL-04` | Non-owner sends `DELETE /api/v1/posts/:postId` | `403 FORBIDDEN` |
| `TC-DEL-05` | Delete the last remaining post in `"Bài viết của tôi"` | List transitions cleanly to Empty State |
