# US-AV4-001-001 — View Comments List and Post a New Comment

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-001-001` |
| **Parent PRD** | [PRD-AV4-001 - Post Comments and Discussion](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) |
| **REQ / Jira** | `REQ_11` / `AV-18` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Guest` (Read-only), `Member`, `Artisan` (`Nghệ nhân xác thực`), `Admin` |
| **Owner** | NT |
| **Dependencies** | `REQ_08` / `AV-15` (Post Detail Page), `REQ_09`–`REQ_10` / `AV-16`–`AV-17` (Community Posts), `REQ_02` / `AV-9` (User Login) |

---

## 1. User Story

> **As a** user (`Guest`, `Member`, `Artisan`, or `Admin`),  
> **I want to** view the comments section at the bottom of a post detail page and (when logged in) submit a new comment,  
> **So that** I can read community experiences, ask practical craft village travel tips, or contribute factual feedback.

---

## 2. Preconditions & Entry Points

- **Entry Point:** User navigates to a **Post Detail Page** from the Social Feed (`REQ_08`), Craft Village Detail (`REQ_07`), Personal Profile (`'Đã lưu'` / `'Bài viết của tôi'`), or a shared link (`REQ_12`).
- **Post Precondition:** The target post is publicly published (`PUBLISHED`).
- **User Context:**
  - **Guest:** Not logged in; has read-only access to comments.
  - **Logged-in User:** Active account (`Member`, `Artisan`, or `Admin`) with full permission to read and submit comments.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Comments Section Layout | At the bottom of the Post Detail page, display the **Comments Section** (`Bình luận`) containing: (1) **Total active comment count** (`Bình luận (N)`), (2) **New comment input box + `'Gửi'` button** (for logged-in users) OR **`'Đăng nhập để bình luận'`** prompt (for Guests), and (3) **List of active comments**. |
| **BR-02** | Visibility Scope | Only active (non-deleted) comments belonging to a `PUBLISHED` post are displayed and counted. Unpublished (`DRAFT`, `PENDING`, `REJECTED`) or hidden (`HIDDEN`) posts do not allow public viewing or commenting. |
| **BR-03** | Ordering & Load More | Comments are ordered from **newest to oldest** so a newly posted comment appears immediately at the top. Comments load in batches of 20 items with a **`'Xem thêm bình luận'`** (*Load more comments*) action when more comments exist. |
| **BR-04** | Verified Artisan Recognition | If the comment author is an approved Artisan (`Nghệ nhân xác thực`, per `REQ_01` & `REQ_16`), display the **`'Nghệ nhân xác thực'`** badge next to their name so readers can easily recognize authentic advice from craft village representatives. |
| **BR-05** | Comment Content Validation | Comment text is trimmed of leading/trailing spaces before submission. Valid content MUST be non-empty and within the **500-character limit** (`1–500` characters). Whitespace-only or over-limit text cannot be submitted. |
| **BR-06** | Immediate Display & Count Sync | After a valid comment is submitted, the system saves it and displays it immediately at the top of the list, increases the total comment count by `1` (synced across both Post Detail and Social Feed), and clears the input box. |
| **BR-07** | Guest Read-Only Policy | Guests can read and load more comments, MUST NOT see Edit/Delete/Report buttons, and see a **`'Đăng nhập để bình luận'`** (*"Log in to comment"*) prompt instead of an active input box. Clicking the prompt guides the Guest to Login (`REQ_02`) and returns them to the same post afterward. |
| **BR-08** | Privacy & Safe Content | Only public author information (display name, avatar, verified Artisan badge) is shown — private account details (email, phone number, business license) are never exposed. Comment text is displayed strictly as plain text. |
| **BR-09** | Account Status & Spam Prevention | Accounts locked by Admin (`REQ_16`) cannot submit comments. Rapid duplicate submissions while a comment is being sent are prevented, and excessive rapid commenting is blocked to prevent community spam. |

---

## 4. User Flows

### 4.1. Happy Path — Logged-in User Reads & Submits a Comment
1. Logged-in `Member` or `Artisan` opens a `PUBLISHED` Post Detail page and scrolls to the bottom Comments section.
2. The section displays the total comment count `Bình luận (N)`, the active input box (placeholder: `"Hỏi thêm kinh nghiệm đi trải nghiệm hoặc góp ý thông tin..."`), a live character counter (`0/500`), a disabled `'Gửi'` button, and the existing comments list.
3. User types `"Cho mình hỏi làng gốm Thanh Hà cuối tuần có workshop tự nặn gốm không ạ?"` (`72/500`). The `'Gửi'` button becomes enabled.
4. User clicks `'Gửi'`. The button briefly shows a submitting state to prevent duplicate clicks.
5. The system saves the comment, immediately displays it at the top of the comments list, updates the header to `Bình luận (N+1)`, clears the input box, and resets the counter to `0/500`.

### 4.2. Alternate Flow — Guest Views Comments
1. Unauthenticated `Guest` opens a `PUBLISHED` Post Detail page and scrolls to the Comments section.
2. The section displays the total comment count `Bình luận (N)` and the read-only list of comments (with no Edit, Delete, or Report controls).
3. In place of the comment input box, the system displays a prompt banner: **`"Đăng nhập để bình luận"`** with a `'Đăng nhập'` button.
4. Guest clicks `'Đăng nhập'`, completes sign-in (`REQ_02`), and returns directly to the Post Detail page with the comment input box unlocked.

