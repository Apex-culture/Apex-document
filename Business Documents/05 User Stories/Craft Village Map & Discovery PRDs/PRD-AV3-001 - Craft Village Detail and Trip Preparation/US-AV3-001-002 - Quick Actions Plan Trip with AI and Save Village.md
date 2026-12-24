# US-AV3-001-002 — Quick Actions Plan Trip with AI and Save Village

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-002` |
| **Parent PRD** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest` *(Prompted to log in for Save Village)*, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `REQ_12` / `AV-19` (`US-AV4-002-002` Unified Bookmark), `REQ_14`–`REQ_15` (AI Trip Planner), `REQ_02` / `AV-9` (Login) |

---

## 1. User Story

> **As a** user viewing a Craft Village Detail page,  
> **I want to** tap **"Plan Trip with AI"** to launch the AI Chatbot with this village's context pre-loaded, or **"Save Village"** to bookmark it for later,  
> **So that** I can quickly turn discovery into a personalized itinerary or save favorite destinations to my profile.

---

## 2. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Quick-Action Placement | Display **`"Plan Trip with AI"`** and **`"Save Village"`** prominently on the Craft Village Detail page (minimum `44×44px` touch target). |
| **BR-02** | AI Context Handoff | Clicking **`"Plan Trip with AI"`** opens the AI Chatbot pre-loaded with this village's context: `{ village_id, slug, name, address, region, opening_hours, suggested_duration, estimated_cost, hands_on_activities }`. |
| **BR-03** | Unified Save Village | **`"Save Village"`** reuses the unified Bookmark system (`REQ_12` / `US-AV4-002-002`) so saved villages automatically appear in Profile tab **`'Đã lưu'`** (`REQ_03`). |
| **BR-04** | Guest Login Prompt | An unauthenticated **`Guest`** clicking **`"Save Village"`** MUST NOT trigger a mutation API call; show a Login Prompt modal redirecting to Login (`REQ_02`) with `returnUrl`. |
| **BR-05** | Optimistic Toggle & Rollback | For authenticated users, toggle saved state immediately and reconcile with the server response; on error (`5xx`, `401`, `403 ACCOUNT_LOCKED`, `404`), roll back and show a toast. |

---

## 3. Acceptance Criteria (Given – When – Then)

### AC-1: Happy Path — "Plan Trip with AI"
- **Given** a user is viewing a `PUBLISHED` Craft Village Detail page
- **When** the user clicks **"Plan Trip with AI"**
- **Then** the AI Chatbot opens with the current village's context pre-loaded so the user can immediately request an itinerary without re-typing the village name or details.

### AC-2: Happy Path — "Save Village" (Authenticated)
- **Given** a logged-in `Member`, `Artisan`, or `Admin` is viewing a `PUBLISHED` Craft Village Detail page
- **When** the user clicks **"Save Village"** (or clicks again to unsave)
- **Then** the bookmark toggles cleanly via the unified Bookmark API, the button reflects the updated state (`Saved` / `Save Village`), and the village stays synced with Profile tab `'Đã lưu'`.

### AC-3: Guest Clicks "Save Village"
- **Given** an unauthenticated `Guest` is viewing a Craft Village Detail page
- **When** the Guest clicks **"Save Village"**
- **Then** a Login Prompt modal appears (`"Đăng nhập để lưu làng nghề"`), no mutation request is fired, and the button remains unsaved.

### AC-4: Save API Error Rollback
- **Given** an authenticated user clicks **"Save Village"** and the API fails
- **When** the error response returns
- **Then** the button state rolls back to its previous value and an error toast is displayed.

---

## 4. UI / UX States

- **Loading (Save toggle):** Disable button briefly during in-flight request to prevent duplicate toggles.
- **Loaded:** Clear primary CTA **`"Plan Trip with AI"`** (`#17634B` jade fill) and secondary toggle **`"Save Village"`** (outline / filled icon state).
- **Error:** Toast feedback on failed save/unsave; fallback notice if AI Chatbot route is unavailable.

---

## 5. Technical Contract

- **Bookmark Toggle:** Aligned with `PRD-AV4-002` (`REQ_12` / `US-AV4-002-002`) — `POST /api/v1/bookmarks/toggle` *(or current backend `/api/v1/explorer/saved/villages/:villageId` — to be finalized during `/speckit-plan`)*.
- **AI Handoff Payload:** `{ village_id, slug, name, address, region, opening_hours, suggested_duration, estimated_cost, hands_on_activities }`.
