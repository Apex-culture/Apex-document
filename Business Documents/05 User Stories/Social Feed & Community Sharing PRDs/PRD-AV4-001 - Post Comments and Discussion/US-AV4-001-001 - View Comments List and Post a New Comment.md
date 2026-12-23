# US-AV4-001-001 — View Comments List and Post a New Comment

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-001-001` |
| **Parent PRD** | [PRD-AV4-001 - Post Comments and Discussion](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) |
| **REQ / Jira** | `REQ_11` / `AV-18` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Guest` (Read-only), `Member`, `Artisan` (`Nghệ nhân xác thực`), `Admin` |
| **Owner** | NT |
| **Dependencies** | `REQ_08` / `AV-15` (Post Detail Page), `REQ_09`–`REQ_10` / `AV-16`–`AV-17` (`posts` table), `REQ_02` / `AV-9` (Login/JWT), `AV-29`–`AV-30` (BE Base & FE `HttpService`) |

---

## 1. User Story

> **As a** user (`Guest`, `Member`, `Artisan`, or `Admin`),  
> **I want to** view the comments section at the bottom of a post detail page and (when logged in) submit a new comment,  
> **So that** I can read community experiences, ask practical craft village travel tips, or contribute factual feedback.

---

## 2. Preconditions & Entry Points

- **Entry Point:** User opens a **Post Detail Page** (`/posts/:postId`) from the Social Feed (`REQ_08`), Craft Village Detail (`REQ_07`), Profile `'Đã lưu'` / `'Bài viết của tôi'` (`REQ_03`, `REQ_10`), or a shared link (`REQ_12`).
- **Target Precondition:** Target post exists in `posts` with `status = 'PUBLISHED'`.
- **Auth Context:**
  - **Guest:** Unauthenticated (`req.user === undefined`).
  - **Logged-in User:** Valid JWT Bearer token (`role` in `['MEMBER', 'ARTISAN', 'ADMIN']`) with `users.status === 'ACTIVE'`.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Comments Section Layout | At the bottom of the Post Detail page, display the **Comments Section** (`Bình luận`) showing: (1) **Total active comment count** (`Bình luận (N)`), (2) **Comment input box + `'Gửi'` button** (logged-in users) OR **`'Đăng nhập để bình luận'`** prompt (Guests), and (3) **Paginated list of active comments**. |
| **BR-02** | Post Status & Active Guard | Only comments with `deleted_at IS NULL` under a `PUBLISHED` post are returned and counted. Calls targeting `DRAFT`, `PENDING`, `REJECTED`, `HIDDEN`, or non-existent posts MUST return `404 NOT_FOUND`. |
| **BR-03** | Ordering & Pagination | Comments are sorted by `created_at DESC` (newest first) so newly submitted comments appear immediately at the top. Default `limit = 20` (`1..50`), with `'Xem thêm bình luận'` (*Load more*) when `meta.has_more === true`. |
| **BR-04** | Verified Artisan Recognition | If the comment author has `role === 'ARTISAN'` and `is_verified_artisan === true` (`REQ_01`, `REQ_16`), display the **`'Nghệ nhân xác thực'`** pill badge beside their name so travelers clearly recognize local artisan advice. |
| **BR-05** | Text Validation | Trim leading/trailing whitespace before validation. Valid length: `1..500` characters (`COMMENT_MAX_LENGTH = 500`). Empty or whitespace-only text keeps `'Gửi'` disabled on FE and returns `400 VALIDATION_ERROR` on BE. |
| **BR-06** | Persistence & Atomic Count | Valid submission writes to `comments` (`is_edited = false`, `deleted_at = null`) and atomically increments `posts.comments_count` by `1` inside `prisma.$transaction`. |
| **BR-07** | Immediate Display | On `201 Created`, the new comment is immediately prepended to the list, total count increases by `1`, Feed store `comments_count` syncs, and the input box clears. |
| **BR-08** | Guest Read-Only Policy | Guests can read and paginate comments, see NO Edit/Delete/Report buttons, and see a **`'Đăng nhập để bình luận'`** (*"Log in to comment"*) prompt button redirecting to Login (`REQ_02`) with `returnUrl` back to the current Post Detail page. |
| **BR-09** | Privacy, XSS & Account Lock | Author object exposes ONLY `{ id, full_name, avatar_url, role, is_verified_artisan }` (NEVER `email`, `phone`, `password_hash`, or `business_license_url`). Render comment text strictly as plain text (XSS-safe). Locked accounts (`status = 'LOCKED'`) receive `403 ACCOUNT_LOCKED`. |
| **BR-10** | Double-Submit & Rate Limit | `'Gửi'` button disables during in-flight `POST`. Backend rate-limits creation to max `10 comments/min` per user (`429 RATE_LIMITED`). |

---

## 4. User Flows

