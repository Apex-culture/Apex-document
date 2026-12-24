# US-AV2-001-001 — View Personal Profile and Tabs

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-001-001` |
| **Parent PRD** | [PRD-AV2-001 - Personal Profile Management](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management.md) |
| **REQ / Jira** | `REQ_03` / `AV-10` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `REQ_02` (Auth), `REQ_09`–`REQ_10` (My Posts), `REQ_12` (Saved Bookmarks) |

---

## 1. User Story

> **As a** Member / Artisan,  
> **I want to** access my Personal Profile page from the top-right corner and view my basic info, verification badge, authored posts, and saved craft villages,  
> **So that** I can review my identity and quickly revisit my contributions and saved destinations.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Entry Point | Users access `"Personal Profile"` from the top-right corner (or Profile tab on Mobile). |
| **BR-02** | Basic Info Display | Display `Avatar` (with fallback initials if null), `Name`, `Bio`, and `"Verified Artisan"` badge only when `is_verified_artisan === true` (or `role === 'ARTISAN'`). |
| **BR-03** | Profile Tabs | Provide 2 tabs: **`"My Posts"`** (*Bài viết của tôi*) and **`"Saved"`** (*Đã lưu*). |
| **BR-04** | Privacy (Decree 13/2023/ND-CP) | Never expose password hashes or sensitive verification documents on the profile view response. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — View Profile Info & Verification Badge
- **Given** I am signed in as a `Member` or verified `Artisan`
- **When** I tap the profile icon in the top-right corner
- **Then** the app calls `GET /api/v1/users/me` and displays my `Avatar`, `Name`, `Bio`, the **`"Verified Artisan"`** badge (if verified Artisan), and the 2 tabs **`"My Posts"`** and **`"Saved"`**.

### AC-2: Switch Between `"My Posts"` and `"Saved"` Tabs
- **Given** I am on `"Personal Profile"`
- **When** I select `"My Posts"` or `"Saved"`
- **Then** the corresponding list loads (`GET /api/v1/posts/me` or `GET /api/v1/bookmarks/me`) and navigates to the post or craft village detail page when an item is tapped.

### AC-3: Empty Tab States
- **Given** I have no authored posts or no saved items yet
- **When** I open `"My Posts"` or `"Saved"`
- **Then** an Empty State is rendered with a helpful CTA (e.g., `"Create Post"` or `"Explore Craft Villages"`).

### AC-4: Unauthenticated Guest Access (`401`)
- **Given** I am a `Guest`
- **When** I tap `"Personal Profile"`
- **Then** the app prompts me to sign in (`AuthRequiredModal` / Login screen) rather than calling `PATCH /api/v1/users/me`.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Loading:** Skeleton for avatar, name, bio, and tab list items (`#F3EBD3`).
- **Loaded:** Parchment cream canvas (`#FAF6E9`) + warm white card (`#FFFDF5`) + soft gold badge (`#F6EBC9` / `#183F32`) for `"Verified Artisan"`.
- **Empty:** Friendly icon + message + CTA button per tab.
- **Error:** Clear error message + **Retry** button on API failure.
