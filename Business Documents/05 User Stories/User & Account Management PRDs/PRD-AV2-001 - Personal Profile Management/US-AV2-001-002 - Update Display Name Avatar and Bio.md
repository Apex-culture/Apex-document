# US-AV2-001-002 — Update Display Name, Avatar, and Bio

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV2-001-002` |
| **Parent PRD** | [PRD-AV2-001 - Personal Profile Management](../../../04%20Epics%20-%20PRD/User%20%26%20Account%20Management%20PRDs/PRD-AV2-001%20-%20Personal%20Profile%20Management.md) |
| **REQ / Jira** | `REQ_03` / `AV-10` (Epic `AV-2`: User & Account Management — Sprint 1) |
| **Priority** | P1 (**Should**) |
| **Target Roles** | `Member`, `Artisan` |
| **Owner** | NA — Nguyễn Thị Ngọc Anh |
| **Dependencies** | `US-AV2-001-001` (View Personal Profile), `REQ_02` (JWT Auth) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** edit my display name, avatar, and short bio and click `"Save Changes"`,  
> **So that** my profile information stays accurate and up to date in the database.

---

## 2. Preconditions & Entry Points

- User is authenticated (`MEMBER`, `ARTISAN`, or `ADMIN`) with `users.status === 'ACTIVE'`.
- User is on `"Personal Profile"` (`US-AV2-001-001`) and opens the inline/modal profile editor.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Editable Fields | Only `Display Name` (`full_name`), `Avatar` (`avatar_url`), and `Short Bio` (`bio`) are editable here. `email`, `role`, and `is_verified_artisan` MUST be read-only. |
| **BR-02** | Display Name Validation | `full_name` is required, trimmed, `2..80` characters. |
| **BR-03** | Short Bio Validation | `bio` is optional, trimmed, max `300` characters (`BIO_MAX_LENGTH = 300`), with a live `N/300` character counter. |
| **BR-04** | Avatar Upload / URL | `avatar_url` accepts valid image formats (`JPG`, `PNG`, `WEBP`) within max upload size (e.g., `<= 5MB`). |
| **BR-05** | Strict Ownership | Updates apply strictly to `currentUser.id` (`req.user.sub`); users can never edit another user's profile (`403 FORBIDDEN`) or self-assign `ARTISAN` / `ADMIN` role. |
| **BR-06** | Unsaved Changes Guard | If no fields changed, **`"Save Changes"`** (*Lưu thay đổi*) is disabled; cancelling discards unsaved edits cleanly. |

---

## 4. User Flows

### 4.1. Happy Path — Update Profile & Save Changes
1. User taps **`"Edit Profile"`** on `"Personal Profile"`.
2. Edit form/modal opens pre-filled with current `Display Name`, `Avatar` preview, and `Short Bio` (`N/300` counter).
3. User updates Display Name, selects/uploads a new Avatar, and/or edits Short Bio.
4. User clicks **`"Save Changes"`** (*Lưu thay đổi*).
5. Button enters disabled loading state while persisting changes to the database.
6. On success, edit mode closes, `"Personal Profile"` and top-right header reflect the new Name/Avatar immediately, and a success toast **`"Cập nhật hồ sơ thành công"`** (*Profile updated successfully*) appears.

### 4.2. Alternate Flow — Cancel Edit
1. User modifies fields in the edit form, then taps **`"Hủy"`** (*Cancel*).
2. Form closes and restores original saved profile values with zero database updates.

### 4.3. Error Flows
- **Validation Error (`400 VALIDATION_ERROR`):** Blank Display Name, Name `< 2` chars, Bio `> 300` chars, or invalid image file shows inline error text in `#C0392B` and blocks submission.
- **Session Expired / Account Locked (`401` / `403`):** Prompts user to re-authenticate.
- **Network / Server Error (`5xx`):** Preserves unsaved form values so the user can retry without retyping, and displays an error toast.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Form Container (`zIndex: 30` if modal):** `#FFFDF5` card, `16px` radius, `1px #E6DEC5` border, `shadows.soft`.
- **Input Fields:** `#FAF6E9` fill, `12px` radius, `#17634B` focus border, `Inter 15px Regular #1F2937`; error border & helper text in `#C0392B`.
- **Avatar Picker:** Circular `80×80px` preview with `#D6B85A` thin accent ring and camera overlay badge.
- **Action Buttons:** **`"Hủy"`** Secondary Button (`#FFFDF5`, `#E6DEC5` border) and **`"Save Changes"`** Primary Button (`#17634B`, pill radius `9999`, `#FFFDF5` text).

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Save Valid Profile Changes):**  
   **Given** a logged-in `Member` or `Artisan` editing their profile,  
   **When** they enter a valid Display Name (`2..80` chars), valid Avatar, and Short Bio (`<= 300` chars) and click **`"Save Changes"`**,  
   **Then** the database updates the user record, the UI refreshes immediately with the new info, and a success message is displayed.

2. **AC-02 (Validation Error on Invalid Input):**  
   **Given** the user clears Display Name or exceeds `300` characters in Short Bio,  
   **When** they click **`"Save Changes"`**,  
   **Then** submission is blocked and inline validation errors appear while preserving entered text.

3. **AC-03 (Cancel Discards Changes):**  
   **Given** the user modifies profile fields in edit mode,  
   **When** they click `"Hủy"` (*Cancel*),  
   **Then** no update is persisted and the profile displays the previously saved values.

4. **AC-04 (Ownership & Role Protection):**  
   **Given** a user attempts to update another user's profile or inject `role: 'ARTISAN'` / `is_verified_artisan: true`,  
   **When** evaluated by backend authorization,  
   **Then** the request is rejected (`403` / ignored fields) and neither ownership nor role is altered.

5. **AC-05 (Persistence Across Reload):**  
   **Given** profile updates succeeded,  
   **When** the user reloads the app or re-logs in,  
   **Then** the updated Display Name, Avatar, and Bio remain persisted.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-PRF-06` | `Member` updates Display Name & Bio and clicks `"Save Changes"` | DB updated, success toast shown, changes persist on reload |
| `TC-PRF-07` | `Artisan` uploads valid Avatar (`JPG/PNG <= 5MB`) and saves | New avatar renders in Profile and top-right header |
| `TC-PRF-08` | User submits blank Display Name or Bio `> 300` chars | `"Save Changes"` blocked / `400` inline validation error |
| `TC-PRF-09` | User uploads unsupported file format (`.exe` / `.pdf`) | Validation error shown; upload rejected |
| `TC-PRF-10` | User taps `"Hủy"` after editing fields | Changes discarded; original values restored |
| `TC-PRF-11` | `Member` attempts to tamper `role` or another user's `id` | `403 FORBIDDEN` / role remains `MEMBER` |
