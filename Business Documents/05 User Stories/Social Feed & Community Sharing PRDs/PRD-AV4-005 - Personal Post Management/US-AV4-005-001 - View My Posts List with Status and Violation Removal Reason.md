# US-AV4-005-001 — View My Posts List with Status and Violation Removal Reason

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-005-001` |
| **Parent PRD** | [PRD-AV4-005 - Personal Post Management](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-005%20-%20Personal%20Post%20Management.md) |
| **REQ / Jira** | `REQ_10` / `AV-17` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 2) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | TT |
| **Dependencies** | `REQ_03` / `AV-10` (Profile Page), `REQ_09` / `AV-16` (Post Creation), `REQ_13` / `REQ_19` (Community Reports & Violation Removal) |

---

## 1. User Story

> **As a** contributor (`Member`) or artisan representative (`Artisan`),  
> **I want to** view a list of my own posts inside Profile -> **`"Bài viết của tôi"`** with clear status badges (`Published`, `Private`, etc.) and see the exact removal reason if a post was automatically removed due to a confirmed violation,  
> **So that** I can track the visibility and moderation status of all my contributions.

---

## 2. Preconditions & Entry Points

- **Entry Point:** Authenticated user navigates to **Profile (`REQ_03`) -> Tab `"Bài viết của tôi"`**.
- **Auth Context:** Requires valid JWT (`requireAuth`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Ownership Scope | Only return posts where `author_id === req.user.sub` and `deleted_at IS NULL`, sorted by `created_at DESC` (newest first). |
| **BR-02** | Status Display | Every post item displays a clear status pill badge: **`Published`** (*Đã đăng*), **`Private`** (*Riêng tư*), **`Draft`** (*Bản nháp*), **`Pending`** (*Chờ duyệt*), **`Rejected`** (*Bị từ chối*), or **`Đã bị xóa do vi phạm`** (`HIDDEN` from confirmed community violation report). |
| **BR-03** | Status Filtering | Provide filter chips: `Tất cả`, `Đã đăng` (`PUBLISHED`), `Riêng tư` (`PRIVATE`), `Bản nháp / Chờ duyệt` (`DRAFT,PENDING`), and `Vi phạm` (`HIDDEN,REJECTED`). |
| **BR-04** | Violation Removal Reason | When a post is automatically removed due to a confirmed community report (`status === 'HIDDEN'`), it is immediately excluded from public feeds and rendered in `"Bài viết của tôi"` with a prominent alert box displaying **`Lý do bị xóa: <rejection_or_hide_reason>`** (fallback if null: `"Vi phạm tiêu chuẩn cộng đồng theo báo cáo đã được xác nhận."`). |
| **BR-05** | Restricted Actions on Violation Posts | Violation-removed posts (`HIDDEN`) MUST NOT show the `'Chỉnh sửa'` or `'Công khai'` buttons; the user may only read the reason or dismiss/delete the record from their list (`US-AV4-005-003`). |
| **BR-06** | Edited Indicator | Published posts with `is_edited === true` display the subtle **`"Đã chỉnh sửa"`** tag alongside the timestamp. |

---

## 4. User Flows

### 4.1. Happy Path — View My Posts List
1. Logged-in user opens Profile and selects tab **`"Bài viết của tôi"`**.
2. Frontend calls `GET /api/v1/users/me/posts?page=1&limit=10`.
3. UI displays the list of the user's posts: thumbnail, title, village tag, status badge (`Published` / `Private` / `Pending` / `Draft`), engagement counters (`likes_count`, `comments_count`), and contextual actions (`Chỉnh sửa`, `Xóa`).

### 4.2. Alternate Flow — Post Automatically Removed Due to Violation
1. One of the user's previously published posts was confirmed as a violation from a community report (`REQ_13` / `REQ_19`) and automatically removed (`status = 'HIDDEN'`, `rejection_or_hide_reason = "Nội dung chứa quảng cáo thương mại không phù hợp với tiêu chuẩn phi thương mại của cộng đồng."`).
2. When the user views `"Bài viết của tôi"`, the post card appears muted with red badge **`"Đã bị xóa do vi phạm"`** and a highlighted callout showing the exact reason.
3. `'Chỉnh sửa'` is hidden/disabled; user understands why the post was removed.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Status Badge Tokens:**
  - `Published` (*Đã đăng*): `#E6F4EF` bg, `#17634B` text.
  - `Private` (*Riêng tư*): `#F3F4F6` bg, `#4B5563` text.
  - `Pending` (*Chờ duyệt*): `#FEF3C7` bg, `#92400E` text.
  - `Violation Removed` (*Đã bị xóa do vi phạm*): `#FDECEC` bg, `#C0392B` text + `#FFF5F5` reason box with `#C0392B` left border.
