# US-AV4-001-003 — Report Comment from Another User

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-001-003` |
| **Parent PRD** | [PRD-AV4-001 - Post Comments and Discussion](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) |
| **REQ / Jira** | `REQ_11` / `AV-18` (Sprint 1 UI + shared `reports` contract aligned with `REQ_13` & `REQ_19` in Sprint 3) |
| **Priority** | P2 (**Must** in `REQ_11` AC #4 / **Should** full moderation in `REQ_13`) |
| **Target Roles** | `Member`, `Artisan` *(Admins moderate directly via `REQ_19`; Guests cannot report)* |
| **Owner** | NT |
| **Dependencies** | `US-AV4-001-001` (Comments list), `REQ_02` / `AV-9` (JWT Auth), `REQ_13` & `REQ_19` (Shared `reports` table & CMS queue) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** report comments from other users that contain inaccurate craft village information, spam/ads, inappropriate language, or copyright violations,  
> **So that** Admins can review and remove harmful content (`REQ_19`) to keep the community trustworthy and respectful.

---

## 2. Preconditions & Entry Points

- User is authenticated (`MEMBER` or `ARTISAN`) with `users.status === 'ACTIVE'`.
- User is viewing the Comments section of a `PUBLISHED` Post Detail page and sees an active comment written by **another user** (`comment.user_id !== currentUser.id`, i.e., `is_owner === false`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Button Visibility | Display the **`'Báo cáo vi phạm'`** (*Report*) button ONLY on comments written by other users (`is_owner === false`) for logged-in `Member` / `Artisan` accounts. Never display it on the user's own comments (`is_owner === true`). |
| **BR-02** | Guest Handling | Guests do NOT see an active report submission flow (either button is hidden for Guests or clicking it prompts `'Đăng nhập để báo cáo vi phạm'`). Unauthenticated `POST` requests MUST return `401 UNAUTHORIZED`. |
| **BR-03** | Self-Report Guard | Backend MUST reject any attempt to report one's own comment (`comment.user_id === req.user.sub`) with `400 CANNOT_REPORT_OWN_CONTENT`. |
| **BR-04** | Exact 4 Standard Reasons (`REQ_13` Aligned) | Reporter MUST choose 1 of the 4 official reasons from `REQ_13` + optional note (`note`, max `300` chars):<br>1. `INACCURATE_INFO` — **`'Thông tin làng nghề chưa chính xác'`**<br>2. `SPAM_AD` — **`'Spam / Quảng cáo'`**<br>3. `INAPPROPRIATE_LANGUAGE` — **`'Ngôn từ không phù hợp'`**<br>4. `COPYRIGHT_VIOLATION` — **`'Vi phạm bản quyền'`** |
| **BR-05** | Duplicate Prevention (`REQ_13` AC #4) | A single user CANNOT submit multiple reports for the same comment (`@@unique([reporter_id, target_type, target_id])` in `reports`). Duplicate attempts MUST return `409 ALREADY_REPORTED`. |
| **BR-06** | Unified `reports` Table (`REQ_13` & `REQ_19`) | Valid reports are stored in **`reports`** with `target_type = 'COMMENT'`, `target_id = commentId`, and `status = 'PENDING'`. Reporting does NOT auto-hide the comment immediately; Admins review and mark `RESOLVED` (hide/delete comment) or `DISMISSED` in CMS (`REQ_19`). |
| **BR-07** | Post-Submit UI State | On `201 Created`, close popup, show toast **`"Đã ghi nhận báo cáo vi phạm. Quản trị viên sẽ xem xét."`**, and disable the button on that comment as **`'Đã báo cáo'`** (`has_reported = true`). |

---

## 4. User Flows

### 4.1. Happy Path — Report Another User's Comment
1. Logged-in `Member` or `Artisan` sees another user's comment with inaccurate or spam content.
2. User clicks **`'Báo cáo vi phạm'`** (*Report*).
3. Report Popup opens displaying the 4 official radio-button reasons (`REQ_13`) and an optional note textarea (`Ghi chú thêm`, max `300` chars).
4. User selects `'Thông tin làng nghề chưa chính xác'` (`INACCURATE_INFO`) and optionally types `"Giờ mở cửa ghi sai, làng nghề đóng cửa lúc 17h."`.
5. User taps **`'Gửi báo cáo'`** (*Submit Report*). Button shows loading spinner and prevents double-submit.
6. Frontend calls `POST /api/v1/reports` (with `{ target_type: "COMMENT", target_id: commentId, reason, note }`) via `HttpService`.
7. Backend validates JWT + active account + active comment on `PUBLISHED` post + `comment.user_id !== req.user.sub` + uniqueness, inserts row into `reports` (`status = 'PENDING'`), and returns `201 Created`.
8. Popup closes, comment's action updates to disabled `'Đã báo cáo'`, and toast confirms `"Đã ghi nhận báo cáo vi phạm. Quản trị viên sẽ xem xét."`.

### 4.2. Alternate Flow — Previously Reported Comment on Reload
1. User refreshes the Post Detail page.
2. `GET /api/v1/posts/:postId/comments` returns `has_reported: true` for that comment.
3. UI displays `'Đã báo cáo'` (disabled) instead of `'Báo cáo vi phạm'`.

### 4.3. Error Flows
- **Duplicate Report (`409 ALREADY_REPORTED`):** Popup closes, sets `has_reported = true`, and displays info toast `"Bạn đã báo cáo bình luận này trước đó."`.
- **Comment Already Deleted (`404 NOT_FOUND`):** Popup closes, removes deleted comment from list, and displays `"Bình luận này đã bị xóa."`.
- **Network / 500 Failure:** Popup stays open preserving selection/note and shows error toast via `HttpService`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Trigger Button:** Flag icon + `'Báo cáo vi phạm'` (`Inter 12px Medium`, `#5C6660` default, `#C0392B` active). Once reported: muted `'Đã báo cáo'` with checkmark (disabled).
- **Report Popup (`zIndex: 30`):**
  - Surface `#FFFDF5`, border `1px #E6DEC5`, radius `20px`, `shadows.soft`.
  - Title (`Playfair Display 20px SemiBold #183F32`): `"Báo cáo vi phạm"`.
  - 4 radio options matching exact `REQ_13` Vietnamese labels; selected item highlighted with `#17634B` border and `#FAF6E9` fill.
  - Optional textarea (`max 300 chars` with counter `0/300`).
  - Footer: `'Hủy'` (Secondary) & `'Gửi báo cáo'` (`#C0392B` or `#17634B`, disabled until a reason is selected).

