# US-AV4-002-002 — Bookmark Favorite Posts and Craft Villages

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-002-002` |
| **Parent PRD** | [PRD-AV4-002 - Post and Village Engagement](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) |
| **REQ / Jira** | `REQ_12` / `AV-19` (synced with `REQ_03` Profile `'Đã lưu'` tab & `REQ_07` `'Lưu làng nghề'` button — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` *(Authenticated bookmark & Profile `'Đã lưu'`)*; `Guest` *(Prompted to log in)* |
| **Owner** | NT |
| **Dependencies** | `REQ_03` / `AV-10` (Profile `'Đã lưu'` Tab), `REQ_07` / `AV-14` (Craft Village Detail `craft_villages`), `REQ_08` / `AV-15` (Social Feed & Post Detail), `REQ_02` / `AV-9` (Login/JWT), `AV-29`–`AV-30` (BE Base & FE `HttpService`) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** bookmark favorite community posts and craft villages and view them in the **`'Đã lưu'`** (*Saved*) tab of my Personal Profile,  
> **So that** I can organize destinations and experience reviews to revisit when planning my real-world craft village trip.

---

## 2. Preconditions & Entry Points

- **Bookmark Trigger Points:**
  1. **Social Feed Post Card (`REQ_08`)** — **Lưu (Bookmark)** button in the 3-button Action Bar.
  2. **Post Detail Page (`REQ_08` / `REQ_11`)** — **Lưu (Bookmark)** button in the 3-button Action Bar.
  3. **Craft Village Detail Page (`REQ_07`)** — **`'Lưu làng nghề'`** quick action button alongside `'Lập lịch trình với AI'`.
- **Viewing Saved Items:**
  - **Personal Profile (`REQ_03`) -> Tab `'Đã lưu'`** (*Saved*, displayed alongside `'Bài viết của tôi'`).
