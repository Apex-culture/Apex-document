# US-AV4-002-003 — Share Post and Craft Village Links

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-002-003` |
| **Parent PRD** | [PRD-AV4-002 - Post and Village Engagement](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement.md) |
| **REQ / Jira** | `REQ_12` / `AV-19` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Open, no login required) |
| **Owner** | NT |
| **Dependencies** | `REQ_08` / `AV-15` (Social Feed & Post Detail), `REQ_07` / `AV-14` (Craft Village Detail), Shared Clipboard & Toast utility (`Apex-Frontend`) |

---

## 1. User Story

> **As a** user (`Guest`, `Member`, `Artisan`, or `Admin`),  
> **I want to** click Share on a post or craft village to copy its direct link and see a **`'Đã sao chép liên kết'`** (*"Link copied"*) toast notification,  
> **So that** I can easily share craft village experiences and destinations with friends to visit together.

---

## 2. Preconditions & Entry Points

- **Entry Points:**
  1. **Social Feed Post Card (`REQ_08`)** — **Chia sẻ (Share)** button in the 3-button Action Bar.
  2. **Post Detail Page (`REQ_08` / `REQ_11`)** — **Chia sẻ (Share)** button in the 3-button Action Bar.
  3. **Craft Village Detail Page (`REQ_07`)** — **Chia sẻ (Share)** button.
- **Target Precondition:** Target Post or Craft Village has `status = 'PUBLISHED'`.
- **Auth Context:** Works identically for **both Guests and Logged-in users**.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Open to Guests & Logged-in Users | Clicking **Chia sẻ (Share)** MUST work for `Guest`, `Member`, `Artisan`, and `Admin` without requiring login (matching `REQ_12` AC #3 & #4 — only Like and Bookmark prompt Guests to log in). |
| **BR-02** | Canonical Public URL Format | Build deterministic URLs from public environment config (`NEXT_PUBLIC_APP_URL` / `EXPO_PUBLIC_APP_URL`, never hardcoded `localhost` in production):<br>• **Post:** `${PUBLIC_APP_URL}/posts/${post.slug || post.id}`<br>• **Craft Village:** `${PUBLIC_APP_URL}/villages/${village.slug || village.id}` |
| **BR-03** | Copy Link + Toast Feedback | Clicking **Chia sẻ** copies the canonical URL to the system clipboard and immediately displays a non-blocking toast notification: **`"Đã sao chép liên kết"`** (*English: `"Link copied"`*) for `2.5–3.0 seconds`. |
| **BR-04** | Cross-Platform Clipboard Strategy | • **Web:** Uses `navigator.clipboard.writeText(url)` with automatic fallback (`<textarea>` + `execCommand('copy')` or a selectable Copy Link fallback dialog if clipboard permission is blocked).<br>• **Mobile (Expo / React Native):** Uses `expo-clipboard` (`Clipboard.setStringAsync(url)`) to guarantee deterministic 1-tap copy + toast notification. |
| **BR-05** | Non-Published Content Guard | Posts in `DRAFT`, `PENDING`, `REJECTED`, or `HIDDEN` state (e.g., viewed by author in `REQ_10` `'Bài viết của tôi'`) MUST NOT expose a public Share link (button hidden or disabled). |
| **BR-06** | Privacy-Safe Clean Links | Copied URLs MUST NEVER contain JWT tokens, user IDs, email addresses, or personal query parameters (Decree 13/2023/ND-CP). |
| **BR-07** | Toast Deduplication | Rapid consecutive taps on **Chia sẻ** refresh the active toast timer cleanly instead of stacking multiple duplicate toast banners. |

---

## 4. User Flows

### 4.1. Happy Path — Copy Post or Craft Village Link
1. User (`Guest`, `Member`, `Artisan`, or `Admin`) clicks **Chia sẻ (Share)** on a `PUBLISHED` Post or Craft Village.
2. Frontend constructs the canonical public URL (e.g., `https://apex-culture.vn/posts/post_01j9xyz789` or `https://apex-culture.vn/villages/lang-gom-thanh-ha`).
3. Frontend writes the URL to the clipboard via `shareLinkHelper(url)`.
4. UI displays a non-blocking toast: **`"Đã sao chép liên kết"`** (*"Link copied"*) with a checkmark icon.
5. Toast auto-dismisses after `2.5s`. Friend opens the pasted link and lands directly on the exact Post Detail (`REQ_08`) or Craft Village Detail (`REQ_07`).

