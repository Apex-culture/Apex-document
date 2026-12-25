# US-AV2-001-001 — View Personal Profile and Tabs

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-001-001` |
| **Parent PRD** | [PRD-AV2-001 - Personal Profile Management](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management.md) |
| **REQ / Jira** | `REQ_03` / `AV-10` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `REQ_02` (JWT Auth), `REQ_09`–`REQ_10` (`"My Posts"`), `REQ_12` / `AV-19` (`"Saved"` Bookmarks), `REQ_16` (Artisan Verification) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** access my `"Personal Profile"` page from the top-right corner to view my avatar, name, bio, verification badge, and switch between `"My Posts"` and `"Saved"`,  
> **So that** I can review my public identity, authored posts, and saved craft villages in one place.

---

## 2. Preconditions & Entry Points

- User is authenticated (`MEMBER` or `ARTISAN`, or `ADMIN`) with `users.status === 'ACTIVE'`.
- Entry points:
  1. Top-right corner **Profile icon / Avatar** (`"Hồ sơ cá nhân"` / `"Personal Profile"`).
  2. Mobile Bottom Tab Bar **`"Cá nhân"`** (`Profile`) tab.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Top-Right Entry | Authenticated users access `"Personal Profile"` from the top-right corner icon (or Mobile Profile tab). |
| **BR-02** | Basic Info Projection | Display `Avatar` (fallback initials if `avatar_url` is null), `Display Name` (`full_name`), `Short Bio` (`bio`), and **`"Verified Artisan"`** (*Nghệ nhân xác thực*) badge ONLY when `is_verified_artisan === true`. |
| **BR-03** | Two Profile Tabs | Profile MUST render 2 tabs: **`"My Posts"`** (*Bài viết của tôi*) and **`"Saved"`** (*Đã lưu*). |
| **BR-04** | Post Status Visibility | `"My Posts"` displays the author's own posts across `Published`, `Pending`, `Draft`, and `Hidden` (showing Admin violation reason if hidden, per `REQ_10`). |
| **BR-05** | Saved Sync | `"Saved"` displays bookmarked craft villages and posts synced with `REQ_12` (`AV-19`); unbookmarking removes the item immediately from `"Saved"`. |
| **BR-06** | Privacy (Decree 13/2023/ND-CP) | Profile view MUST NEVER expose `password_hash` or private business registration documents (`REQ_01`) publicly. |

---

## 4. User Flows

### 4.1. Happy Path — View Profile Info & `"My Posts"` Tab
1. Logged-in user taps the **Profile icon** in the top-right corner.
2. App opens `"Personal Profile"` in `Loading` state and fetches current user info (`Avatar`, `Name`, `Bio`, `is_verified_artisan`).
3. Header card renders Avatar, Display Name, Short Bio, and **`"Verified Artisan"`** badge (if verified Artisan), alongside an **`"Edit Profile"`** action.
4. Default **`"My Posts"`** tab loads and displays the user's authored post cards (with status badge and tap-to-open detail).

### 4.2. Alternate Flow — Switch to `"Saved"` Tab
1. User taps the **`"Saved"`** (*Đã lưu*) tab.
2. Tab indicator switches to active Jade Green (`#17634B`) and loads saved craft villages and bookmarked posts.
3. Tapping any saved village or post navigates to its detail page (`PRD-AV3-001` or `PRD-AV4-003`).

### 4.3. Alternate Flow — Empty Tab State
1. User has `0` authored posts or `0` saved items.
2. Active tab renders a friendly Empty State (e.g., `"Bạn chưa có bài viết nào"` / `"Chưa có làng nghề đã lưu"`) with a CTA button (`"Tạo bài viết mới"` or `"Khám phá làng nghề"`).

### 4.4. Error Flows
- **Guest Access (`401 UNAUTHORIZED`):** Unauthenticated user tapping Profile sees a login prompt modal (`"Đăng nhập để xem hồ sơ cá nhân"`) with `"Đăng nhập"` / `"Đăng ký"` options.
- **Network / Server Error (`5xx`):** Profile or tab list displays an Error State with a **`"Thử lại"`** (*Retry*) button.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Canvas & Card Surface:** `#FAF6E9` (Parchment Cream) background with `#FFFDF5` (Warm White) profile card, `1px #E6DEC5` border, `16px` radius, `shadows.soft`.
- **Typography:** Display Name in `Playfair Display 24px Bold #183F32`; Bio & secondary labels in `Inter 14px Regular #5C6660`.
- **Verified Artisan Badge:** Pill tag with `#F6EBC9` background, `#D6B85A` star/check icon, and `#183F32` SemiBold text (`"Nghệ nhân xác thực"`).
- **Tab Bar:** Active tab underline/pill in `#17634B` (Jade Green), inactive text in `#5C6660`.
- **4-State Completeness:** Supports `Loading` (skeleton `#F3EBD3`), `Loaded`, `Empty`, and `Error` (`#C0392B` alert + Retry).

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (View Profile & Verified Artisan Badge):**  
   **Given** a logged-in `Artisan` with `is_verified_artisan = true`,  
   **When** they access `"Personal Profile"` from the top-right corner,  
   **Then** the page displays their `Avatar`, `Name`, `Bio`, the **`"Verified Artisan"`** badge, and the 2 tabs **`"My Posts"`** and **`"Saved"`**.

2. **AC-02 (Member Without Artisan Badge):**  
   **Given** a logged-in `Member` (`is_verified_artisan = false`),  
   **When** they open `"Personal Profile"`,  
   **Then** their `Avatar`, `Name`, `Bio`, and 2 tabs render normally without the `"Verified Artisan"` badge.

3. **AC-03 (Switch Tabs & Navigate to Detail):**  
   **Given** the user is on `"Personal Profile"`,  
   **When** they switch between `"My Posts"` and `"Saved"` and tap an item,  
   **Then** the corresponding list loads accurately and navigates to that post or craft village detail page.

4. **AC-04 (Empty State on Tabs):**  
   **Given** a user with no authored posts or no saved villages,  
   **When** they view `"My Posts"` or `"Saved"`,  
   **Then** an Empty State with an action CTA (`"Tạo bài viết"` / `"Khám phá làng nghề"`) is displayed.

5. **AC-05 (Guest Redirect / Login Prompt):**  
   **Given** an unauthenticated `Guest`,  
   **When** they attempt to open `"Personal Profile"`,  
   **Then** the system blocks private profile fetch and prompts the user to Sign In.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-PRF-01` | Verified `Artisan` opens Profile from top-right corner | Avatar, Name, Bio, `"Verified Artisan"` badge, `"My Posts"`, `"Saved"` all visible |
| `TC-PRF-02` | `Member` opens Profile | `"Verified Artisan"` badge is NOT displayed |
| `TC-PRF-03` | Switch from `"My Posts"` to `"Saved"` tab | Bookmarked villages & posts load; tapping opens detail page |
| `TC-PRF-04` | New `Member` with 0 posts & 0 bookmarks opens tabs | Empty State + CTA rendered cleanly |
| `TC-PRF-05` | `Guest` taps Profile icon | Login prompt displayed; no `401` crash |
