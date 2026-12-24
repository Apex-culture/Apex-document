# US-AV4-002-003 — Share Post and Craft Village Links

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-002-003` |
| **Parent PRD** | [PRD-AV4-002 - Post and Village Engagement](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) |
| **REQ / Jira** | `REQ_12` / `AV-19` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Open, no login required) |
| **Owner** | NT |
| **Dependencies** | `REQ_08` / `AV-15` (Social Feed & Post Detail), `REQ_07` / `AV-14` (Craft Village Detail) |

---

## 1. User Story

> **As a** user (`Guest`, `Member`, `Artisan`, or `Admin`),  
> **I want to** click Share on a post or craft village to copy its direct link and see a **`'Đã sao chép liên kết'`** (*"Link copied"*) toast notification,  
> **So that** I can quickly share craft village stories and destinations with friends to explore together.

---

## 2. Preconditions & Entry Points

- **Entry Points:**
  1. **Social Feed Post Card (`REQ_08`):** **Chia sẻ (Share)** button in the 3-button Action Bar.
  2. **Post Detail Page (`REQ_08` / `REQ_11`):** **Chia sẻ (Share)** button in the 3-button Action Bar.
  3. **Craft Village Detail Page (`REQ_07`):** **Chia sẻ (Share)** button.
- **Target Precondition:** Target Post or Craft Village is publicly published (`PUBLISHED`).
- **User Context:** Available to **both Guests and Logged-in users** without requiring sign-in.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Open to All Users (No Login Needed) | Clicking **Chia sẻ (Share)** MUST work identically for `Guest`, `Member`, `Artisan`, and `Admin` without prompting for login (per `REQ_12` AC #3 & #4 — only Like and Bookmark prompt Guests to log in). |
| **BR-02** | Direct Shareable Link | Sharing generates a clean, valid public link pointing directly to that specific Post Detail (`REQ_08`) or Craft Village Detail (`REQ_07`) page so any recipient can open it immediately. |
| **BR-03** | Copy Link + Toast Notification | Clicking **Chia sẻ** copies the link to the user's device clipboard and immediately displays a non-blocking toast notification: **`"Đã sao chép liên kết"`** (*English: `"Link copied"`*) that stays visible for ~2.5–3 seconds and then dismisses automatically. |
| **BR-04** | Non-Published Content Guard | Posts in `DRAFT`, `PENDING`, `REJECTED`, or `HIDDEN` status (such as in the author's `'Bài viết của tôi'` management screen `REQ_10`) MUST NOT allow public link sharing (Share button is hidden or disabled). |
| **BR-05** | Privacy-Safe Links | Shared links MUST NEVER contain any personal information, account identifiers, email addresses, or login session data of the person who shared the link (Decree 13/2023/ND-CP). |
| **BR-06** | Clipboard Permission Fallback | If the user's device or browser blocks automatic clipboard copying, the system gracefully shows a compact popup containing the selectable link so the user can copy it manually without any error or crash. |
| **BR-07** | Rapid Click Toast Deduplication | Clicking **Chia sẻ** multiple times rapidly refreshes the active `"Đã sao chép liên kết"` toast instead of stacking multiple duplicate notifications on screen. |

---

## 4. User Flows

### 4.1. Happy Path — Copy Link on Post or Craft Village
1. User (`Guest`, `Member`, `Artisan`, or `Admin`) clicks **Chia sẻ (Share)** on a `PUBLISHED` Post Card, Post Detail, or Craft Village Detail page.
2. The system copies the direct public link to the user's clipboard.
3. A non-blocking toast appears: **`"Đã sao chép liên kết"`** (*"Link copied"*) with a checkmark icon, then auto-dismisses after ~2.5 seconds.
4. User pastes the link into Zalo, Messenger, or a browser; any friend opening the link lands directly on that exact Post Detail or Craft Village Detail page.

### 4.2. Alternate Flow — Clipboard Blocked on Device/Browser
1. User clicks **Chia sẻ** on a browser/device that restricts automatic clipboard access.
2. Instead of failing silently or crashing, a compact **Copy Link Popup** appears displaying the pre-selected link with instructions `"Chạm để chọn và sao chép liên kết"`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Share Button:** Outline share icon (`#5C6660`, active `#17634B`) + label `'Chia sẻ'` (`Share`), comfortable tap target.
- **`"Đã sao chép liên kết"` Toast:**
  - Floating pill banner in deep heritage green (`#183F32`) with warm cream text (`#FFFDF5`) and antique gold checkmark icon (`#D6B85A`), high contrast (`>= 4.5:1`).
  - Positioned cleanly so it never covers navigation controls or blocks scrolling.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Copy Post Link + Toast — Logged-in User):**  
   **Given** a logged-in `Member` or `Artisan` viewing a `PUBLISHED` post (on Feed or Post Detail),  
   **When** they click **Chia sẻ (Share)**,  
   **Then** the post's public link is copied to the clipboard and the **`"Đã sao chép liên kết"`** (*"Link copied"*) toast displays and auto-dismisses.

2. **AC-02 (Copy Craft Village Link + Toast):**  
   **Given** a user viewing a `PUBLISHED` Craft Village Detail page (`REQ_07`),  
   **When** they click **Chia sẻ (Share)**,  
   **Then** the craft village's public link is copied to the clipboard and the `"Đã sao chép liên kết"` toast displays.

3. **AC-03 (Guest Can Share Without Login):**  
   **Given** an unauthenticated `Guest` viewing a `PUBLISHED` post or craft village,  
   **When** they click **Chia sẻ (Share)**,  
   **Then** the link is copied and the `"Đã sao chép liên kết"` toast displays **without** prompting the Guest to log in.

4. **AC-04 (Copied Link Opens Exact Destination):**  
   **Given** a link copied via **Chia sẻ**,  
   **When** another user (Guest or logged-in) opens that link,  
   **Then** they land directly on the exact corresponding Post Detail or Craft Village Detail page.

5. **AC-05 (Clean Privacy-Safe Link):**  
   **Given** any link copied by a logged-in user,  
   **When** inspecting the pasted link,  
   **Then** it contains no personal account info or session data.

6. **AC-06 (Clipboard Restriction Fallback):**  
   **Given** automatic clipboard access is denied by the browser/device,  
   **When** the user clicks **Chia sẻ**,  
   **Then** a fallback popup displays the selectable link without any unhandled error.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-SHR-01` | `Member` clicks Share on a Social Feed Post Card | Post link copied to clipboard + `"Đã sao chép liên kết"` toast appears |
| `TC-SHR-02` | `Guest` clicks Share on a Post Detail page | Link copied + toast appears; NO login prompt shown |
| `TC-SHR-03` | `Guest` clicks Share on a Craft Village Detail page | Craft village link copied + toast appears; link opens exact village page |
| `TC-SHR-04` | Rapidly click Share 3 times within 1 second | Single toast refreshes cleanly without stacking multiple banners |
| `TC-SHR-05` | View a `DRAFT`, `PENDING`, or `HIDDEN` post in `'Bài viết của tôi'` | Share button is hidden or disabled |
| `TC-SHR-06` | Browser blocks clipboard permission | Fallback popup opens with selectable link and no crash |
