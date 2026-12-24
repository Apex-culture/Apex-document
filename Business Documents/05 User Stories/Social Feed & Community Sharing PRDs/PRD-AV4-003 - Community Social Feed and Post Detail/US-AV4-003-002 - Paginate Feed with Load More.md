# US-AV4-003-002 — Paginate Feed with Load More

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-002` |
| **Parent PRD** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `US-AV4-003-001`, `AV-29`–`AV-30` |

---

## 1. User Story

> **As a** user scrolling the Homepage Social Feed,  
> **I want to** load additional posts smoothly via pagination or a **"Load more"** button,  
> **So that** I can explore older or less-recent community stories without slow initial page loads or duplicate cards.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Batch Size | Default page size is `10` (validated server-side within `1..50`). |
| **BR-02** | Preserve Sort | Loading page `N+1` MUST use the exact active `sort` mode (`latest` or `popular`). |
| **BR-03** | Deduplication | Appended posts MUST be deduplicated by `post.id` on the client so concurrent publishes do not show duplicate cards. |
| **BR-04** | End-of-Feed | When `meta.has_more === false`, hide the **"Load more"** button and optionally show `"Đã hiển thị tất cả bài viết"`. |
| **BR-05** | Non-Destructive Error | If loading page `N+1` fails, keep already-loaded posts intact and show an inline error + **Retry** button at the bottom of the feed. |
| **BR-06** | In-Flight Guard | Disable/lock the **"Load more"** button while a pagination request is in flight to prevent double-fetches. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Load Next Batch
- **Given** the feed displays page `1` with `meta.has_more = true`
- **When** the user clicks **"Load more"** (or triggers infinite scroll)
- **Then** the button shows a loading state, fetches `GET /api/v1/posts?sort=<active>&page=2&limit=10`, appends unique new posts below existing cards, and preserves scroll position.

### AC-2: End of Feed Reached
- **Given** the fetched response returns `meta.has_more = false`
- **When** the new posts are rendered
- **Then** the **"Load more"** button is hidden/replaced with an end-of-feed message.

### AC-3: Pagination Error Recovery
- **Given** page `1` is already displayed and the user clicks **"Load more"**
- **When** the page `2` request fails (network / `5xx`)
- **Then** page `1` posts remain visible and unchanged, and an inline retry control allows re-requesting page `2`.

---

## 4. UI / UX States

- **Loading (page 2+):** Inline spinner inside the **"Load more"** button (existing posts stay visible).
- **Loaded:** Seamless append of new Post Cards.
- **Empty (page 2 returns 0 items):** Hide button gracefully and show end-of-feed note.
- **Error:** Inline retry banner/button below the last rendered card.

---

## 5. Technical Contract

- **Endpoint:** `GET /api/v1/posts?sort=latest|popular&page=<N>&limit=10` (`optionalAuth`)
- **Pagination Meta:** `{ "page": 2, "limit": 10, "total": 42, "has_more": true }`
- **Validation Error (`400 VALIDATION_ERROR`):** Invalid `page` (`< 1`) or `limit` (`< 1` or `> 50`).
