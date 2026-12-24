# PRD-AV4-003 — Community Social Feed and Post Detail

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV4-003` |
| **Epic** | `AV-4` — Social Feed & Community Sharing |
| **Requirement / Jira** | `REQ_08` / `AV-15` — *"As a user, I want to browse a social feed of articles, photos, and experience stories shared by the community and artisan representatives."* |
| **Priority / Sprint** | **Must** — Sprint 1 |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Standardized to English; aligned with 20-REQ / 3-Role Team Scope & `PRD-AV4-001` / `PRD-AV4-002`) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

In **Apex Culture (Traditional Craft Village Social Network & AI Trip Planner)**, the Homepage is the primary entry point where travelers and craft enthusiasts discover living stories from real visits and verified artisans. Without a curated, sortable social feed, community knowledge remains buried and users lack a compelling bridge into Craft Village Detail pages (`REQ_07` / `AV-14`) and community discussions (`REQ_11` / `AV-18`).

**Goal:** Deliver a fast, engaging **Social Feed** on the Homepage and a **Post Detail** view where:
- **Guests**, **Members**, **Artisans**, and **Admins** can freely browse `PUBLISHED` posts (articles, photos, videos, experience stories) without signing in.
- Users can sort posts by **Latest** (`'Mới nhất'`) or **Most Popular** (`'Nổi bật nhất'`), paginate smoothly with **"Load more"**, and click any post card to read its full content.
- Verified **Artisan** posts are clearly distinguished with the **`"Artisan"`** (`'Nghệ nhân'` / `'Nghệ nhân xác thực'`) badge.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_08` / `AV-15`)
- Homepage Social Feed displaying `PUBLISHED` posts only.
- Sorting toggle: **`Latest`** (`'Mới nhất'`) and **`Most Popular`** (`'Nổi bật nhất'`).
- Standardized **Post Card** showing:
  - Author display name & avatar (with **`"Artisan"`** badge if `author.is_verified_artisan === true` / `role === 'ARTISAN'`)
  - Timestamp (relative/formatted)
  - `Village` tag & `Region` tag
  - Post `Title`
  - `Photo` / `Video` preview (when present)
  - `Like count` (`likes_count`) and `Comment count` (`comments_count`)
  - Hosting the 3-button Action Bar (Like / Bookmark / Share) specified in `PRD-AV4-002` (`REQ_12` / `AV-19`).
- Smooth pagination or **"Load more"** button maintaining the active sort order without duplicate posts.
- Clicking a Post Card opens the **Post Detail Page** displaying the full content, full media, tags, action bar (`REQ_12`), and Comments Section (`REQ_11` / `PRD-AV4-001`).

### 2.2. Out-of-Scope
- Creating, editing, deleting, or moderating posts (`REQ_09` / `AV-16`, `REQ_10` / `AV-17`, `REQ_18`).
- Like/Bookmark/Share mutation logic (owned by `PRD-AV4-002` / `REQ_12`).
- Comment CRUD & reporting mutation logic (owned by `PRD-AV4-001` / `REQ_11`).

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Browse Homepage Social Feed (`PUBLISHED` posts) | ✅ | ✅ | ✅ | ✅ |
| Switch sort (`Latest` / `Most Popular`) | ✅ | ✅ | ✅ | ✅ |
| Load more / paginate posts | ✅ | ✅ | ✅ | ✅ |
| Open Post Detail page (`PUBLISHED` post) | ✅ | ✅ | ✅ | ✅ |
| View `is_liked` / `is_bookmarked` personalized flags | `false` *(default)* | ✅ | ✅ | ✅ |
| View `DRAFT` / `PENDING` / `HIDDEN` / `REJECTED` posts on public feed | ❌ (`404` on detail) | ❌ (`404` on detail) | ❌ *(Own via `REQ_10`)* | ❌ *(Via CMS `REQ_18`)* |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User opens Homepage"] --> B["GET /api/v1/posts?sort=latest&page=1&limit=10<br/>(optionalAuth)"]
    B --> C{"Has PUBLISHED posts?"}
    C -- "No" --> E["Render Empty State"]
    C -- "Yes" --> D["Render Post Cards<br/>(Author + Artisan badge, Timestamp, Village & Region tags,<br/>Title, Photo/Video, likes_count, comments_count)"]
    D --> S{"User Action"}
    S -- "Switch Sort: Most Popular / Latest" --> R["Reset page=1 & refetch GET /api/v1/posts?sort=..."]
    S -- "Click 'Load more' / Scroll" --> P["Fetch next page & append without duplicates"]
    S -- "Click Post Card" --> V["Navigate to Post Detail Page"]
    V --> VD["GET /api/v1/posts/:postId<br/>Full content + Action Bar (REQ_12) + Comments (REQ_11)"]
```

---

## 5. Data Model Alignment (`posts` & `users`)

> Directly aligned with `PRD-AV4-001` & `PRD-AV4-002` (Team 20-REQ Edition).

- **Author Projection (Decree 13/2023/ND-CP compliant):**
  ```json
  {
    "id": "usr_...",
    "full_name": "Nguyễn Văn Bảy",
    "avatar_url": "https://...",
    "role": "ARTISAN",
    "is_verified_artisan": true
  }
  ```
  *Never expose `email`, `phone`, `password_hash`, or `business_license_url`.*
- **Post Fields:** `id`, `title`, `content`, `media_urls` / `media_type` (`image` | `video` | `none`), `author_id`, `village_id` (joins `village_name`, `village_slug`, `region`), `likes_count`, `comments_count`, `status` (`PUBLISHED`), `published_at`, `created_at`.
- **Personalized Flags (via `optionalAuth`):** `is_liked: boolean`, `is_bookmarked: boolean` (always `false` for `Guest`).

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/posts?sort=latest\|popular&page=1&limit=10&village_id=` | `optionalAuth` | List `PUBLISHED` posts for Homepage Social Feed and Craft Village Detail tagged feed (`REQ_07`). |
| `GET` | `/api/v1/posts/:postId` | `optionalAuth` | Retrieve full details of a `PUBLISHED` post (`404 NOT_FOUND` if missing or unpublished). |

---

## 7. User Stories Registry

| Story ID | Title | Priority | Linked File |
| :--- | :--- | :---: | :--- |
| `US-AV4-003-001` | Browse and Sort Social Feed on Homepage | Must | [US-AV4-003-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-001%20-%20Browse%20and%20Sort%20Social%20Feed%20on%20Homepage.md) |
| `US-AV4-003-002` | Paginate Feed with Load More | Must | [US-AV4-003-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-002%20-%20Paginate%20Feed%20with%20Load%20More.md) |
| `US-AV4-003-003` | View Full Post Detail Content | Must | [US-AV4-003-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-003%20-%20View%20Full%20Post%20Detail%20Content.md) |

---

## 8. Non-Functional Requirements & Open Questions

- **Performance:** First page load < 3s on mid-range mobile / 4G; lazy-load images and video thumbnails.
- **Accessibility:** WCAG >= 4.5:1 contrast using *Imperial Jade & Gold* tokens (`Apex-Frontend/DESIGN.md`).
- **Open Questions:**
  - [ ] Confirm exact ranking formula for `Most Popular` (`likes_count` only vs `likes_count + comments_count`, all-time vs rolling window).
  - [ ] Confirm whether clicking `Village` tag navigates to `REQ_07` Craft Village Detail and clicking `Region` tag filters the feed by region.
