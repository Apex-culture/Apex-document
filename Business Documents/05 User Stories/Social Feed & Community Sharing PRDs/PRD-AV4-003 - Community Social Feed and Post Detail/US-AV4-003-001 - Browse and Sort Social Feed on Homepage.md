# US-AV4-003-001 — Browse and Sort Social Feed on Homepage

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-001` |
| **Parent PRD** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `REQ_09`–`REQ_10` (`posts`), `REQ_12` / `AV-19` (Action Bar), `AV-29`–`AV-30` (BE Base & FE `HttpService`) |

---

## 1. User Story

> **As a** user (`Guest`, `Member`, `Artisan`, or `Admin`),  
> **I want to** browse a social feed of published articles, photos, and experience stories on the Homepage and sort them by Latest or Most Popular,  
> **So that** I can immediately discover fresh or highly appreciated craft village stories shared by the community and artisan representatives.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Visibility | Only posts with `status = 'PUBLISHED'` are returned. `DRAFT`, `PENDING`, `HIDDEN`, and `REJECTED` posts MUST NEVER appear on the public feed. |
| **BR-02** | Post Card Metadata | Every Post Card MUST display: **Author** (with `"Artisan"` / `"Nghệ nhân xác thực"` badge when `author.is_verified_artisan === true`), **Timestamp**, **Village tag**, **Region tag**, **Title**, **Photo/Video** (if present), **`likes_count`**, and **`comments_count`**. |
| **BR-03** | Sorting | Default sort is **`Latest`** (`published_at DESC`). **`Most Popular`** sorts by popularity (`likes_count + comments_count DESC`, tie-broken by `published_at DESC`). Switching sort resets `page = 1`. |
| **BR-04** | Privacy | Author object returned publicly contains ONLY `{ id, full_name, avatar_url, role, is_verified_artisan }` (Decree 13/2023/ND-CP). |
| **BR-05** | Non-Null Counters | Missing/zero engagement counters render as `0` (never `null`/`undefined`). |
| **BR-06** | Open Access | Feed works without login (`optionalAuth`); `is_liked` and `is_bookmarked` default to `false` for `Guest`. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Load Homepage Social Feed
- **Given** at least one `PUBLISHED` post exists
- **When** a user opens the Homepage (logged in or as Guest)
- **Then** the app calls `GET /api/v1/posts?sort=latest&page=1&limit=10`, displays the feed ordered by `published_at DESC`, and renders all required metadata on each Post Card.

### AC-2: Switch Sort Order (`Latest` ↔ `Most Popular`)
- **Given** multiple `PUBLISHED` posts exist with varying `likes_count` / `comments_count` and timestamps
- **When** the user selects **Most Popular** (or switches back to **Latest**)
- **Then** pagination resets to `page = 1`, the feed refetches with the selected `sort` query param, and cards reorder accurately.

### AC-3: Artisan Badge Display
- **Given** a post is authored by a user with `is_verified_artisan = true`
- **When** the Post Card renders
- **Then** the **`"Artisan"`** badge is shown next to the author name; for regular `MEMBER` posts, no `"Artisan"` badge is shown.

### AC-4: Empty State, Invalid Query & Error Handling
- **Given** no `PUBLISHED` posts exist, **Then** render a friendly Empty State (never a blank screen).
- **Given** an invalid `sort` param is sent, **Then** API returns `400 VALIDATION_ERROR`.
- **Given** a network / `5xx` error occurs, **Then** show an Error State with a **Retry** button.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Loading:** Skeleton Post Cards matching card dimensions (`#FFFDF5` surface on `#FAF6E9` canvas).
- **Loaded:** Clear typography hierarchy, balanced media aspect ratio (text-only posts still look clean), Jade `#17634B` tags, antique gold `#D6B85A` `"Artisan"` badge.
- **Empty:** Friendly message when there are no published posts yet.
- **Error:** Clear error message + **Retry** button.

---

## 5. Technical Contract

- **Endpoint:** `GET /api/v1/posts?sort=latest|popular&page=1&limit=10` (`optionalAuth`)
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": [
      {
        "id": "post_01",
        "title": "Trải nghiệm làm gốm Thanh Hà",
        "media_type": "image",
        "media_urls": ["https://..."],
        "village": { "id": "vil_01", "slug": "thanh-ha", "name": "Làng gốm Thanh Hà", "region": "Miền Trung" },
        "author": { "id": "usr_01", "full_name": "Nguyễn Văn Bảy", "avatar_url": "https://...", "role": "ARTISAN", "is_verified_artisan": true },
        "likes_count": 24,
        "comments_count": 5,
        "is_liked": false,
        "is_bookmarked": false,
        "published_at": "2026-12-20T08:00:00.000Z"
      }
    ],
    "meta": { "page": 1, "limit": 10, "total": 42, "has_more": true }
  }
  ```
