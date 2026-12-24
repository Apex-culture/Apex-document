# US-AV4-002-001 — Toggle Like on Posts

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-002-001` |
| **Parent PRD** | [PRD-AV4-002 - Post and Village Engagement](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) |
| **REQ / Jira** | `REQ_12` / `AV-19` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` *(Can like/unlike)*; `Guest` *(Prompted to log in)* |
| **Owner** | NT |
| **Dependencies** | `REQ_08` / `AV-15` (Social Feed & Post Detail), `REQ_09`–`REQ_10` / `AV-16`–`AV-17` (Community Posts), `REQ_02` / `AV-9` (User Login) |

---

## 1. User Story

> **As a** user (`Member` or `Artisan`) browsing the Social Feed or reading a Post Detail page,  
> **I want to** like and unlike community posts with immediate visual feedback and saved counts,  
> **So that** I can appreciate helpful craft village stories and help popular experiences stand out on the feed.

---

## 2. Preconditions & Entry Points

- **Entry Points:**
  1. **Social Feed Post Card (`REQ_08`):** Displays the 3-button interaction bar (**Thích / Like**, **Lưu / Bookmark**, **Chia sẻ / Share**).
  2. **Post Detail Page (`REQ_08` / `REQ_11`):** Displays the same 3-button interaction bar.
- **Target Precondition:** Target post is publicly published (`PUBLISHED`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | 3-Action Bar Standard | Every `PUBLISHED` post (on both Social Feed and Post Detail) MUST display 3 interaction buttons: **Thích (Like)** with its live count, **Lưu (Bookmark)**, and **Chia sẻ (Share)**. |
| **BR-02** | One Like Per User Per Post | Active logged-in users (`Member`, `Artisan`, `Admin`) clicking **Thích** toggle between **Liked** and **Unliked**. Each user can like a given post at most once. |
| **BR-03** | Immediate Feedback & Accurate Count | Clicking **Thích** immediately flips the heart icon and updates the displayed like count (`+1` or `-1`) while saving the update immediately. The like count MUST never become negative and feeds into the **`Nổi bật nhất`** (*Most Popular*) feed ranking (`REQ_08`). |
| **BR-04** | Guest Login Prompt | Unauthenticated **Guests** clicking **Thích (Like)** MUST NOT change the like count; instead, the system immediately prompts them to log in (`REQ_02`) and returns them to the same screen after sign-in. |
| **BR-05** | Unpublished / Hidden Post Guard | Posts that are `DRAFT`, `PENDING`, `REJECTED`, or `HIDDEN` cannot be liked publicly. |
| **BR-06** | Rapid-Tap & Error Resilience | Rapid repeated clicks on **Thích** MUST NOT cause duplicate likes or mismatched counts. If saving fails (e.g., network loss or locked account), the heart icon and count automatically revert to their previous state and display a clear error message. |
| **BR-07** | Cross-Screen Consistency | Liking or unliking a post on the Post Detail page immediately reflects on the corresponding Post Card when returning to the Social Feed (`REQ_08`) or Profile `'Đã lưu'` (`REQ_03`), without requiring a manual refresh. |
| **BR-08** | Count Display Format | Display exact numbers up to `999` (`0`, `14`, `256`) and compact format from `1,000` upward (`1.2K`, `10.5K`). |

---

## 4. User Flows

### 4.1. Happy Path — Logged-in User Likes & Unlikes a Post
1. Logged-in `Member` or `Artisan` views a `PUBLISHED` post currently showing an outline heart and count `14`.
2. User clicks **Thích** (`Like`).
3. The heart immediately turns filled red and the count updates to `15`, persisted immediately by the system.
4. Both the Social Feed card and Post Detail stay synchronized at `15` (Liked).
5. User clicks **Thích** a second time -> the heart returns to outline and the count updates back to `14`.

### 4.2. Alternate Flow — Guest Clicks Like
1. Unauthenticated `Guest` sees a post with count `14` and clicks **Thích**.
2. A **Login Prompt** appears:
   - Title: `"Đăng nhập để tiếp tục"`
   - Message: `"Vui lòng đăng nhập để thả tim bài viết và tương tác cùng cộng đồng làng nghề."`
   - Actions: `'Để sau'` (*Later*) and `'Đăng nhập'` (*Log in* -> navigates to Login `REQ_02` and returns to current post afterward).
3. The heart icon and count (`14`) remain unchanged.

### 4.3. Error & Edge Flows
- **Connection / System Failure:** The heart icon and count revert automatically to their previous state and an error toast informs `"Không thể cập nhật lượt thích. Vui lòng thử lại."`.
- **Session Expired:** UI reverts and prompts the user to log in again.
- **Locked Account (`REQ_16`):** UI reverts and displays `"Tài khoản của bạn hiện đang bị khóa."`.
- **Post No Longer Available:** UI reverts and informs `"Bài viết không còn khả dụng."`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Action Bar:** Horizontal 3-button bar separated by a subtle hairline divider (`#E6DEC5`), with comfortable tap targets for each action.
- **Like Button Visual States:**
  - **Unliked:** Outline heart (`#5C6660`) + count (`#5C6660`).
  - **Liked:** Filled heart (`#C0392B`) + bold count (`#C0392B`).

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (3 Action Buttons Displayed):**  
   **Given** any `PUBLISHED` post displayed on Social Feed or Post Detail,  
   **When** the post renders,  
   **Then** it displays the 3 action buttons: **Thích (Like)** with count, **Lưu (Bookmark)**, and **Chia sẻ (Share)**.

2. **AC-02 (Like Post & Persist):**  
   **Given** a logged-in `Member` or `Artisan` viewing a post they have not liked (`likes = 10`),  
   **When** they click **Thích**,  
   **Then** the heart immediately turns filled, the count increases to `11`, and the liked state and count persist after reloading the page.

3. **AC-03 (Unlike Post):**  
   **Given** a logged-in user viewing a post they previously liked (`likes = 11`),  
   **When** they click **Thích** again,  
   **Then** the heart returns to outline, the count decreases to `10`, and the unliked state persists after reload.

4. **AC-04 (Guest Login Prompt):**  
   **Given** an unauthenticated `Guest` viewing a post,  
   **When** they click **Thích**,  
   **Then** the system prompts them to log in and the like count remains unchanged.

5. **AC-05 (Cross-Screen Sync):**  
   **Given** a user likes a post on the Post Detail page,  
   **When** they navigate back to the Social Feed,  
   **Then** the same post card immediately reflects the updated liked state and count.

6. **AC-06 (Error Rollback):**  
   **Given** saving a Like toggle fails due to a connection error,  
   **When** the failure occurs,  
   **Then** the heart icon and count roll back to their previous state and an error toast is shown.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-LIKE-01` | `Member` clicks Like on a `PUBLISHED` post | Heart fills, count increments by `1`, persists after reload |
| `TC-LIKE-02` | `Artisan` clicks Like again on a liked post | Heart reverts to outline, count decrements by `1`, never drops below `0` |
| `TC-LIKE-03` | `Guest` clicks Like on Social Feed or Post Detail | Login prompt opens; count stays unchanged |
| `TC-LIKE-04` | Like a post on Post Detail and return to Social Feed | Feed card immediately shows updated heart state and count |
| `TC-LIKE-05` | Rapidly click Like multiple times | Final state and count remain accurate without duplicate counting |
| `TC-LIKE-06` | Simulate network failure when clicking Like | Heart icon and count roll back cleanly; error toast displays |
| `TC-LIKE-07` | Attempt to like a post that became `HIDDEN` | Action is rejected; UI reverts and notifies post is unavailable |