### 4.1. Happy Path — Logged-in Member / Artisan Writes a Comment
1. Logged-in user scrolls to the bottom of a `PUBLISHED` Post Detail page.
2. Frontend calls `GET /api/v1/posts/:postId/comments?page=1&limit=20` via `HttpService`.
3. UI displays `Bình luận (N)`, the input box (placeholder: `"Hỏi thêm kinh nghiệm đi trải nghiệm hoặc góp ý thông tin..."`), character counter (`0/500`), disabled `'Gửi'` button, and existing comments.
4. User types `"Cho mình hỏi làng gốm Thanh Hà cuối tuần có workshop tự nặn gốm không ạ?"` (`72/500`). `'Gửi'` becomes enabled.
5. User clicks `'Gửi'`. Button enters loading state and disables duplicate taps.
6. Frontend sends `POST /api/v1/posts/:postId/comments` via `HttpService`.
7. Backend validates JWT + active account + `PUBLISHED` post + Zod schema, inserts into `comments`, increments `posts.comments_count`, and returns `201 Created`.
8. Frontend prepends the new comment to the top of the list, updates `Bình luận (N+1)`, clears the input box, and resets counter to `0/500`.

### 4.2. Alternate Flow — Guest Views Comments
1. Unauthenticated Guest opens a `PUBLISHED` Post Detail page and scrolls to the Comments section.
2. Frontend calls `GET /api/v1/posts/:postId/comments?page=1&limit=20` without Bearer token.
3. UI renders total count `Bình luận (N)` and the read-only list of comments.
4. Where the composer sits for logged-in users, UI displays a prompt box: **`"Đăng nhập để bình luận"`** with a `'Đăng nhập'` CTA button.
5. Guest taps `'Đăng nhập'` -> navigates to Login (`REQ_02`) with `returnUrl=/posts/:postId`; after logging in, returns directly to the post with the composer unlocked.

### 4.3. Error Flows
- **Whitespace / Over 500 Chars:** `'Gửi'` stays disabled, counter turns `#C0392B` red if `> 500`; direct API call returns `400 VALIDATION_ERROR`.
- **Expired Session (`401 INVALID_TOKEN`):** `HttpService` prompts re-login while preserving typed draft text.
- **Locked Account (`403 ACCOUNT_LOCKED`):** Toast informs `"Tài khoản của bạn hiện đang bị khóa."`.
- **Post Hidden/Deleted (`404 NOT_FOUND`):** Toast informs `"Bài viết không còn khả dụng."`.
- **Network / 500 Failure:** Typed text is **retained** in input box, `'Gửi'` re-enables, and error toast displays `"Không thể gửi bình luận. Vui lòng thử lại."`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Container:** `#FFFDF5` card surface (`colors.surface.white`) on `#FAF6E9` cream canvas, `1px #E6DEC5` border, `16px` radius.
- **Section Heading:** `Playfair Display 20px SemiBold #183F32` — `Bình luận (12)`.
- **Comment Row:**
  - Avatar (`36×36px` circle) + `full_name` (`Inter 14px SemiBold #183F32`) + optional **`Nghệ nhân xác thực`** badge (`#F6EBC9` pill, `#183F32` text, gold icon) + relative timestamp (`Inter 12px #5C6660`) + optional `· Đã chỉnh sửa`.
  - Comment body: `Inter 15px / 22px #1F2937` (plain text, line breaks preserved).
  - Actions:
    - Own comment (`is_owner === true`): `'Chỉnh sửa'` (`Edit`) & `'Xóa'` (`Delete`).
    - Other user's comment (`is_owner === false` and authenticated): `'Báo cáo vi phạm'` (`Report`).
    - Guest: No action buttons.
- **4 Required UI States (`StateContainer`):**
  - **Loading:** 3 `#F3EBD3` parchment skeleton rows.
  - **Loaded:** Header count + composer/Guest prompt + comments list + optional `'Xem thêm bình luận'`.
  - **Empty:** Header shows `Bình luận (0)`; empty block reads `"Chưa có bình luận nào. Hãy là người đầu tiên đặt câu hỏi hoặc chia sẻ kinh nghiệm!"`.
  - **Error:** Clear error alert + `'Thử lại'` retry button.

---

## 6. Technical Contract (Backend & Frontend)

