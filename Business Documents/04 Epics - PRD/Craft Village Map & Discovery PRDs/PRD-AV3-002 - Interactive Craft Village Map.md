# PRD-AV3-002 — Interactive Craft Village Map

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV3-002` |
| **Epic** | `AV-3` — Craft Village Map & Discovery |
| **Requirement / Jira** | `REQ_06` / `AV-13` — *"As a user, I want to view an interactive map showing traditional craft villages nationwide and click on markers to preview details before navigating to the full detail page."* |
| **Priority / Sprint** | **Must** — Sprint 1 |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Aligned with 20-REQ / 3-Role Team Scope & `PRD-AV3-001`) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + Interactive Map UI) |

---

## 1. Business Objective & Problem Statement

Cultural travelers and students want to see where Vietnam's traditional craft villages are located geographically (North – Central – South) rather than reading plain text lists alone. Providing an interactive map with clickable markers and a quick-preview card reduces friction when discovering nearby villages and jumping to full trip-preparation details.

**Goal:** Deliver an **Interactive Craft Village Map** that:
- Displays a map of Vietnam with markers placed at the coordinates (`Latitude`, `Longitude` / `map_pos`) of **approved (`PUBLISHED`)** craft villages.
- Supports smooth zooming and panning across the map.
- Opens a quick-info popup/drawer when clicking a marker, showing: `Village Name`, `Region`, `Province/City`, `Thumbnail`, `Suggested Cost / Duration`, and a **`"View Details"`** button.
- Navigates directly to the Craft Village Detail page (`PRD-AV3-001`) when clicking **`"View Details"`**.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_06` / `AV-13`)
- Render Vietnam map with markers for all `PUBLISHED` craft villages that have valid coordinates (`lat`, `lng` / `map_pos`).
- Smooth zoom in/out and pan gestures across the map canvas.
- Marker selection state + quick-info popup/drawer displaying:
  - `Village Name`
  - `Region` (`Miền Bắc` / `Miền Trung` / `Miền Nam`)
  - `Province / City`
  - `Thumbnail` image
  - `Suggested Cost / Duration`
  - **`"View Details"`** (*Xem chi tiết*) CTA button
- Clicking **`"View Details"`** navigates to `PRD-AV3-001` (`/villages/:slug`).
- Synchronizes with `REQ_04` (Keyword Search) and `REQ_05` (Region & Craft Type Filter + auto-pan/zoom).

### 2.2. Out-of-Scope
- Turn-by-turn GPS navigation inside the app.
- Offline vector map tile downloads.
- Commercial tour booking or ticket purchase from the map drawer.

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| View Interactive Map & markers (`PUBLISHED`) | ✅ | ✅ | ✅ | ✅ |
| Zoom & pan across the map | ✅ | ✅ | ✅ | ✅ |
| Click marker to open quick-info popup/drawer | ✅ | ✅ | ✅ | ✅ |
| Click `"View Details"` to open Village Detail (`PRD-AV3-001`) | ✅ | ✅ | ✅ | ✅ |
| View `DRAFT` / soft-hidden villages on public map | ❌ | ❌ | ❌ | ❌ *(Via CMS `REQ_17`)* |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User opens Interactive Map screen"] --> B["GET /api/v1/villages?status=PUBLISHED (optionalAuth)"]
    B --> C{"Data loaded?"}
    C -- "Error" --> E["Show Error State with Retry"]
    C -- "Empty" --> EMP["Show Empty State ('Clear Filters' CTA)"]
    C -- "Success" --> M["Render Vietnam Map + Markers at (Lat, Lng)<br/>Enable smooth zoom & pan"]
    M --> K["User taps a Marker"]
    K --> P["Open Quick-Info Popup/Drawer:<br/>Name, Region, Province/City, Thumbnail,<br/>Suggested Cost/Duration, 'View Details' button"]
    P --> V["User clicks 'View Details'"]
    V --> D["Navigate to Craft Village Detail (PRD-AV3-001)"]
```

---

## 5. Data Model Specification (`craft_villages`)

Fields returned by the map projection (`GET /api/v1/villages`):
- `id`, `slug`, `name`, `region`, `province`, `district`, `category`
- `lat: Float`, `lng: Float` *(plus `map_pos: { x, y }` for stylized heritage map fallback)*
- `hero_image` *(Thumbnail)*
- `suggested_duration: String?`, `estimated_cost: String?`
- `is_verified: Boolean`, `status: 'PUBLISHED'`

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Endpoint | Auth | Purpose |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/villages` | `optionalAuth` | Fetch `PUBLISHED` craft villages with coordinates (`lat`, `lng`), region, thumbnail, and suggested cost/duration; supports `q`, `region`, `category` query params. |
