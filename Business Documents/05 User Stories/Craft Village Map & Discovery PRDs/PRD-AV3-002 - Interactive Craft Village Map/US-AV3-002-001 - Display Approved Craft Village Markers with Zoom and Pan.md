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

> **As a** `Guest`, `Member`, or `Artisan`,  
> **I want to** view an interactive map of Vietnam displaying markers at the coordinates (`Latitude`, `Longitude`) of approved craft villages with smooth zooming and panning,  
> **So that** I can visually explore traditional craft villages across North, Central, and South Vietnam.

---

## 2. Preconditions & Entry Points

- At least one craft village with `status === 'PUBLISHED'` and valid coordinates (`lat`, `lng`) exists in `craft_villages`.
- Entry points:
  1. Mobile Bottom Tab Bar **`"Bản đồ"`** (`Map`) tab.
  2. Web / Navigation Map entry or Region filter shortcut.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Approved Villages Only | ONLY `PUBLISHED` (Admin-approved) craft villages with valid `lat` and `lng` coordinates are plotted on the map. `DRAFT` or soft-hidden villages (`REQ_17`) MUST NEVER appear. |
| **BR-02** | Smooth Map Controls | Map MUST support smooth zoom in/out (pinch gesture + `+`/`-` zoom controls) and smooth panning/dragging across the Vietnam viewport. |
| **BR-03** | Search & Filter Sync | When keyword search (`REQ_04`) or Region/Craft filters (`REQ_05`) are active, ONLY matching markers remain visible, and selecting a Region auto-pans/zooms to that region. |
| **BR-04** | Open Guest Access | No login is required to view, zoom, pan, or filter the Interactive Map. |
| **BR-05** | Invalid Coordinate Guard | Villages with missing or out-of-range coordinates are safely skipped during marker rendering without crashing the map canvas. |

---

## 4. User Flows

### 4.1. Happy Path — Load & Explore Interactive Map
1. User opens the **`"Map"`** (*Bản đồ*) screen.
2. Map canvas renders in `Loading` state while fetching approved `craft_villages`.
3. Map displays Vietnam with Jade/Gold markers (`📍`) positioned at each approved village's `(Latitude, Longitude)` coordinates.
4. User pinches/taps zoom controls to zoom in/out and drags across the map smoothly to inspect Northern, Central, and Southern craft clusters.

### 4.2. Alternate Flow — Synchronized Search & Region Auto-Pan
1. User enters a keyword (`REQ_04`) or picks a Region/Craft chip (`REQ_05`, e.g., `Miền Trung`).
2. Markers filter in real time to match the criteria, and the map smoothly pans/zooms to center on the selected region.
3. Tapping **`"Xóa bộ lọc"`** (*Clear Filters*) restores all approved markers and resets the default Vietnam overview.

### 4.3. Error & Empty Flows
- **Empty Filter Result:** Zero markers match active filters -> displays a non-blocking Empty overlay banner (`"Không tìm thấy làng nghề phù hợp"`) with a **`"Xóa bộ lọc"`** CTA button.
- **API / Map Load Failure:** Displays an Error State (`#C0392B` alert) with a **`"Thử lại"`** (*Retry*) button.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Map Canvas:** Warm parchment-toned map backdrop (`#FAF6E9` / `HERITAGE_ASSETS.vietnamMap` or styled map layer) framed cleanly with `16px` horizontal safety margins.
- **Map Markers:** Jade Green (`#17634B`) pins with Gold (`#D6B85A`) center/highlight for featured/selected villages; minimum `44×44px` tap target.
- **Floating Search & Filter Bar (`zIndex: 20`):** `#FFFDF5` pill search bar & `FilterChip` row (`1px #E6DEC5` border, `shadows.soft`) floating cleanly above the map without overlapping markers.
- **4-State Completeness:** Supports `Loading` (map skeleton `#F3EBD3`), `Loaded`, `Empty`, and `Error`.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Plot Approved Markers Only):**  
   **Given** `craft_villages` contains both `PUBLISHED` and `DRAFT`/hidden villages,  
   **When** a user opens the Interactive Map,  
   **Then** only `PUBLISHED` villages with valid `(Latitude, Longitude)` coordinates appear as markers on the Vietnam map.

2. **AC-02 (Smooth Zoom and Pan):**  
   **Given** the map is loaded with markers,  
   **When** the user zooms in/out and pans across North, Central, and South Vietnam,  
   **Then** the map animates smoothly and markers remain accurately anchored to their coordinates.

3. **AC-03 (Filter Sync & Auto-Pan):**  
   **Given** the user selects a Region filter (`REQ_05`) or types a search query (`REQ_04`),  
   **When** results update,  
   **Then** markers filter synchronously and the map auto-pans/zooms to the selected region.

4. **AC-04 (Empty Filter State):**  
   **Given** an active filter combination matches zero villages,  
   **When** the map updates,  
   **Then** an Empty banner with **`"Xóa bộ lọc"`** is displayed and tapping it restores all markers.

5. **AC-05 (Load Error Recovery):**  
   **Given** fetching map data fails with a network or `5xx` error,  
   **When** the Map screen renders,  
   **Then** an Error State with a **`"Thử lại"`** (*Retry*) button is shown and recovers on retry.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-MAP-01` | `Guest` opens Map screen | All `PUBLISHED` villages plotted at `(Lat, Lng)`; `DRAFT` excluded |
| `TC-MAP-02` | User zooms in/out and pans across map | Smooth gesture/control response; markers stay aligned |
| `TC-MAP-03` | User filters by `"Miền Trung"` + `"Gốm"` | Only Central pottery markers shown; map auto-pans to Central region |
| `TC-MAP-04` | Filter yields 0 matching villages | Empty banner shown with functional `"Xóa bộ lọc"` button |
| `TC-MAP-05` | Simulate API `500` / offline on Map load | Error State with `"Thử lại"` button displayed |
