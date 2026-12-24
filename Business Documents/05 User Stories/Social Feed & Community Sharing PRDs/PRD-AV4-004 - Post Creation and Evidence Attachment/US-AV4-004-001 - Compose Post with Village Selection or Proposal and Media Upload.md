# US-AV4-004-001 — Compose Post with Village Selection or Proposal and Media Upload

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-004-001` |
| **Parent PRD** | [PRD-AV4-004 - Post Creation and Evidence Attachment](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment.md) |
| **REQ / Jira** | `REQ_09` / `AV-16` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | TT |
| **Dependencies** | `REQ_02` / `AV-9` (Login/JWT), `REQ_04`–`REQ_06` (`craft_villages` list), `AV-29`–`AV-30` (BE Base & FE `HttpService`) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** open the `'Tạo bài viết mới'` form, enter a title and content, link an existing craft village (or propose a new craft village with its region), and upload photos/videos,  
> **So that** I can share rich, location-tagged cultural experiences with the Apex Culture community.

---

## 2. Preconditions & Entry Points

- **Entry Point:** User taps `'Tạo bài viết mới'` from the Social Feed header (`REQ_08`), Craft Village Detail (`REQ_07`), or Profile `'Bài viết của tôi'` (`REQ_10`).
- **Auth Context:** Requires valid active JWT (`requireAuth`). Guests clicking `'Tạo bài viết mới'` are redirected to Login (`REQ_02`) with `returnUrl=/posts/new`.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Required Core Fields | The post composer displays: `Tiêu đề` (`title`), `Làng nghề liên quan` (selector or propose-new toggle), `Nội dung` (`content`), and `Ảnh / Video` uploader (`media[]`). |
| **BR-02** | Village Mutual Exclusivity | A post MUST link to **either** an existing `ACTIVE` craft village (`village_id`) **or** a proposed new village (`proposed_village_name` + `proposed_village_region` in `NORTH | CENTRAL | SOUTH`, optional `proposed_village_province`) — never both simultaneously on submit. |
| **BR-03** | Title & Content Bounds | Trim whitespace before validation. On submit (`PENDING`): `title` `5..200` chars; `content` `20..10,000` chars. On draft (`DRAFT`): `title` min `1` char (max `200`). |
| **BR-04** | Media Constraints | Support up to `10` images (`JPG`, `PNG`, `WEBP`, <= `10 MB` each) and/or `1` video (`MP4`, `MOV`, <= `50 MB`). Each uploaded item can carry an optional `caption` (`<= 250` chars) and `sort_order`. |
| **BR-05** | Upload Resilience | Invalid file type or oversized file is rejected client-side immediately with a clear Vietnamese message before calling `POST /api/v1/media/upload`. Users can preview, reorder, and remove uploaded media before saving. |
| **BR-06** | Unsaved Changes Guard | If the user has typed content or uploaded media and attempts to navigate away, prompt a confirmation dialog (`"Bạn có muốn lưu nháp trước khi rời khỏi trang?"`). |

---

## 4. User Flows

### 4.1. Happy Path — Existing Craft Village + Photos
1. Logged-in user taps `'Tạo bài viết mới'`.
2. User enters `Tiêu đề` (e.g., `"Một ngày tự tay chuốt gốm tại làng gốm Bát Tràng"`).
3. User searches and selects `"Làng gốm Bát Tràng"` from the `Làng nghề liên quan` dropdown (`GET /api/v1/villages?status=ACTIVE&search=Bát Tràng`).
4. User writes the experience story in `Nội dung`.
5. User selects 3 photos from their device; frontend uploads each via `POST /api/v1/media/upload`, displays progress bars, and renders thumbnail previews with remove (`×`) buttons.

### 4.2. Alternate Flow — Propose New Craft Village
1. User searches the village dropdown and does not find their village.
2. User selects **`"+ Đề xuất làng nghề mới"`**.
3. Form reveals: `Tên làng nghề đề xuất` (required), `Tỉnh / Thành phố` (optional/recommended), and `Vùng miền` (`Miền Bắc` / `Miền Trung` / `Miền Nam` -> `NORTH` / `CENTRAL` / `SOUTH`, required).
4. `village_id` is cleared automatically while proposed fields are populated.

### 4.3. Error Flows
- **Unsupported Media / Oversize:** Toast/inline error `"Ảnh vượt quá 10MB hoặc không đúng định dạng (JPG, PNG, WEBP)."` and file is not added.
- **Upload Network Failure:** Thumbnail shows failed badge with `'Thử lại'` retry button without clearing the rest of the form.
- **Guest Access:** Redirects to Login (`REQ_02`) with `returnUrl`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Surface:** `#FFFDF5` form card on `#FAF6E9` canvas, `1px #E6DEC5` border, `16px` radius.
- **Typography:** Page title in `Playfair Display 24px SemiBold #183F32`; field labels in `Inter 14px Medium #183F32`.
- **4 Required UI States:**
  - **Loading:** Skeleton for village selector dropdown while fetching; per-media upload progress bar.
  - **Loaded:** Interactive composer with live character counters and media preview grid.
  - **Empty (Media):** Dashed dropzone `"Tải ảnh hoặc video thực tế về làng nghề (tối đa 10 ảnh, 1 video)"`.
  - **Error:** Inline `#C0392B` field errors + retryable upload error state.