### 4.2. Alternate Flow — Clipboard Permission Blocked
1. Browser/webview blocks clipboard write API.
2. Fallback executes cleanly; if automatic copy is still denied, a compact **Copy Link Modal** opens with a pre-selected read-only URL box so the user can copy manually without errors.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Share Button:** `ApexIcon name="share" variant="outline"` (`#5C6660`, active `#17634B`) + label `'Chia sẻ'` (`Inter 13px Medium`), touch target `>= 44×44px`.
- **"Đã sao chép liên kết" Toast:**
  - Floating pill banner (`zIndex: 30`), `#183F32` (`colors.brand.deepGreen`) background with `#FFFDF5` text and `#D6B85A` checkmark icon (contrast `>= 4.5:1`), `shadows.soft`.
  - Positioned cleanly above bottom navigation bars so it never blocks interactive controls.

---

## 6. Technical Contract (Frontend Shared Utility)

### 6.1. Canonical URL Builders (`packages/shared/src/utils/shareUrl.ts`)
```ts
export function buildPostShareUrl(baseUrl: string, postIdOrSlug: string): string {
  const normalizedBase = baseUrl.replace(/\/+$/, '');
  return `${normalizedBase}/posts/${encodeURIComponent(postIdOrSlug)}`;
}

export function buildCraftVillageShareUrl(baseUrl: string, villageSlugOrId: string): string {
  const normalizedBase = baseUrl.replace(/\/+$/, '');
  return `${normalizedBase}/villages/${encodeURIComponent(villageSlugOrId)}`;
}
```

### 6.2. Public Deep-Link Resolution Guarantee
- Opening `${PUBLIC_APP_URL}/posts/:idOrSlug` loads the `PUBLISHED` Post Detail page (`REQ_08`, `REQ_11`, `REQ_12`) for both Guests and authenticated users.
- Opening `${PUBLIC_APP_URL}/villages/:slugOrId` loads the `PUBLISHED` Craft Village Detail page (`REQ_07`, including `'Lập lịch trình với AI'` and `'Lưu làng nghề'`) for both Guests and authenticated users.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Copy Post Link + Toast — Authenticated User):**  
   **Given** a logged-in `Member` or `Artisan` viewing a `PUBLISHED` post,  
   **When** they click **Chia sẻ (Share)**,  
   **Then** the canonical post URL is copied to the clipboard and the **`"Đã sao chép liên kết"`** (*"Link copied"*) toast displays and auto-dismisses.

2. **AC-02 (Copy Craft Village Link + Toast):**  
   **Given** a user viewing a `PUBLISHED` Craft Village Detail page (`REQ_07`),  
   **When** they click **Chia sẻ (Share)**,  
   **Then** the canonical village URL is copied to the clipboard and the `"Đã sao chép liên kết"` toast displays.

3. **AC-03 (Guest Can Share Without Login):**  
   **Given** an unauthenticated `Guest` viewing a `PUBLISHED` post or craft village,  
   **When** they click **Chia sẻ (Share)**,  
   **Then** the link is copied and the toast appears **without** prompting the Guest to log in.

4. **AC-04 (Copied Link Opens Exact Page):**  
   **Given** a link copied via **Chia sẻ**,  
   **When** opened by another user (Guest or logged-in),  
   **Then** it loads the exact corresponding Post Detail or Craft Village Detail page.

5. **AC-05 (Clean Privacy-Safe URL):**  
   **Given** any copied share URL,  
   **When** inspected,  
   **Then** it contains NO JWT token, user ID, email, or sensitive query parameters.

6. **AC-06 (Clipboard Blocked Fallback):**  
   **Given** clipboard write permission is denied on Web,  
   **When** the user clicks **Chia sẻ**,  
   **Then** no crash occurs and a fallback Copy Link dialog displays the selectable URL.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-SHR-01` | `Member` clicks Share on Feed Post Card | `/posts/:id` copied + `"Đã sao chép liên kết"` toast shown |
| `TC-SHR-02` | `Guest` clicks Share on Post Detail | Link copied + toast shown; NO login prompt |
| `TC-SHR-03` | `Guest` clicks Share on Craft Village Detail | `/villages/:slug` copied + toast shown |
| `TC-SHR-04` | Rapidly click Share 3 times in 1s | Single toast refreshes cleanly (no stacked banners) |
| `TC-SHR-05` | View `DRAFT` / `PENDING` / `HIDDEN` post in `'Bài viết của tôi'` | Share button hidden or disabled |
| `TC-SHR-06` | Simulate blocked `navigator.clipboard` on Web | Fallback Copy Link modal opens cleanly |
