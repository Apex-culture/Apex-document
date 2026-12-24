# US-AV3-001-003 — View Tagged Community Posts and Increment View Count

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-003` |
| **Parent PRD** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `PRD-AV4-003` (`REQ_08` / `AV-15` Shared Post Card & `GET /api/v1/posts`), `AV-29`–`AV-30` |

---

## 1. User Story

> **As a** user visiting a Craft Village Detail page,  
> **I want to** see community-shared posts, photos, and experience reviews tagged with this village while the platform tracks village popularity via view count,  
> **So that** I can learn from real visitor experiences before planning my trip.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Tagged Posts Scope | Below the village info section, display ONLY `PUBLISHED` posts (`status = 'PUBLISHED'`) tagged with `village_id === currentVillage.id`, reusing the standard Post Card from `PRD-AV4-003` (`REQ_08`). |
| **BR-02** | Navigation | Clicking any tagged post opens its full Post Detail page (`US-AV4-003-003`). |
| **BR-03** | Automatic View Count | Upon successfully loading a `PUBLISHED` Craft Village Detail page, automatically increment `view_count` by `+1` atomically on the backend. |
| **BR-04** | Non-Blocking Failure | A failure in `POST /api/v1/villages/:id/view` or in loading tagged posts MUST NOT block or break rendering the main Craft Village Detail information. |
| **BR-05** | Unpublished Guard | Do NOT increment `view_count` for non-existent or `DRAFT` villages (`404 NOT_FOUND`). |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Display Tagged Community Posts & Photos
- **Given** `PUBLISHED` posts tagged with `currentVillage.id` exist
- **When** the user scrolls below the village details section
- **Then** the app calls `GET /api/v1/posts?village_id=:id` and renders those community posts and photos using the shared Post Card component (with clickable navigation to Post Detail).

### AC-2: Empty State — No Tagged Posts Yet
- **Given** no `PUBLISHED` posts are tagged with this craft village
- **When** the tagged community section loads
- **Then** display a friendly Empty State (e.g., `"Chưa có bài viết cộng đồng nào về làng nghề này."`).

### AC-3: Automatic View Count Increment
- **Given** a user opens a `PUBLISHED` Craft Village Detail page
- **When** the detail data loads successfully
- **Then** the client fires `POST /api/v1/villages/:id/view`, atomically incrementing `craft_villages.view_count` by `+1` in PostgreSQL.

### AC-4: Graceful Failure Isolation
- **Given** `POST /api/v1/villages/:id/view` fails (network / `5xx`)
- **When** the user views the Craft Village Detail page
- **Then** the village detail content remains fully visible and usable without showing a blocking error dialog.

---

## 4. UI / UX States

- **Loading (Posts section):** Skeleton Post Cards below the village info section.
- **Loaded:** Grid/list of tagged community posts and photos (clicking opens `US-AV4-003-003`).
- **Empty:** Friendly empty state message.
- **Error (Posts section):** Inline Retry control scoped strictly to the Community Posts section (does not hide village info above).

---

## 5. Technical Contract

- **Tagged Posts:** `GET /api/v1/posts?village_id=:villageId&page=1&limit=10` (`optionalAuth`)
- **View Count Increment:** `POST /api/v1/villages/:id/view` (`optionalAuth`)
  - **Success (`200 OK`):** `{ "success": true, "data": { "village_id": "vil_01", "view_count": 129 } }`
  - **Error (`404 NOT_FOUND`):** Village does not exist or is not `PUBLISHED`.