---

## 6. Technical Contract (Backend & Frontend)

- **Village Search:** `GET /api/v1/villages?status=ACTIVE&search=:keyword` (`optionalAuth`)
- **Media Upload:** `POST /api/v1/media/upload` (`requireAuth`, `multipart/form-data`)
  - Returns: `{ "success": true, "data": { "url": "https://...", "media_type": "IMAGE" | "VIDEO", "size_bytes": 1245120 } }`
- **Payload Fields Passed to `POST /api/v1/posts`:**
  ```json
  {
    "title": "Một ngày tự tay chuốt gốm tại làng gốm Bát Tràng",
    "village_id": "550e8400-e29b-41d4-a716-446655440000",
    "proposed_village_name": null,
    "proposed_village_province": null,
    "proposed_village_region": null,
    "content": "Trải nghiệm thực tế tại xưởng gốm truyền thống...",
    "media": [
      { "media_type": "IMAGE", "url": "https://cdn.apex.vn/posts/1.webp", "caption": "Bàn xoay gốm", "sort_order": 0 }
    ]
  }
  ```

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Select Existing Village & Upload Media):**  
   **Given** a logged-in `Member` or `Artisan` on `'Tạo bài viết mới'`,  
   **When** they enter a valid title, select an active village, write content, and upload 2 valid `JPG` images,  
   **Then** both images upload with preview thumbnails and all form fields are ready for draft/submission.

2. **AC-02 (Propose New Village with Region):**  
   **Given** the user's craft village is not in the dropdown,  
   **When** they toggle `"+ Đề xuất làng nghề mới"` and fill `proposed_village_name` + `proposed_village_region` (`CENTRAL`),  
   **Then** `village_id` is set to `null` and the proposed village fields are validated and included in the payload.

3. **AC-03 (Media File Validation):**  
   **Given** the user attempts to upload a `15 MB` image or `.exe` file,  
   **When** selected in the uploader,  
   **Then** the client blocks the upload and displays a clear Vietnamese validation error.

4. **AC-04 (Guest Protection):**  
   **Given** an unauthenticated `Guest`,  
   **When** they click `'Tạo bài viết mới'` or navigate to `/posts/new`,  
   **Then** they are redirected to Login (`REQ_02`) with `returnUrl`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-POST-01` | Logged-in user composes post with existing village + 3 photos | Dropdown resolves village; 3 photos preview and bind to `media[]` |
| `TC-POST-02` | User proposes new village without selecting `Region` | Inline error requires `Vùng miền` (`NORTH`/`CENTRAL`/`SOUTH`) |
| `TC-POST-03` | Upload > `10 MB` image or unsupported MIME type | Blocked client-side with Vietnamese error toast |
| `TC-POST-04` | Remove uploaded photo from preview grid | Photo removed from `media[]` and `sort_order` re-indexed |
| `TC-POST-05` | Guest navigates directly to `/posts/new` | Redirected to Login with `returnUrl=/posts/new` |
