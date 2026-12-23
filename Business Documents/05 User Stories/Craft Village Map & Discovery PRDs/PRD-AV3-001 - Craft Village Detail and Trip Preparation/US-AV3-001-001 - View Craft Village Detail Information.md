# US-AV3-001-001 — View Craft Village Detail Information

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-001` |
| **Parent PRD** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `REQ_04`–`REQ_06` (Map/Discovery), `REQ_17` (CMS `craft_villages`), `AV-29`–`AV-30` |

---

## 1. User Story

> **As a** user preparing to visit a craft village,  
> **I want to** view complete, well-structured details (cover image, name, verified badge, history, address, region, opening hours, suggested duration, estimated cost, and hands-on activities),  
> **So that** I have all the essential cultural and practical information needed to plan my trip.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Required Fields | Display: `Cover Image`, `Village Name`, `"Verified"` badge (if `is_verified === true`), `History`, `Address`, `Region`, `Opening Hours`, `Suggested Duration`, `Estimated Cost`, and `Hands-on Activities`. |
| **BR-02** | Verified Badge | The **`"Verified"`** (*Đã xác thực*) badge MUST only render when `is_verified === true`. |
| **BR-03** | Estimated Cost Framing | `Estimated Cost` is strictly informational trip-planning metadata (no cart, booking, checkout, or payment controls). |
| **BR-04** | Graceful Missing Data | Optional fields (`opening_hours`, `suggested_duration`, `estimated_cost`, `hands_on_activities`) that are null/empty render `"Đang cập nhật"` or hide cleanly—never `null`, `undefined`, or crash. |
| **BR-05** | Visibility Guard | Only `PUBLISHED` craft villages are publicly accessible; `DRAFT` or non-existent slugs/IDs return `404 NOT_FOUND`. |
| **BR-06** | Open Access | No login required to view Craft Village Detail. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Display Complete Village Details
- **Given** a `PUBLISHED` craft village exists with full metadata
- **When** a user navigates to the Craft Village Detail page
- **Then** the app calls `GET /api/v1/villages/:slug` and renders Cover Image, Village Name, `"Verified"` badge (if applicable), History, Address, Region, Opening Hours, Suggested Duration, Estimated Cost, and the list of Hands-on Activities.

### AC-2: Missing Optional Trip Metadata
- **Given** a `PUBLISHED` craft village has null/empty `opening_hours` or `estimated_cost`
- **When** the detail page renders
- **Then** missing fields show `"Đang cập nhật"` cleanly without layout breakage.

### AC-3: Not Found / Unpublished Village (`404`)
- **Given** a user visits an invalid slug or a `DRAFT` village
- **When** `GET /api/v1/villages/:slug` returns `404 NOT_FOUND`
- **Then** display a `"Không tìm thấy làng nghề"` state with a back-to-map/discovery button.

### AC-4: Network / Server Error
- **Given** the API fails with a network error or `5xx`
- **When** loading the page
- **Then** display an Error State with a **Retry** button.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Loading:** Skeleton for hero cover image, header, quick-info grid, and activities list.
- **Loaded:** Cover banner + Verified badge (`#D6B85A` / `#17634B`) + structured info cards + history + hands-on activities.
- **Empty (Activities list):** `"Đang cập nhật hoạt động trải nghiệm"`.
- **Error:** `404` or Retry state.

---

## 5. Technical Contract

- **Endpoint:** `GET /api/v1/villages/:slug` (`optionalAuth`)
- **New/Required Fields on `craft_villages`:** `is_verified`, `address`, `opening_hours`, `suggested_duration`, `estimated_cost`, `hands_on_activities`, `view_count`.
