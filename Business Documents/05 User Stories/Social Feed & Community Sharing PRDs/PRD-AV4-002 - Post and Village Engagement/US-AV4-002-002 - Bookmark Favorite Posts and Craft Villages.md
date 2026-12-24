# US-AV4-002-002 — Bookmark Favorite Posts and Craft Villages

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-002-002` |
| **Parent PRD** | [PRD-AV4-002 - Post and Village Engagement](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) |
| **REQ / Jira** | `REQ_12` / `AV-19` (Connected with `REQ_03` Profile `'Đã lưu'` tab & `REQ_07` `'Lưu làng nghề'` button — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` *(Can bookmark & view Profile `'Đã lưu'`)*; `Guest` *(Prompted to log in)* |
| **Owner** | NT |
| **Dependencies** | `REQ_03` / `AV-10` (Personal Profile `'Đã lưu'` Tab), `REQ_07` / `AV-14` (Craft Village Detail), `REQ_08` / `AV-15` (Social Feed & Post Detail), `REQ_02` / `AV-9` (User Login) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** bookmark favorite community posts and craft villages and view them in the **`'Đã lưu'`** (*Saved*) tab of my Personal Profile,  
> **So that** I can organize destinations and experience stories to revisit later when planning my craft village trip.

---

## 2. Preconditions & Entry Points

- **Bookmark Trigger Points:**
  1. **Social Feed Post Card (`REQ_08`):** **Lưu (Bookmark)** button in the 3-button Action Bar.
  2. **Post Detail Page (`REQ_08` / `REQ_11`):** **Lưu (Bookmark)** button in the 3-button Action Bar.
  3. **Craft Village Detail Page (`REQ_07`):** **`'Lưu làng nghề'`** action button alongside `'Lập lịch trình với AI'`.
- **Viewing Saved Collection:**
  - **Personal Profile (`REQ_03`) → Tab `'Đã lưu'`** (*Saved*, displayed alongside `'Bài viết của tôi'`).
- **Target Precondition:** Target Post or Craft Village is publicly published (`PUBLISHED`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Dual-Target Bookmarking | Users can bookmark **both** `PUBLISHED` community **Posts** (`Bài viết`) and `PUBLISHED` **Craft Villages** (`Làng nghề`). |
| **BR-02** | Unique Toggle Per Item | Clicking Bookmark toggles saved status between **Saved** and **Unsaved**. Each user can save a specific post or craft village at most once (no duplicate entries in `'Đã lưu'`). |
| **BR-03** | Profile `'Đã lưu'` Organization (`REQ_03`) | All bookmarked items appear in the user's Profile **`'Đã lưu'`** tab, split cleanly into two sub-tabs: **`Bài viết (N)`** (*Posts*) and **`Làng nghề (M)`** (*Craft Villages*), sorted by most recently saved first with pagination/load more. |
| **BR-04** | Quick Unbookmark Inside `'Đã lưu'` | Users can remove a saved post or craft village directly from the `'Đã lưu'` tab; the item immediately disappears from the list and the tab count decrements by `1`. |
| **BR-05** | Guest Login Prompt | Unauthenticated **Guests** clicking **Lưu (Bookmark)** on a post or **`'Lưu làng nghề'`** on a craft village are immediately prompted to log in (`REQ_02`) and returned to the same screen afterward; nothing is saved while unauthenticated. |
| **BR-06** | Hidden / Removed Item Resilience | If a previously bookmarked post is later hidden (`REQ_10` / `REQ_19`) or deleted, or a craft village is hidden by Admin (`REQ_17`), the `'Đã lưu'` tab gracefully excludes it and displays accurate remaining counts without errors or broken cards. |
| **BR-07** | Immediate Feedback & Cross-Screen Sync | Clicking Bookmark updates the icon immediately (`outline` ↔ `filled`), displays a brief toast (`"Đã lưu vào mục Đã lưu"` / `"Đã bỏ lưu"`), and keeps Feed, Post Detail, Craft Village Detail, and Profile `'Đã lưu'` in sync. On save failure, the icon reverts and shows an error toast. |

---

## 4. User Flows

### 4.1. Happy Path — Bookmark a Post & View in Profile `'Đã lưu'`
1. Logged-in `Member` or `Artisan` sees a `PUBLISHED` post (unsaved state) on Social Feed or Post Detail.
2. User clicks **Lưu (Bookmark)**.
3. The Bookmark icon immediately switches to filled Jade Green (`#17634B`) and a toast confirms `"Đã lưu vào mục Đã lưu"`.
4. User opens **Hồ sơ cá nhân (`REQ_03`) → Tab `'Đã lưu'` → Sub-tab `'Bài viết'`**.
5. The newly saved post appears at the top of the list. Clicking it opens the full Post Detail page.

### 4.2. Happy Path — Bookmark a Craft Village (`REQ_07`)
1. Logged-in user opens Craft Village Detail (e.g., *Làng gốm Thanh Hà*, `REQ_07`).
2. User clicks **`'Lưu làng nghề'`**.
3. The button immediately updates to **`'Đã lưu làng nghề'`** (filled state) with toast confirmation.
4. User opens **Hồ sơ cá nhân → Tab `'Đã lưu'` → Sub-tab `'Làng nghề'`**; *Làng gốm Thanh Hà* appears at the top showing region, province, opening hours, estimated cost, and verified badge (if any). Clicking it opens the Craft Village Detail page.

### 4.3. Alternate Flow — Unbookmark Directly from `'Đã lưu'`
1. User is viewing **Profile → `'Đã lưu'`** (`Bài viết` or `Làng nghề`).
2. User taps the filled Bookmark icon on a saved item.
3. The card disappears immediately from the list, the sub-tab badge count decreases by `1`, and a toast confirms `"Đã bỏ lưu"`. If the sub-tab becomes empty, the Empty state displays with an exploration button.

### 4.4. Alternate Flow — Guest Clicks Bookmark
1. Unauthenticated `Guest` clicks **Lưu** on a post or **`'Lưu làng nghề'`** on a craft village.
2. A **Login Prompt** appears (`"Vui lòng đăng nhập để lưu nội dung yêu thích."` + `'Đăng nhập'` button leading to `REQ_02` Login and returning afterward).

### 4.5. Error & Edge Flows
- **Unpublished / Hidden Target:** Icon reverts and toast informs `"Nội dung không còn khả dụng để lưu."`.
- **Session Expired / Locked Account:** Icon reverts and prompts re-login or notifies account lock.
- **Failed Loading `'Đã lưu'` Tab:** Displays the Error state with a functional `'Thử lại'` (*Retry*) button.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

### 5.1. Bookmark Controls
- **Post Action Bar:** Outline bookmark (`#5C6660`, `'Lưu'`) vs filled bookmark (`#17634B`, `'Đã lưu'`).
- **Craft Village Detail (`REQ_07`):** Pill button `'Lưu làng nghề'` vs active filled `'Đã lưu'`.

### 5.2. Profile `'Đã lưu'` Tab (`REQ_03`)
- **Surface:** Warm `#FFFDF5` cards on `#FAF6E9` Dó paper canvas with `1px #E6DEC5` border.
- **Sub-tab Switcher:**
  - `Bài viết (N)` — Active pill in `#17634B` with `#FFFDF5` text.
  - `Làng nghề (M)` — Inactive pill in `#FFFDF5` with `#183F32` text.
- **4 Required UI States:**
  - **Loading:** Parchment (`#F3EBD3`) skeleton cards.
  - **Loaded:** List of saved Posts or Craft Villages sorted newest saved first, each with a quick-unbookmark control.
  - **Empty:**
    - `Bài viết` empty: `"Bạn chưa lưu bài viết nào"` + CTA `'Khám phá bảng tin'` (`REQ_08`).
    - `Làng nghề` empty: `"Bạn chưa lưu làng nghề nào"` + CTA `'Khám phá bản đồ làng nghề'` (`REQ_06`).
  - **Error:** Clear error message + `'Thử lại'` retry button.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Bookmark Post → Profile `'Đã lưu'`):**  
   **Given** a logged-in `Member` or `Artisan` viewing a `PUBLISHED` post,  
   **When** they click **Lưu (Bookmark)**,  
   **Then** the icon highlights as saved, a confirmation toast displays, and the post appears at the top of Profile **`'Đã lưu' → 'Bài viết'`**.

