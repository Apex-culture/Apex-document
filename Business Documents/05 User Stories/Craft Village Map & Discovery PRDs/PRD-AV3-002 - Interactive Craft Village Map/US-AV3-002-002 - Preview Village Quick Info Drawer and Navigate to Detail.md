# US-AV3-002-002 — Preview Village Quick-Info Drawer and Navigate to Detail

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-002-002` |
| **Parent PRD** | [PRD-AV3-002 - Interactive Craft Village Map](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map.md) |
| **REQ / Jira** | `REQ_06` / `AV-13` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `US-AV3-002-001`, `PRD-AV3-001` (`REQ_07` / `AV-14` Craft Village Detail) |

---

## 1. User Story

> **As a** user,  
> **I want to** click on a craft village marker to see a quick-info popup/drawer and click `"View Details"`,  
> **So that** I can preview key trip information and jump straight to the full craft village detail page.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Required Preview Fields | Clicking a marker MUST display: `Village Name`, `Region`, `Province/City`, `Thumbnail`, `Suggested Cost / Duration`, and a **`"View Details"`** (*Xem chi tiết*) button. |
| **BR-02** | Active Marker Highlight | The selected marker is visually highlighted on the map while its quick-info popup/drawer is open. |
| **BR-03** | Graceful Missing Metadata | If `estimated_cost` or `suggested_duration` is null/empty, render `"Đang cập nhật"` cleanly without crashing. |
| **BR-04** | Non-Commercial Compliance | `Suggested Cost` is strictly informational trip-planning metadata—no cart or booking CTA in the drawer. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — Open Quick-Info Popup/Drawer on Marker Click
- **Given** craft village markers are displayed on the map
- **When** I click a marker
- **Then** the marker becomes highlighted and a quick-info popup/drawer opens displaying `Village Name`, `Region`, `Province/City`, `Thumbnail`, `Suggested Cost / Duration`, and the **`"View Details"`** button.

### AC-2: Happy Path — Navigate to Craft Village Detail Page
- **Given** the quick-info popup/drawer is open for a craft village
- **When** I click **`"View Details"`**
- **Then** the app navigates to that craft village's detail page (`PRD-AV3-001` / `/villages/:slug`).

### AC-3: Switch Between Markers & Dismiss Drawer
- **Given** a quick-info popup/drawer is already open
- **When** I click a different marker, the drawer updates immediately to the newly selected village; when I tap outside or close the drawer, it dismisses cleanly without resetting my map zoom/pan position.

### AC-4: Missing Optional Cost/Duration Metadata
- **Given** a village record has null `estimated_cost` or `suggested_duration`
- **When** I click its marker
- **Then** the quick-info drawer still opens cleanly and displays `"Đang cập nhật"` for the missing metadata.
