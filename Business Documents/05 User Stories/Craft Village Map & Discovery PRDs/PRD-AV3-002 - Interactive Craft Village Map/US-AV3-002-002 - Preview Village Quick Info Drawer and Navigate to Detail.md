# US-AV3-002-002 — Preview Village Quick-Info Drawer and Navigate to Detail

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-002-002` |
| **Parent PRD** | [PRD-AV3-002 - Interactive Craft Village Map](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map.md) |
| **REQ / Jira** | `REQ_06` / `AV-13` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `US-AV3-002-001` (Map Markers), `PRD-AV3-001` (`REQ_07` / `AV-14` Craft Village Detail) |

---

## 1. User Story

> **As a** `Guest`, `Member`, or `Artisan`,  
> **I want to** click on a craft village marker to open a quick-info popup/drawer and click `"View Details"`,  
> **So that** I can preview key visit information before navigating to the full craft village detail page.

---

## 2. Preconditions & Entry Points

- User is on the Interactive Map (`US-AV3-002-001`) with at least one visible `PUBLISHED` craft village marker.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Required Preview Fields | Clicking a marker MUST open a quick-info popup/drawer showing: `Village Name`, `Region`, `Province/City`, `Thumbnail`, `Suggested Cost / Duration`, and a **`"View Details"`** (*Xem chi tiết*) button. |
| **BR-02** | Active Marker Highlight | The currently selected marker MUST switch to an active/highlighted state (larger scale / Gold `#D6B85A` ring) while its preview drawer is open. |
| **BR-03** | Single Active Drawer | At most one quick-info drawer is open at a time; tapping another marker immediately updates the drawer to the new village. |
| **BR-04** | Graceful Missing Metadata | If `estimated_cost` or `suggested_duration` is null/empty, display `"Đang cập nhật"` cleanly—never `null` or `undefined`. |
| **BR-05** | Non-Commercial Guardrail | `Suggested Cost` is strictly informational trip-planning metadata; the drawer MUST NEVER show cart, booking, or purchase buttons. |

---

## 4. User Flows

### 4.1. Happy Path — Click Marker & Navigate to Village Detail
1. User clicks a craft village marker (`📍`) on the map.
2. Selected marker highlights in Gold/Jade and a quick-info popup/drawer slides up smoothly at the bottom (`zIndex: 20`).
3. Drawer displays:
   - `Thumbnail` image (`12px` radius)
   - `Village Name` (`Playfair Display`)
   - `Region` & `Province/City` (with Gold pin icon)
   - `Suggested Cost / Duration` (e.g., `"2–3 giờ · ~150.000đ"`)
   - **`"View Details"`** (*Xem chi tiết*) CTA button
4. User clicks **`"View Details"`**.
5. App navigates directly to the full **Craft Village Detail** page (`PRD-AV3-001` / `/villages/:slug`).

### 4.2. Alternate Flow — Switch Marker or Dismiss Drawer
1. While the drawer is open, user taps a second marker -> drawer content updates smoothly to the second village without closing/flickering.
2. User taps the close icon / empty map area (or swipes down on the drawer) -> drawer closes and marker returns to idle state while preserving the current map zoom and pan position.

### 4.3. Error Flows
- **Missing Thumbnail / Optional Cost:** Broken/missing thumbnail falls back to a parchment craft placeholder (`#F3EBD3`); missing `estimated_cost` or `suggested_duration` renders `"Đang cập nhật"`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Drawer / Popup Card (`zIndex: 20`):** `#FFFDF5` background, `16px` radius, `1px #E6DEC5` border, `shadows.floating`, `14px` internal padding.
- **Typography:** `Village Name` in `Playfair Display 18px Bold #183F32`; `Region` & `Province/City` in `Inter 13px Regular #5C6660`; `Suggested Cost / Duration` in `Inter 13px Medium #17634B`.
- **CTA Button (`"View Details"`):** Primary Pill Button (`#17634B` background, `#FFFDF5` text, `9999` radius) or Gold/Jade chevron action with `>= 44×44px` touch target.
- **Region / Verified Tag (optional):** `#F6EBC9` soft gold pill with `#183F32` text.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Open Quick-Info Drawer on Marker Click):**  
   **Given** craft village markers are visible on the map,  
   **When** the user clicks a marker,  
   **Then** the marker highlights and a quick-info popup/drawer opens displaying `Village Name`, `Region`, `Province/City`, `Thumbnail`, `Suggested Cost / Duration`, and **`"View Details"`**.

2. **AC-02 (Navigate to Village Detail Page):**  
   **Given** the quick-info popup/drawer is open for a village,  
   **When** the user clicks **`"View Details"`**,  
   **Then** the app navigates to that village's full detail page (`PRD-AV3-001` / `/villages/:slug`).

3. **AC-03 (Switch Markers Without Flicker):**  
   **Given** a preview drawer is already open for Village A,  
   **When** the user clicks Village B's marker,  
   **Then** Village B's marker becomes highlighted and the drawer updates immediately to Village B's info.

4. **AC-04 (Dismiss Drawer Preserves Map Viewport):**  
   **Given** the preview drawer is open,  
   **When** the user dismisses it by tapping outside or swiping down,  
   **Then** the drawer closes cleanly while keeping the current zoom/pan position intact.

5. **AC-05 (Graceful Missing Cost/Duration):**  
   **Given** a village has null `estimated_cost` or `suggested_duration`,  
   **When** its marker is clicked,  
   **Then** the drawer renders cleanly displaying `"Đang cập nhật"` for missing fields.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-MAP-06` | User clicks marker `"Làng gốm Thanh Hà"` | Marker highlights; drawer shows Name, Region, Province/City, Thumbnail, Cost/Duration, `"View Details"` |
| `TC-MAP-07` | User clicks `"View Details"` in drawer | Navigates to `/villages/gom-thanh-ha` (`PRD-AV3-001`) |
| `TC-MAP-08` | User clicks Marker A then Marker B | Drawer switches cleanly from Village A to Village B |
| `TC-MAP-09` | User taps outside drawer / swipes down | Drawer closes; zoom & pan position preserved |
| `TC-MAP-10` | Village has null `estimated_cost` / `suggested_duration` | Drawer renders `"Đang cập nhật"` without crash |
