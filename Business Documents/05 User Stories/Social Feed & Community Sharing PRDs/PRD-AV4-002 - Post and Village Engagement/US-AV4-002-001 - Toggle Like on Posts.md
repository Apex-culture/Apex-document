# US-AV4-002-001 — Toggle Like on Posts

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-002-001` |
| **Parent PRD** | [PRD-AV4-002 - Post and Village Engagement](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) |
| **REQ / Jira** | `REQ_12` / `AV-19` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` *(Authenticated toggle)*; `Guest` *(Prompted to log in)* |
| **Owner** | NT |
| **Dependencies** | `REQ_08` / `AV-15` (Social Feed & Post Detail), `REQ_09`–`REQ_10` / `AV-16`–`AV-17` (`posts` table), `REQ_02` / `AV-9` (Login/JWT), `AV-29`–`AV-30` (BE Base & FE `HttpService`) |

---

## 1. User Story

> **As a** user (`Member` or `Artisan`) browsing the Social Feed or viewing a Post Detail page,  
> **I want to** like and unlike community posts with immediate visual and database updates,  
> **So that** I can appreciate helpful craft village stories and surface popular experiences on the feed.

---

## 2. Preconditions & Entry Points

- **Entry Points:**
  1. **Social Feed Post Card (`REQ_08`):** Displays the 3-button Action Bar (**Thích / Like**, **Lưu / Bookmark**, **Chia sẻ / Share**).
  2. **Post Detail Page (`REQ_08` / `REQ_11`):** Displays the same 3-button Action Bar.
- **Target Precondition:** Target post exists in `posts` with `status = 'PUBLISHED'`.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | 3-Action Bar Standard | Every `PUBLISHED` post (on Feed and Post Detail) MUST display 3 interaction buttons: **Thích (Like)** with live count, **Lưu (Bookmark)**, and **Chia sẻ (Share)**. |
| **BR-02** | Authenticated Toggle | Logged-in users (`MEMBER`, `ARTISAN`, `ADMIN` with `status = 'ACTIVE'`) clicking **Thích** toggle between Liked (`is_liked: true`) and Unliked (`is_liked: false`). Uniqueness is enforced by `@@unique([user_id, post_id])` on `post_likes`. |
| **BR-03** | Atomic DB Update | Toggling Like executes inside `prisma.$transaction`: inserts/deletes the row in `post_likes` AND updates `posts.likes_count` immediately (clamped `>= 0`). This count also powers "Most Popular / Nổi bật nhất" sorting in `REQ_08`. |
| **BR-04** | Optimistic UI & Reconciliation | Frontend flips heart icon (`outline` ↔ `filled #C0392B`) and updates displayed count (`+1` / `-1`) immediately on tap, then reconciles with the server's authoritative `{ is_liked, likes_count }`. On API error, UI rolls back cleanly and shows an error toast. |
| **BR-05** | Guest Login Prompt | Unauthenticated **Guests** clicking **Thích (Like)** MUST NOT send a mutation request and MUST NOT alter the displayed count. UI immediately displays a Login Prompt (`"Vui lòng đăng nhập để thích bài viết."` with `'Đăng nhập'` CTA redirecting to `REQ_02` Login + `returnUrl`). |
| **BR-06** | Unpublished Post Guard | Calling `POST /api/v1/posts/:postId/like` on a `DRAFT`, `PENDING`, `REJECTED`, `HIDDEN`, or non-existent post MUST return `404 NOT_FOUND`. |
| **BR-07** | Rapid-Tap & Concurrency Safety | Frontend locks the Like button per `postId` while a request is in flight. Backend unique constraint + transaction guarantees no duplicate likes or negative `likes_count`. |
| **BR-08** | Cross-Screen Sync | Liking/unliking on Post Detail immediately updates the same Post Card in Social Feed (`REQ_08`) and Profile `'Đã lưu'` (`REQ_03`) without a manual refresh. |
| **BR-09** | Count Formatting | Display exact integers up to `999` (`0`, `14`, `256`), compact format above `1,000` (`1.2K`, `10.5K`). |

---

## 4. User Flows

### 4.1. Happy Path — Logged-in Member / Artisan Likes & Unlikes a Post
1. User sees a `PUBLISHED` post with `is_liked: false` and `likes_count: 14`.
2. User clicks **Thích** (`heart-outline`).
3. UI optimistically switches to filled `#C0392B` heart and shows `15`.
4. Frontend calls `POST /api/v1/posts/:postId/like` via `HttpService`.
5. Backend verifies JWT + active account + `PUBLISHED` post, inserts into `post_likes`, updates `posts.likes_count = 15`, and returns `200 OK` `{ post_id, is_liked: true, likes_count: 15 }`.
6. Frontend syncs shared post state across Feed & Detail screens.
7. Clicking **Thích** again reverts icon to outline, deletes `post_likes` row, updates `posts.likes_count = 14`, and returns `{ post_id, is_liked: false, likes_count: 14 }`.

### 4.2. Alternate Flow — Guest Clicks Like
1. Unauthenticated `Guest` taps **Thích** on a Post Card or Post Detail.
2. Frontend intercepts `!isAuthenticated` and shows the **Login Prompt Modal**:
   - Title: `"Đăng nhập để tiếp tục"`
   - Body: `"Vui lòng đăng nhập để thả tim bài viết và tương tác cùng cộng đồng làng nghề."`
   - Actions: `'Để sau'` (Cancel) / `'Đăng nhập'` -> Login (`REQ_02`) with `returnUrl`.