### 6.1. `GET /api/v1/posts/:postId/comments`
- **Auth:** `optionalAuth`
- **Query Params:** `page` (default `1`), `limit` (default `20`, max `50`).
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "comments": [
        {
          "id": "cm_01j9abc123",
          "post_id": "post_01j9xyz789",
          "content": "Làng gốm Thanh Hà mở cửa từ 8h sáng, cuối tuần có trải nghiệm chuốt gốm nhé bạn!",
          "is_edited": false,
          "created_at": "2026-12-23T08:15:00.000Z",
          "updated_at": "2026-12-23T08:15:00.000Z",
          "is_owner": false,
          "has_reported": false,
          "author": {
            "id": "usr_artisan_01",
            "full_name": "Trần Văn Bảy",
            "avatar_url": "https://res.cloudinary.com/apex/avatars/bay.webp",
            "role": "ARTISAN",
            "is_verified_artisan": true
          }
        }
      ]
    },
    "meta": {
      "page": 1,
      "limit": 20,
      "total": 12,
      "has_more": false
    }
  }
  ```
- **Error Responses:** `404 NOT_FOUND` (post missing or `status !== 'PUBLISHED'`).

### 6.2. `POST /api/v1/posts/:postId/comments`
- **Auth:** `requireAuth`
- **Request Body (Zod Schema `createCommentSchema`):**
  ```ts
  export const createCommentSchema = z.object({
    content: z
      .string({ required_error: 'Nội dung bình luận không được để trống.' })
      .trim()
      .min(1, 'Nội dung bình luận không được để trống.')
      .max(500, 'Bình luận tối đa 500 ký tự.'),
  });
  ```
- **Database Transaction:**
  1. Verify `Post` exists with `{ id: postId, status: 'PUBLISHED' }` -> else `404 NOT_FOUND`.
  2. Inside `prisma.$transaction`:
     - `prisma.comment.create({ data: { post_id: postId, user_id: req.user.sub, content } })`
     - `prisma.post.update({ where: { id: postId }, data: { comments_count: { increment: 1 } } })`
- **Success Response (`201 Created`):**
  ```json
  {
    "success": true,
    "data": {
      "comment": {
        "id": "cm_01j9abc124",
        "post_id": "post_01j9xyz789",
        "content": "Cho mình hỏi làng gốm Thanh Hà cuối tuần có workshop tự nặn gốm không ạ?",
        "is_edited": false,
        "created_at": "2026-12-23T08:20:00.000Z",
        "updated_at": "2026-12-23T08:20:00.000Z",
        "is_owner": true,
        "has_reported": false,
        "author": {
          "id": "usr_member_01",
          "full_name": "Nguyễn Minh Anh",
          "avatar_url": null,
          "role": "MEMBER",
          "is_verified_artisan": false
        }
      },
      "comments_count": 13
    }
  }
  ```
- **Error Responses:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED` / `INVALID_TOKEN`, `403 ACCOUNT_LOCKED`, `404 NOT_FOUND`, `429 RATE_LIMITED`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Comments Section Composition):**  
   **Given** a `PUBLISHED` post with 5 active comments,  
   **When** any user scrolls to the bottom of the Post Detail page,  
   **Then** the Comments section displays total count `5`, the list of 5 comments (newest first, with `'Nghệ nhân xác thực'` badges on verified Artisan authors), and either the comment composer (logged-in) or `'Đăng nhập để bình luận'` prompt (Guest).

2. **AC-02 (Create Comment — Happy Path):**  
   **Given** a logged-in `Member` or `Artisan` on a `PUBLISHED` Post Detail page,  
   **When** they enter valid non-empty text (`<= 500` chars) and click `'Gửi'`,  
   **Then** the comment is saved to `comments`, `posts.comments_count` increments by `1`, the comment appears immediately at the top of the list, and the input box clears.

3. **AC-03 (Validation — Empty / Whitespace / Over Limit):**  
   **Given** a logged-in user typing whitespace-only text or `501` characters,  
   **When** they try to submit,  
   **Then** `'Gửi'` remains disabled with character limit feedback, and direct API calls return `400 VALIDATION_ERROR`.

4. **AC-04 (Guest Read-Only & Login Prompt):**  
   **Given** an unauthenticated `Guest` viewing a Post Detail page,  
   **When** the Comments section renders,  
   **Then** the Guest can read and paginate comments, sees `'Đăng nhập để bình luận'` instead of the input box, sees no Edit/Delete/Report actions, and clicking the prompt redirects to Login with `returnUrl`.

5. **AC-05 (Unauthenticated & Locked Account Protection):**  
   **Given** an unauthenticated request (or a `LOCKED` user JWT) sent to `POST /api/v1/posts/:postId/comments`,  
   **When** processed by backend middleware,  
   **Then** the API rejects it with `401 UNAUTHORIZED` (or `403 ACCOUNT_LOCKED`).

6. **AC-06 (Unpublished Post Guard):**  
   **Given** a post with `status` in `['DRAFT', 'PENDING', 'REJECTED', 'HIDDEN']`,  
   **When** calling `GET` or `POST /api/v1/posts/:postId/comments`,  
   **Then** the backend returns `404 NOT_FOUND`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-CMT-01` | `Member` posts valid Vietnamese comment | `201 Created`, saved in `comments`, `comments_count + 1`, prepended immediately |
| `TC-CMT-02` | Verified `Artisan` posts a travel tip comment | `201 Created`, author shows `'Nghệ nhân xác thực'` badge |
| `TC-CMT-03` | Submit whitespace-only or 501-char comment | Client disables `'Gửi'`; API returns `400 VALIDATION_ERROR` |
| `TC-CMT-04` | `Guest` views comments on Post Detail | `200 OK`, reads comments, sees `'Đăng nhập để bình luận'`, no edit/delete/report |
| `TC-CMT-05` | Direct `POST` without Bearer token | `401 UNAUTHORIZED` |
| `TC-CMT-06` | Rapid double-click on `'Gửi'` | Single `POST` sent; button disabled while in flight |
| `TC-CMT-07` | Request comments on `PENDING` or `HIDDEN` post | `404 NOT_FOUND` |
| `TC-CMT-08` | Author privacy check on response payload | No `email`, `phone`, `password_hash`, or `business_license_url` exposed |