---

## 6. Technical Contract (Backend & Frontend)

### 6.1. `POST /api/v1/reports` *(Convenience alias: `POST /api/v1/comments/:commentId/report`)*
- **Auth:** `requireAuth`
- **Request Body (Zod Schema `createReportSchema`):**
  ```ts
  export const createReportSchema = z.object({
    target_type: z.enum(['POST', 'COMMENT']),
    target_id: z.string().min(1, 'Mã đối tượng không hợp lệ.'),
    reason: z.enum([
      'INACCURATE_INFO',
      'SPAM_AD',
      'INAPPROPRIATE_LANGUAGE',
      'COPYRIGHT_VIOLATION',
    ]),
    note: z.string().trim().max(300, 'Ghi chú tối đa 300 ký tự.').optional(),
  });
  ```
- **Request Example:**
  ```json
  {
    "target_type": "COMMENT",
    "target_id": "cm_01j9abc123",
    "reason": "INACCURATE_INFO",
    "note": "Giờ mở cửa thực tế của làng nghề là 8h - 17h."
  }
  ```
- **Guard & DB Logic (for `target_type === 'COMMENT'`):**
  1. Find comment where `{ id: target_id, deleted_at: null }` with `post.status === 'PUBLISHED'` -> else `404 NOT_FOUND`.
  2. If `comment.user_id === req.user.sub` -> `400 CANNOT_REPORT_OWN_CONTENT`.
  3. Insert into `reports` (`reporter_id: req.user.sub`, `target_type: 'COMMENT'`, `target_id`, `reason`, `note`, `status: 'PENDING'`).
  4. On Prisma `P2002` unique violation -> return `409 ALREADY_REPORTED`.
- **Success Response (`201 Created`):**
  ```json
  {
    "success": true,
    "data": {
      "report": {
        "id": "rpt_01j9def456",
        "target_type": "COMMENT",
        "target_id": "cm_01j9abc123",
        "reason": "INACCURATE_INFO",
        "status": "PENDING",
        "created_at": "2026-12-23T08:30:00.000Z"
      }
    }
  }
  ```
- **Error Responses:** `400 VALIDATION_ERROR`, `400 CANNOT_REPORT_OWN_CONTENT`, `401 UNAUTHORIZED`, `403 ACCOUNT_LOCKED`, `404 NOT_FOUND`, `409 ALREADY_REPORTED`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Visibility on Other Users' Comments):**  
   **Given** a logged-in `Member` or `Artisan` viewing comments under a post,  
   **When** the list renders,  
   **Then** other users' comments show `'Báo cáo vi phạm'`, while the user's own comments show `'Chỉnh sửa'` and `'Xóa'` instead.

2. **AC-02 (Submit Report — Happy Path):**  
   **Given** a user clicks `'Báo cáo vi phạm'` on another user's comment,  
   **When** they choose 1 of the 4 official reasons, optionally add a note (`<= 300` chars), and click `'Gửi báo cáo'`,  
   **Then** `POST /api/v1/reports` returns `201 Created`, inserts a `PENDING` row in `reports`, shows confirmation toast, and updates the comment button to `'Đã báo cáo'`.

3. **AC-03 (Prevent Self-Report):**  
   **Given** a user directly sends `POST /api/v1/reports` targeting their own comment,  
   **When** processed by backend,  
   **Then** the API returns `400 CANNOT_REPORT_OWN_CONTENT`.

4. **AC-04 (Prevent Duplicate Report):**  
   **Given** a user has already reported a specific comment,  
   **When** they attempt to submit another report for the same comment,  
   **Then** the backend returns `409 ALREADY_REPORTED` and creates no duplicate row.

5. **AC-05 (Guest Protection):**  
   **Given** an unauthenticated `Guest` calls `POST /api/v1/reports`,  
   **When** the request reaches backend middleware,  
   **Then** `requireAuth` rejects it with `401 UNAUTHORIZED`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-CMT-16` | `Member` reports another user's comment with `SPAM_AD` | `201 Created`, saved in `reports` (`PENDING`), button becomes `'Đã báo cáo'` |
| `TC-CMT-17` | `Artisan` reports inaccurate comment with `INACCURATE_INFO` + note | `201 Created`, appears in Admin CMS report queue (`REQ_19`) |
| `TC-CMT-18` | User attempts to report own comment via API | `400 CANNOT_REPORT_OWN_CONTENT` |
| `TC-CMT-19` | User reports the same comment twice | `409 ALREADY_REPORTED` |
| `TC-CMT-20` | Submit `note` with `301` characters | `400 VALIDATION_ERROR` |
| `TC-CMT-21` | Reload Post Detail after reporting | `GET /comments` returns `has_reported: true`, button disabled |