3. Heart icon and count remain unchanged; zero mutation API requests are sent.

### 4.3. Error Flows
- **Network / 500 Failure:** Optimistic flip rolls back cleanly and `HttpService` shows `"Không thể cập nhật lượt thích. Vui lòng thử lại."`.
- **Expired Token (`401 INVALID_TOKEN`):** Rollback + prompt re-login.
- **Locked Account (`403 ACCOUNT_LOCKED`):** Rollback + toast `"Tài khoản của bạn hiện đang bị khóa."`.
- **Post Hidden (`404 NOT_FOUND`):** Rollback + toast `"Bài viết không còn khả dụng."`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Action Bar:** Horizontal 3-button bar separated by `1px #E6DEC5` divider, minimum `44×44px` touch target per button.
- **Like Button:**
  - Unliked: `ApexIcon name="heart" variant="outline"` (`#5C6660`) + count (`Inter 13px Medium #5C6660`).
  - Liked: `ApexIcon name="heart" variant="filled"` (`#C0392B`) + count (`Inter 13px SemiBold #C0392B`).

---

## 6. Technical Contract (Backend & Frontend)

### 6.1. `POST /api/v1/posts/:postId/like`
- **Auth:** `requireAuth`
- **Request Body:** None required (toggle endpoint).
- **Transaction Logic:**
  1. Verify `Post` exists with `{ id: postId, status: 'PUBLISHED' }` -> else `404 NOT_FOUND`.
  2. Inside `prisma.$transaction`:
     - Check existing `PostLike` for `(user_id, post_id)`.
     - If exists -> delete it (`is_liked = false`); else -> create it (`is_liked = true`).
     - Recompute or update `posts.likes_count` atomically so DB count never drifts.
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "post_id": "post_01j9xyz789",
      "is_liked": true,
      "likes_count": 15
    }
  }
  ```
- **Error Responses:** `401 UNAUTHORIZED` / `INVALID_TOKEN`, `403 ACCOUNT_LOCKED`, `404 NOT_FOUND`.

### 6.2. Required Feed & Detail Integration (`REQ_08`)
`GET /api/v1/posts` and `GET /api/v1/posts/:postId` (`optionalAuth`) batch-query `post_likes` for `req.user.sub` (avoiding N+1) and return `is_liked: boolean` (`false` for Guests) alongside `likes_count`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (3 Action Buttons Visible):**  
   **Given** any `PUBLISHED` post rendered on Social Feed or Post Detail,  
   **When** the card loads,  
   **Then** it displays the 3 action buttons: **Thích (Like)**, **Lưu (Bookmark)**, and **Chia sẻ (Share)**.

2. **AC-02 (Toggle Like On & Persist):**  
   **Given** a logged-in `Member` or `Artisan` viewing a post (`is_liked = false`, `likes_count = 10`),  
   **When** they click **Thích**,  
   **Then** the heart immediately fills, count becomes `11`, `POST /api/v1/posts/:postId/like` persists the change to `post_likes` & `posts.likes_count`, and the state remains after page reload.

3. **AC-03 (Toggle Like Off / Unlike):**  
   **Given** a user viewing a post they previously liked (`is_liked = true`, `likes_count = 11`),  
   **When** they click **Thích** again,  
   **Then** the heart returns to outline, `post_likes` row is deleted, and `posts.likes_count` updates to `10`.

4. **AC-04 (Guest Login Prompt):**  
   **Given** an unauthenticated `Guest` viewing a post,  
   **When** they click **Thích**,  
   **Then** the system prompts them to log in without modifying `likes_count` or firing a mutation API call.

5. **AC-05 (Error Rollback):**  
   **Given** a network/server error occurs during Like toggle,  
   **When** the request fails,  
   **Then** optimistic UI state rolls back accurately and an error toast is displayed.

6. **AC-06 (Unpublished Post Protection):**  
   **Given** a `DRAFT`, `PENDING`, or `HIDDEN` post,  
   **When** calling `POST /api/v1/posts/:postId/like`,  
   **Then** the backend returns `404 NOT_FOUND`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-LIKE-01` | `Member` likes a `PUBLISHED` post | `200 OK`, `is_liked: true`, `likes_count + 1`, persists after reload |
| `TC-LIKE-02` | `Artisan` unlikes a previously liked post | `200 OK`, `is_liked: false`, `likes_count - 1`, never `< 0` |
| `TC-LIKE-03` | `Guest` clicks Like in UI | Login prompt appears, count unchanged, 0 API requests |
| `TC-LIKE-04` | Direct unauthenticated `POST /posts/:id/like` | `401 UNAUTHORIZED` |
| `TC-LIKE-05` | Like on Post Detail, navigate back to Feed | Feed card reflects updated `is_liked` & `likes_count` immediately |
| `TC-LIKE-06` | Network failure on Like toggle | Optimistic UI rolls back + error toast shown |
| `TC-LIKE-07` | Like a `HIDDEN` or `PENDING` post | `404 NOT_FOUND` |