### 4.3. Alternate Flow — Load More Comments
1. User views a post that has more than 20 comments.
2. User clicks **`'Xem thêm bình luận'`** at the bottom of the comments list.
3. The next batch of older comments appends smoothly to the list until all comments are shown.

### 4.4. Error & Edge Flows
- **Empty / Whitespace / Over 500 Characters:** `'Gửi'` stays disabled; when exceeding 500 characters, the character counter highlights in red with a clear limit message.
- **Session Expired:** User is informed that their session expired and prompted to sign in again without losing their drafted comment text if possible.
- **Locked Account:** System blocks submission and informs `"Tài khoản của bạn hiện đang bị khóa."`.
- **Post No Longer Available (Hidden/Deleted):** System prevents commenting and informs `"Bài viết không còn khả dụng."`.
- **Connection / System Error:** Typed comment text is **preserved** in the input box, `'Gửi'` re-enables, and an error message `"Không thể gửi bình luận. Vui lòng thử lại."` is displayed.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Section Container:** Warm card surface (`#FFFDF5`) on Dó paper canvas (`#FAF6E9`), thin border (`#E6DEC5`), rounded corners.
- **Section Heading:** `Bình luận (N)` in heritage serif style (`#183F32`).
- **Comment Item Layout:**
  - Author avatar + display name + optional **`Nghệ nhân xác thực`** gold badge (`#F6EBC9` / `#183F32`) + relative timestamp (`Vừa xong`, `2 giờ trước`) + optional `· Đã chỉnh sửa` indicator.
  - Plain-text comment body preserving line breaks.
  - Contextual actions:
    - Own comment: `'Chỉnh sửa'` (*Edit*) and `'Xóa'` (*Delete*).
    - Other user's comment (logged-in): `'Báo cáo vi phạm'` (*Report*).
    - Guest: No action buttons.
- **4 Required UI States:**
  - **Loading:** Skeleton comment rows while comments are loading.
  - **Loaded:** Total count + input box (or Guest login prompt) + comments list + optional `'Xem thêm bình luận'`.
  - **Empty:** Header displays `Bình luận (0)` with friendly guidance: `"Chưa có bình luận nào. Hãy là người đầu tiên đặt câu hỏi hoặc chia sẻ kinh nghiệm!"`.
  - **Error:** Clear error alert with a `'Thử lại'` (*Retry*) button.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Comments Section Composition):**  
   **Given** a `PUBLISHED` post with 5 active comments,  
   **When** any user navigates to the bottom of the Post Detail page,  
   **Then** the Comments section displays total count `5`, the list of 5 comments ordered newest first (with `'Nghệ nhân xác thực'` badges on verified Artisan authors), and either the comment input box (logged-in) or `'Đăng nhập để bình luận'` prompt (Guest).

2. **AC-02 (Create Comment — Happy Path):**  
   **Given** a logged-in `Member` or `Artisan` on a `PUBLISHED` Post Detail page,  
   **When** the user enters valid non-empty text (within 500 characters) and clicks `'Gửi'`,  
   **Then** the system saves the comment, increases total comment count by `1`, immediately displays the new comment at the top of the list, and clears the input box.

3. **AC-03 (Validation — Empty / Whitespace / Character Limit):**  
   **Given** a logged-in user typing in the comment input box,  
   **When** the input contains only whitespace or exceeds 500 characters,  
   **Then** the `'Gửi'` button remains disabled and the system prevents submission with clear character limit feedback.

4. **AC-04 (Guest Read-Only & Login Prompt):**  
   **Given** an unauthenticated `Guest` viewing a `PUBLISHED` Post Detail page,  
   **When** the Comments section renders,  
   **Then** the Guest can read and load more comments, sees `'Đăng nhập để bình luận'` instead of the input box, sees no Edit/Delete/Report actions, and clicking the prompt navigates to Login and returns to the post after sign-in.

5. **AC-05 (Unpublished / Hidden Post Protection):**  
   **Given** a post that is `DRAFT`, `PENDING`, `REJECTED`, or `HIDDEN`,  
   **When** a user attempts to view or submit comments on it,  
   **Then** the system blocks the action and notifies that the post is unavailable.

6. **AC-06 (Empty & Error States):**  
   **Given** a `PUBLISHED` post with `0` comments (or a temporary loading error),  
   **When** the Comments section loads,  
   **Then** it shows the friendly Empty state (count `0`) or the Error state with a working `'Thử lại'` button, respectively.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-CMT-01` | `Member` submits a valid Vietnamese comment | Comment is saved, count increases by `1`, comment appears immediately at top, persists after reload |
| `TC-CMT-02` | Verified `Artisan` submits a travel tip comment | Comment appears with the `'Nghệ nhân xác thực'` badge next to the author's name |
| `TC-CMT-03` | User enters whitespace-only or 501-character text | `'Gửi'` stays disabled, counter warns over limit, submission is blocked |
| `TC-CMT-04` | `Guest` views comments on Post Detail | Reads comments and can load more; sees `'Đăng nhập để bình luận'`; no Edit/Delete/Report buttons |
| `TC-CMT-05` | `Guest` clicks `'Đăng nhập để bình luận'` and signs in | Returns directly to the same Post Detail page with active comment composer |
| `TC-CMT-06` | User double-clicks `'Gửi'` rapidly | Only 1 comment is created (no duplicate comments) |
| `TC-CMT-07` | Connection fails while submitting a comment | Error toast displays; user's typed text remains intact in the input box |
| `TC-CMT-08` | Locked user account tries to submit a comment | Submission is blocked with account-locked notice |
