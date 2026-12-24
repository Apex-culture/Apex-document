# US-AV3-002-001 — Display Approved Craft Village Markers with Zoom and Pan

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-002-001` |
| **Parent PRD** | [PRD-AV3-002 - Interactive Craft Village Map](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map.md) |
| **REQ / Jira** | `REQ_06` / `AV-13` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `REQ_04`–`REQ_05` (Search & Region/Craft Filter), `REQ_17` (CMS `craft_villages` coordinates) |

---

## 1. User Story

> **As a** user,  
> **I want to** view a map of Vietnam displaying markers at the coordinates (`Latitude`, `Longitude`) of approved craft villages with smooth zooming and panning,  
> **So that** I can visually explore where traditional craft villages are located across the country.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Approved Only | Only `PUBLISHED` (Admin-approved) craft villages with valid `lat` and `lng` coordinates are plotted on the map. |
| **BR-02** | Smooth Navigation | The map MUST support smooth zoom in/out (pinch/controls) and pan/drag gestures across North, Central, and South Vietnam. |
| **BR-03** | Filter Sync | When `REQ_04` (Search) or `REQ_05` (Region/Craft Filter) is active, only matching markers remain visible and the viewport auto-pans/zooms when a region is chosen. |
| **BR-04** | Open Access | No login is required to view and interact with the Craft Village Map. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Render Approved Markers at Coordinates
- **Given** `PUBLISHED` craft villages exist in the database with valid `(Latitude, Longitude)` coordinates
- **When** I open the Interactive Map screen
- **Then** the app fetches `GET /api/v1/villages` and renders markers at the corresponding positions on the Vietnam map, excluding any `DRAFT` or hidden villages.

### AC-2: Smooth Zoom and Pan
- **Given** the map is loaded with village markers
- **When** I pinch/click to zoom in or out and drag to pan across regions
- **Then** the map responds smoothly without marker misalignment or UI freeze.

### AC-3: Empty Filter Result
- **Given** active search or region/craft filters yield zero matching villages
- **When** the map updates
- **Then** no markers are shown and an Empty banner with a **`"Clear Filters"`** button appears.

### AC-4: Map Data Load Error
- **Given** the API fails to load village coordinates
- **When** opening the Map screen
- **Then** an Error State with a **Retry** button is displayed.

---

## 4. UI / UX States (4-State Completeness — `DESIGN.md`)

- **Loading:** Map canvas placeholder with subtle loading indicator (`#FAF6E9` / `#F3EBD3`).
- **Loaded:** Vietnam map canvas + Jade/Gold markers (`#17634B` / `#D6B85A`).
- **Empty:** Clear filter suggestion banner (`"Không tìm thấy làng nghề phù hợp"`).
- **Error:** Retry card with clear error message.