- **Target Precondition:** Target Post (`posts`) or Craft Village (`craft_villages`) exists and has `status = 'PUBLISHED'`.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Dual-Target Bookmarking | Users can bookmark **both** `PUBLISHED` community **Posts** (`target_type = 'POST'`) and active **Craft Villages** (`target_type = 'CRAFT_VILLAGE'`, referencing `craft_villages`). |
| **BR-02** | Idempotent Toggle & Uniqueness | Clicking Bookmark toggles saved state (`is_bookmarked: true` ↔ `false`). Enforced by `@@unique([user_id, post_id])` and `@@unique([user_id, village_id])` on `bookmarks`. |
| **BR-03** | Profile `'Đã lưu'` Tab (`REQ_03`) | All bookmarked items appear inside the user's Profile **`'Đã lưu'`** tab, segmented into two clear sub-tabs: **`Bài viết` (Posts)** and **`Làng nghề` (Craft Villages)**, sorted by newest bookmarked first (`bookmarks.created_at DESC`) with live counts and pagination. |
| **BR-04** | Quick Unbookmark inside `'Đã lưu'` | Users can unbookmark any saved post or craft village directly from the `'Đã lưu'` tab; the card removes immediately and the count badge decrements by `1`. |
| **BR-05** | Guest Login Prompt | Unauthenticated **Guests** clicking **Lưu (Bookmark)** or **`'Lưu làng nghề'`** MUST NOT call the mutation API; UI immediately displays a Login Prompt (`"Vui lòng đăng nhập để lưu bài viết/làng nghề yêu thích."` + `'Đăng nhập'` CTA with `returnUrl`). |
| **BR-06** | Hidden / Unpublished Resilience | `GET /api/v1/bookmarks` MUST exclude posts whose status later changed from `PUBLISHED` to `HIDDEN` (via `REQ_10` / `REQ_19`) and soft-deleted/hidden `craft_villages` (`REQ_17` AC #4), ensuring the `'Đã lưu'` tab never crashes or shows dead links. |
| **BR-07** | Optimistic UI & Cross-Screen Sync | Clicking Bookmark updates the icon immediately (`outline` ↔ `filled #17634B`), shows toast (`"Đã lưu vào mục Đã lưu"` / `"Đã bỏ lưu"`), syncs Feed/Post Detail/Village Detail/Profile `'Đã lưu'`, and rolls back with an error toast on `HttpService` failure. |

---

## 4. User Flows

### 4.1. Happy Path — Bookmark a Post & Open Profile `'Đã lưu'`
1. Logged-in `Member` or `Artisan` sees a `PUBLISHED` post (`is_bookmarked: false`).
2. User clicks **Lưu (Bookmark)**.
3. Icon optimistically switches to filled `#17634B` and toast shows `"Đã lưu vào mục Đã lưu"`.
4. Frontend calls `POST /api/v1/bookmarks/toggle` with `{ "target_type": "POST", "target_id": "post_01j9xyz789" }`.
5. Backend verifies JWT + active account + `PUBLISHED` post, inserts row into `bookmarks`, and returns `200 OK` `{ target_type: "POST", target_id: "post_01j9xyz789", is_bookmarked: true }`.
6. User opens **Hồ sơ cá nhân (`REQ_03`) -> Tab `'Đã lưu'` -> Sub-tab `'Bài viết'`**.
7. Frontend fetches `GET /api/v1/bookmarks?type=POST&page=1&limit=20`; the saved post appears at the top. Tapping it opens Post Detail.

### 4.2. Happy Path — Bookmark a Craft Village (`REQ_07` Integration)
1. Logged-in user views *Làng gốm Thanh Hà* on Craft Village Detail (`REQ_07`).
2. User clicks **`'Lưu làng nghề'`**.
3. Frontend calls `POST /api/v1/bookmarks/toggle` with `{ "target_type": "CRAFT_VILLAGE", "target_id": "vil_thanh_ha" }`.
4. Backend saves row to `bookmarks` and returns `is_bookmarked: true`; button updates to **`'Đã lưu làng nghề'`**.
5. User opens **Hồ sơ cá nhân -> Tab `'Đã lưu'` -> Sub-tab `'Làng nghề'`**; *Làng gốm Thanh Hà* appears at the top with region, province, opening hours, and quick tap to Village Detail.

### 4.3. Alternate Flow — Quick Unbookmark inside `'Đã lưu'`
1. Inside `'Đã lưu'` (`Bài viết` or `Làng nghề`), user taps the filled Bookmark icon on an item.
2. Item immediately disappears from the list, count badge decrements by `1`, and `POST /api/v1/bookmarks/toggle` removes the row. If count hits `0`, renders the Empty state with CTA to explore Social Feed / Craft Village Map.

### 4.4. Alternate Flow — Guest Clicks Bookmark
1. Unauthenticated `Guest` taps **Lưu** on a Post or **`'Lưu làng nghề'`** on a Craft Village.
2. Login Prompt Modal opens (`"Vui lòng đăng nhập để lưu nội dung yêu thích."` + `'Đăng nhập'` CTA -> `REQ_02` Login with `returnUrl`). No API write is fired.

### 4.5. Error Flows
- **Unpublished / Hidden Target (`404 NOT_FOUND`):** Optimistic toggle rolls back + toast `"Nội dung không còn khả dụng để lưu."`.
- **Expired JWT (`401 INVALID_TOKEN`):** Rollback + prompt re-login.
- **Fetch Failure on `'Đã lưu'` Tab (`500` / Offline):** `StateContainer` displays `Error` state with `'Thử lại'` button.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

### 5.1. Bookmark Controls
- **Post Action Bar:** `bookmark` outline (`#5C6660`, `'Lưu'`) vs `bookmark` filled (`#17634B`, `'Đã lưu'`).
- **Craft Village Detail (`REQ_07`):** Secondary/Gold pill button `'Lưu làng nghề'` vs active filled `'Đã lưu'`.

### 5.2. Profile `'Đã lưu'` Tab (`REQ_03`)
- **Canvas:** `#FAF6E9` cream background (`HeritageScreen`), `#FFFDF5` cards with `1px #E6DEC5` border.
- **Sub-tab Switcher:**
  - `Bài viết (N)` — Active `#17634B` pill with `#FFFDF5` text.
  - `Làng nghề (M)` — Inactive `#FFFDF5` pill with `#183F32` text.
- **4 Required UI States (`StateContainer`):**
  - **Loading:** `#F3EBD3` skeleton cards.
  - **Loaded:** Paginated saved Posts or Craft Villages with quick-unbookmark icon.
  - **Empty:**
    - `Bài viết`: `"Bạn chưa lưu bài viết nào"` + CTA `'Khám phá bảng tin'` (`REQ_08`).
    - `Làng nghề`: `"Bạn chưa lưu làng nghề nào"` + CTA `'Khám phá bản đồ làng nghề'` (`REQ_06`).
  - **Error:** Clear error message + `'Thử lại'` button.

---

## 6. Technical Contract (Backend & Frontend)

### 6.1. `POST /api/v1/bookmarks/toggle`
- **Auth:** `requireAuth`
- **Request Body (Zod Schema `toggleBookmarkSchema`):**
  ```ts
  export const toggleBookmarkSchema = z.object({
    target_type: z.enum(['POST', 'CRAFT_VILLAGE']),
    target_id: z.string().min(1, 'Mã đối tượng không hợp lệ.'),
  });
  ```
- **Guard & DB Logic:**
  1. If `target_type === 'POST'`: verify `Post` exists with `{ id: target_id, status: 'PUBLISHED' }` -> else `404 NOT_FOUND`.
  2. If `target_type === 'CRAFT_VILLAGE'`: verify `CraftVillage` exists with `{ id: target_id, status: 'PUBLISHED' }` -> else `404 NOT_FOUND`.
  3. Toggle matching row in `bookmarks` (`(user_id, post_id)` or `(user_id, village_id)`).
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "target_type": "POST",
      "target_id": "post_01j9xyz789",
      "is_bookmarked": true
    }
  }
  ```

### 6.2. `GET /api/v1/bookmarks`
- **Auth:** `requireAuth`
- **Query Parameters:** `type` (`'POST' | 'CRAFT_VILLAGE'`, default `'POST'`), `page` (default `1`), `limit` (default `20`, max `50`).
- **Success Response (`200 OK` — example `type=CRAFT_VILLAGE`):**
  ```json
  {
    "success": true,
    "data": {
      "items": [
        {
          "bookmark_id": "bm_01j9ghi002",
          "target_type": "CRAFT_VILLAGE",
          "saved_at": "2026-12-23T09:10:00.000Z",
          "craft_village": {
            "id": "vil_thanh_ha",
            "slug": "lang-gom-thanh-ha",
            "name": "Làng gốm Thanh Hà",
            "region": "Miền Trung",
            "province": "Quảng Nam",
            "craft_type": "Gốm",
            "avatar_url": "https://res.cloudinary.com/apex/villages/thanh-ha.webp",
            "opening_hours": "08:00 - 17:30",
            "estimated_cost": "35.000đ - 100.000đ",
            "is_verified": true
          }
        }
      ],
      "counts": {
        "posts": 5,
        "craft_villages": 3
      }
    },
    "meta": {
      "page": 1,
      "limit": 20,
      "total": 3,
      "has_more": false
    }
  }
  ```

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Bookmark Post -> Profile `'Đã lưu'`):**  
   **Given** a logged-in `Member` or `Artisan` viewing a `PUBLISHED` post,  
   **When** they click **Lưu (Bookmark)**,  
   **Then** `POST /api/v1/bookmarks/toggle` returns `200 OK` (`is_bookmarked: true`), the icon highlights as saved, and the post appears in Profile **`'Đã lưu' -> 'Bài viết'`**.

2. **AC-02 (Bookmark Craft Village -> Profile `'Đã lưu'`):**  
   **Given** a logged-in user viewing an active Craft Village Detail page (`REQ_07`),  
   **When** they click **`'Lưu làng nghề'`**,  
   **Then** `is_bookmarked` persists as `true` and the village appears in Profile **`'Đã lưu' -> 'Làng nghề'`**.

3. **AC-03 (Unbookmark Syncs Across Screens):**  
   **Given** a user unbookmarks a saved post or craft village from either the Detail screen or Profile `'Đã lưu'`,  
   **When** the toggle completes,  
   **Then** the item is removed from `'Đã lưu'` and the Bookmark icon updates to outline on Feed / Detail screens.

4. **AC-04 (Guest Login Prompt):**  
   **Given** an unauthenticated `Guest` clicks **Lưu** or **`'Lưu làng nghề'`**,  
   **When** the click runs,  
   **Then** the system prompts the Guest to log in without creating any bookmark record.

5. **AC-05 (Hidden Post / Soft-Deleted Village Resilience):**  
   **Given** a bookmarked post later becomes `HIDDEN` (`REQ_10`/`REQ_19`) or a craft village is hidden (`REQ_17`),  
   **When** the user opens Profile `'Đã lưu'`,  
   **Then** `GET /api/v1/bookmarks` filters it out gracefully and returns accurate counts without crashing.

6. **AC-06 (4 UI States):**  
   **Given** the Profile `'Đã lưu'` tab,  
   **When** loading, empty, populated, or failing,  
   **Then** it renders `Loading` skeleton, `Empty` CTA, `Loaded` list, or `Error` retry state respectively.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-BM-01` | `Member` bookmarks a `PUBLISHED` post | `200 OK`, `is_bookmarked: true`, visible in Profile `'Đã lưu' -> 'Bài viết'` |
| `TC-BM-02` | `Artisan` clicks `'Lưu làng nghề'` on Craft Village Detail | `200 OK`, `is_bookmarked: true`, visible in Profile `'Đã lưu' -> 'Làng nghề'` |
| `TC-BM-03` | User unbookmarks an item inside `'Đã lưu'` | Item disappears immediately, badge count decrements, persists on reload |
| `TC-BM-04` | `Guest` clicks Bookmark on Post or Village | Login prompt shown, 0 mutation requests |
| `TC-BM-05` | Direct `POST /bookmarks/toggle` without Bearer token | `401 UNAUTHORIZED` |
| `TC-BM-06` | Bookmark a `PENDING` or `HIDDEN` post | `404 NOT_FOUND` |
| `TC-BM-07` | Bookmarked post is later hidden by Admin (`REQ_19`) | Excluded cleanly from `GET /bookmarks` |
