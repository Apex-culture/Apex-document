# US-AV4-003-003 — View Full Post Detail Content

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-003` |
| **Parent PRD** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `PRD-AV4-001` (`REQ_11` / `AV-18` Comments), `PRD-AV4-002` (`REQ_12` / `AV-19` Action Bar), `PRD-AV3-001` (`REQ_07` / `AV-14` Village Detail) |

---

## 1. User Story

> **As a** user browsing the Social Feed or a Craft Village Detail page,  
> **I want to** click any post card to open its full content, media, author details, village tags, action bar, and comments section,  
> **So that** I can read the complete experience story and engage with the community.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Full Content | Post Detail renders full `title`, untruncated `content`, full-resolution `media_urls` (photo gallery / video player), `Timestamp`, `Village` & `Region` tags, `Author` (with `"Artisan"` badge if `is_verified_artisan === true`), `likes_count`, and `comments_count`. |
| **BR-02** | Integration Slots | Post Detail mounts the shared 3-button **Action Bar** (`REQ_12` / `PRD-AV4-002`: Like, Bookmark, Share) and the **Comments Section** (`REQ_11` / `PRD-AV4-001`). |
| **BR-03** | Unpublished Guard | Accessing a non-existent post or a post whose status is NOT `PUBLISHED` (`DRAFT`, `PENDING`, `HIDDEN`, `REJECTED`) MUST return `404 NOT_FOUND`. |
| **BR-04** | Navigation | Clicking the **`Village` tag** on Post Detail navigates to the corresponding Craft Village Detail page (`REQ_07` / `PRD-AV3-001`). |
| **BR-05** | Privacy | Never expose author `email`, `phone`, `password_hash`, or `business_license_url`. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Open Full Post Content
- **Given** a user clicks a `PUBLISHED` Post Card from the Homepage feed (or tagged posts on a Craft Village Detail page)
- **When** the Post Detail page loads `GET /api/v1/posts/:postId`
- **Then** the user sees the full untruncated article/story, full media, Author (with `"Artisan"` badge if applicable), Timestamp, Village & Region tags, `likes_count`, `comments_count`, Action Bar (`REQ_12`), and Comments Section (`REQ_11`).

### AC-2: Cross-Navigation to Craft Village Detail
- **Given** a user is viewing a Post Detail tagged with a craft village
- **When** the user clicks the **Village tag**
- **Then** the app navigates to that village's Detail Page (`REQ_07` / `PRD-AV3-001`).

### AC-3: Not Found / Unpublished Post (`404`)
- **Given** a user navigates directly to a URL for a deleted, non-existent, or unpublished post
- **When** `GET /api/v1/posts/:postId` returns `404 NOT_FOUND`
- **Then** display a clear `"Không tìm thấy bài viết"` state with a button to return to the Homepage feed.

### AC-4: Network / Server Error
- **Given** the API fails with a network error or `5xx`
- **When** loading Post Detail
- **Then** display an Error State with a **Retry** button.

---

## 4. UI / UX States

- **Loading:** Skeleton layout for title, author row, media block, and body paragraphs.
- **Loaded:** Clean readable layout with *Imperial Jade & Gold* tokens, media viewer, Action Bar, and Comments Section below.
- **Empty / Not Found:** Friendly `404` view with back-to-feed CTA.
- **Error:** Clear error message with **Retry** button.

---

## 5. Technical Contract

- **Endpoint:** `GET /api/v1/posts/:postId` (`optionalAuth`)
- **Errors:** `404 NOT_FOUND`, `500 INTERNAL_ERROR`