2. **AC-02 (Bookmark Craft Village → Profile `'Đã lưu'`):**  
   **Given** a logged-in user viewing a `PUBLISHED` Craft Village Detail page (`REQ_07`),  
   **When** they click **`'Lưu làng nghề'`**,  
   **Then** the saved state persists and the craft village appears at the top of Profile **`'Đã lưu' → 'Làng nghề'`**.

3. **AC-03 (Unbookmark Syncs Across Screens):**  
   **Given** a user unbookmarks a saved post or craft village from either the Detail screen or Profile `'Đã lưu'`,  
   **When** the action completes,  
   **Then** the item is removed from `'Đã lưu'`, the tab count updates, and the Bookmark icon returns to outline on Feed / Detail screens.

4. **AC-04 (Guest Login Prompt):**  
   **Given** an unauthenticated `Guest` clicks **Lưu** or **`'Lưu làng nghề'`**,  
   **When** the click occurs,  
   **Then** the system prompts the Guest to log in and does not save the item.

5. **AC-05 (Hidden Post / Village Resilience):**  
   **Given** a previously saved post later becomes `HIDDEN` (`REQ_10` / `REQ_19`) or a saved craft village is hidden (`REQ_17`),  
   **When** the user opens Profile `'Đã lưu'`,  
   **Then** the unavailable item is cleanly excluded and the remaining list and counts render without error.

6. **AC-06 (4 UI States):**  
   **Given** the Profile `'Đã lưu'` tab,  
   **When** loading, empty, populated, or experiencing a loading error,  
   **Then** it displays `Loading` skeletons, `Empty` state with exploration CTA, `Loaded` list, or `Error` state with `'Thử lại'` button, respectively.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-BM-01` | `Member` bookmarks a `PUBLISHED` post | Icon fills, toast confirms, post appears in Profile `'Đã lưu' → 'Bài viết'`, persists on reload |
| `TC-BM-02` | `Artisan` clicks `'Lưu làng nghề'` on Craft Village Detail | Button updates to saved, village appears in Profile `'Đã lưu' → 'Làng nghề'` |
| `TC-BM-03` | User unbookmarks an item inside Profile `'Đã lưu'` | Item disappears immediately, sub-tab count decrements, does not return after reload |
| `TC-BM-04` | `Guest` clicks Bookmark on a Post or Craft Village | Login prompt appears; nothing is bookmarked |
| `TC-BM-05` | Bookmarked post is later hidden by Admin (`REQ_19`) | Excluded cleanly from `'Đã lưu'` without crashing or leaving broken cards |
| `TC-BM-06` | User has 0 saved posts or 0 saved villages | Friendly Empty state displays with working CTA to Social Feed / Map |
| `TC-BM-07` | Simulate connection failure while bookmarking | Icon reverts cleanly and displays error toast |