- **4 Required UI States:**
  - **Loading:** 3 `#F3EBD3` skeleton post cards.
  - **Loaded:** Filter chips + paginated post cards + `'Xem thêm'` button when `meta.has_more === true`.
  - **Empty:** `"Bạn chưa có bài viết nào"` + CTA button **`"Tạo bài viết mới"`** (`REQ_09`).
  - **Error:** Error message + `'Thử lại'` retry button.

---

## 6. Technical Contract (Backend & Frontend)

### `GET /api/v1/users/me/posts`
- **Auth:** `requireAuth`
- **Query Params:** `status` (optional comma-separated `PostStatus`), `page` (default `1`), `limit` (default `10`, max `50`).
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "posts": [
        {
          "id": "post_01",
          "title": "Trải nghiệm làm nón lá tại làng Chuông",
          "status": "PUBLISHED",
          "is_edited": true,
          "edited_at": "2026-12-24T03:00:00.000Z",
          "rejection_or_hide_reason": null,
          "village": { "id": "v_01", "name": "Làng nón Chuông", "region": "NORTH" },
          "thumbnail_url": "https://cdn.apex.vn/posts/non-la.webp",
          "likes_count": 24,
          "comments_count": 5,
          "published_at": "2026-12-23T08:00:00.000Z",
          "created_at": "2026-12-23T07:30:00.000Z"
        },
        {
          "id": "post_02",
          "title": "Bán gốm giá rẻ tận xưởng...",
          "status": "HIDDEN",
          "is_edited": false,
          "rejection_or_hide_reason": "Bài viết bị xóa tự động do vi phạm quy định phi thương mại (từ báo cáo cộng đồng đã được xác nhận).",
          "village": { "id": "v_02", "name": "Làng gốm Bát Tràng", "region": "NORTH" },
          "thumbnail_url": null,
          "likes_count": 0,
          "comments_count": 0,
          "published_at": "2026-12-20T09:00:00.000Z",
          "created_at": "2026-12-20T08:00:00.000Z"
        }
      ]
    },
    "meta": { "page": 1, "limit": 10, "total": 2, "has_more": false }
  }
  ```

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Display Own Posts with Status):**  
   **Given** an authenticated user with `Published`, `Private`, and `Pending` posts,  
   **When** they open Profile -> `"Bài viết của tôi"`,  
   **Then** all non-deleted own posts render with their accurate status badges and engagement counts.

2. **AC-02 (Display Violation Removal Reason):**  
   **Given** a user's post was automatically removed due to a confirmed community violation report (`status = 'HIDDEN'` with `rejection_or_hide_reason`),  
   **When** viewing `"Bài viết của tôi"`,  
   **Then** the post displays the `"Đã bị xóa do vi phạm"` badge, clearly shows `rejection_or_hide_reason`, and disables editing/re-publishing.

3. **AC-03 (Filter by Status):**  
   **Given** the user clicks the `'Riêng tư'` (`PRIVATE`) filter chip,  
   **When** `GET /api/v1/users/me/posts?status=PRIVATE` completes,  
   **Then** only `PRIVATE` posts are displayed.

4. **AC-04 (Empty State):**  
   **Given** a new user with `0` posts,  
   **When** viewing `"Bài viết của tôi"`,  
   **Then** an Empty State with a `'Tạo bài viết mới'` CTA is displayed.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-MYP-01` | Open `"Bài viết của tôi"` as Member with mixed statuses | Displays `Published`, `Private`, `Draft`, `Pending` badges accurately |
| `TC-MYP-02` | Post removed by confirmed community violation report | Removed from public feed; shows exact `rejection_or_hide_reason` in `"Bài viết của tôi"` |
| `TC-MYP-03` | Filter by `Published` vs `Private` | Only matching status returned |
| `TC-MYP-04` | Call `GET /api/v1/users/me/posts` without JWT | `401 UNAUTHORIZED` |
| `TC-MYP-05` | User has 0 posts | Empty state renders cleanly with `'Tạo bài viết mới'` button |
