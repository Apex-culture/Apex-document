# US-AV4-004-003 — Save Draft or Submit Post for Moderation

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-004-003` |
| **Parent PRD** | [PRD-AV4-004 - Post Creation and Evidence Attachment](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment.md) |
| **REQ / Jira** | `REQ_09` / `AV-16` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | TT |
| **Dependencies** | `US-AV4-004-001`, `US-AV4-004-002`, `REQ_01`/`REQ_16` (Verified Artisan status), `REQ_10` (Profile `'Bài viết của tôi'`), `REQ_18` (Admin CMS Moderation) |

---

## 1. User Story

> **As a** `Member` or `Artisan`,  
> **I want to** either save my post as a draft (`'Lưu nháp'`) or submit it for moderation (`'Gửi duyệt'`),  
> **So that** I can finish incomplete posts later or send completed posts into review and track their `'Chờ duyệt'` status in my profile.

---

## 2. Preconditions & Entry Points

- **Entry Point:** Action bar at the bottom of `'Tạo bài viết mới'` containing two buttons: **`'Lưu nháp'`** (secondary) and **`'Gửi duyệt'`** (primary `#17634B`).
- **Auth Context:** Active authenticated user (`requireAuth`, `users.is_active === true`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Save Draft (`DRAFT`) | Clicking **`'Lưu nháp'`** sends `action: 'DRAFT'`. Requires at least a non-empty `title` (`1..200` chars); village, content, media, and evidences may be partial. Saved with `posts.status = 'DRAFT'` and NEVER shown on public feed or Admin moderation queue. |
| **BR-02** | Submit for Review (`PENDING`) | Clicking **`'Gửi duyệt'`** sends `action: 'SUBMIT'`. Requires full validation: `title` (`5..200`), `content` (`20..10,000`), and either valid `ACTIVE` `village_id` OR (`proposed_village_name` + `proposed_village_region`). Saved with `posts.status = 'PENDING'`. |
| **BR-03** | Verified Artisan Priority | If the submitting author has `role === 'ARTISAN'` and `artisan_profiles.verification_status === 'APPROVED'`, the backend flags the post for **prioritized fast-track moderation** (`is_priority_moderation = true` in response / CMS queue `REQ_18`). |
| **BR-04** | Atomic Persistence | `posts`, `post_media[]`, and `post_evidences[]` MUST be created atomically inside a single `prisma.$transaction`. If any child insert fails, roll back completely. |
| **BR-05** | Post-Submit UX | On `201 Created`: show success toast (`"Bài viết đã được gửi duyệt!"` or `"Đã lưu bản nháp!"`) and navigate the user to Profile -> **`'Bài viết của tôi'`** where the new post appears at the top with badge **`'Chờ duyệt'`** (or `'Bản nháp'`). |
| **BR-06** | Double-Submit & Account Lock | Disable both `'Lưu nháp'` and `'Gửi duyệt'` while the request is in flight. Locked accounts (`is_active === false`) receive `403 ACCOUNT_LOCKED`. |

---

## 4. User Flows

### 4.1. Happy Path — Submit for Moderation (`'Gửi duyệt'`)
1. User completes title, village, content, photos, and evidence, then clicks **`'Gửi duyệt'`**.
2. Frontend validates all required fields and sends `POST /api/v1/posts` with `action: "SUBMIT"`.
3. Backend validates JWT + active status + Zod schema + verifies `village_id` exists & `status = 'ACTIVE'` (if provided).
4. Backend executes `prisma.$transaction` inserting `Post` (`status: 'PENDING'`), `PostMedia[]`, and `PostEvidence[]`.
5. Backend returns `201 Created` with the created post object (including `status: 'PENDING'` and `priority_moderation: true/false`).
6. Frontend displays toast `"Bài viết đã được gửi duyệt"` and navigates to Profile `'Bài viết của tôi'`, showing the post with badge **`'Chờ duyệt'`**.

### 4.2. Alternate Flow — Save Draft (`'Lưu nháp'`)
1. User enters a title and partial text, then clicks **`'Lưu nháp'`**.
2. Frontend sends `POST /api/v1/posts` with `action: "DRAFT"`.
3. Backend persists with `status = 'DRAFT'` and returns `201 Created`.
4. User sees toast `"Đã lưu bản nháp"` and finds the post in Profile `'Bài viết của tôi'` with badge **`'Bản nháp'`**.

### 4.3. Error Flows
- **Validation Error (`400 VALIDATION_ERROR`):** Inline field errors highlight missing/invalid inputs; form data is preserved.
- **Invalid Village ID (`404 NOT_FOUND`):** Toast `"Làng nghề đã chọn không còn khả dụng. Vui lòng chọn lại."`.
- **Network / `500` Error:** Form content and uploaded media URLs are retained; buttons re-enable so user can retry without losing work.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Action Bar:** Sticky bottom bar on mobile / footer bar on desktop with `'Lưu nháp'` (outline `#17634B`) and `'Gửi duyệt'` (solid `#17634B`, white text, min `44×44px`).
- **Status Badges in Profile `'Bài viết của tôi'`:**
  - `'Chờ duyệt'` (`PENDING`): `#FEF3C7` background, `#92400E` text.
  - `'Bản nháp'` (`DRAFT`): `#F3F4F6` background, `#374151` text.
- **4 Required UI States:**
  - **Loading:** Button spinner + disabled inputs during `POST`.
  - **Loaded:** Success toast + redirect to `'Bài viết của tôi'`.
  - **Empty:** N/A (new composer).
  - **Error:** Non-destructive error banner/toast preserving all form state.

---

## 6. Technical Contract (Backend & Frontend)

### `POST /api/v1/posts`
- **Auth:** `requireAuth`
- **Request Body:**
  ```json
  {
    "action": "SUBMIT",
    "title": "Một ngày tự tay chuốt gốm tại làng gốm Bát Tràng",
    "village_id": "550e8400-e29b-41d4-a716-446655440000",
    "content": "Trải nghiệm thực tế tại xưởng gốm truyền thống...",
    "media": [
      { "media_type": "IMAGE", "url": "https://cdn.apex.vn/posts/1.webp", "caption": "Bàn xoay gốm", "sort_order": 0 }
    ],
    "evidences": [
      { "title": "Nghệ nhân Nguyễn Văn An", "source_url": "https://cdn.apex.vn/evidence/1.webp", "description": "Ảnh chụp thực tế" }
    ]
  }
  ```
- **Success Response (`201 Created`):**
  ```json
  {
    "success": true,
    "data": {
      "post": {
        "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
        "title": "Một ngày tự tay chuốt gốm tại làng gốm Bát Tràng",
        "status": "PENDING",
        "priority_moderation": true,
        "village_id": "550e8400-e29b-41d4-a716-446655440000",
        "media_count": 1,
        "evidences_count": 1,
        "created_at": "2026-12-24T04:00:00.000Z"
      }
    }
  }
  ```
- **Error Responses:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `403 ACCOUNT_LOCKED`, `404 VILLAGE_NOT_FOUND`, `429 RATE_LIMITED`.

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Submit Valid Post -> `'Chờ duyệt'`):**  
   **Given** a logged-in `Member` with all valid required fields,  
   **When** they click `'Gửi duyệt'`,  
   **Then** `POST /api/v1/posts` returns `201 Created`, persists `posts` (`status = 'PENDING'`), `post_media`, and `post_evidences`, and Profile `'Bài viết của tôi'` displays the post with status **`'Chờ duyệt'`**.

2. **AC-02 (Save Draft -> `'Bản nháp'`):**  
   **Given** a logged-in user with only a title and partial content,  
   **When** they click `'Lưu nháp'`,  
   **Then** the post is saved with `status = 'DRAFT'` and does NOT appear on the public feed or Admin moderation queue.

3. **AC-03 (Verified Artisan Priority Moderation):**  
   **Given** an `ARTISAN` with `verification_status === 'APPROVED'`,  
   **When** they click `'Gửi duyệt'`,  
   **Then** the created `PENDING` post is flagged `priority_moderation: true` for expedited Admin review (`REQ_18`).

4. **AC-04 (Validation Rejection on Submit):**  
   **Given** a user clicks `'Gửi duyệt'` with missing village (and no proposed village) or content `< 20` characters,  
   **When** submitted,  
   **Then** both FE and BE reject with `400 VALIDATION_ERROR` and preserve typed inputs.

5. **AC-05 (Unauthorized / Locked Account):**  
   **Given** a request without JWT or from a locked user,  
   **When** calling `POST /api/v1/posts`,  
   **Then** backend rejects with `401 UNAUTHORIZED` or `403 ACCOUNT_LOCKED`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-SUB-01` | `Member` submits complete post with media + evidence | `201 Created`, `status = 'PENDING'`, appears as `'Chờ duyệt'` in Profile |
| `TC-SUB-02` | Verified `Artisan` submits complete post | `201 Created`, `status = 'PENDING'`, `priority_moderation = true` |
| `TC-SUB-03` | Save draft with title only | `201 Created`, `status = 'DRAFT'`, hidden from public feed |
| `TC-SUB-04` | Submit without village and without proposed village | `400 VALIDATION_ERROR`, form state preserved |
| `TC-SUB-05` | Rapid double-click on `'Gửi duyệt'` | Single `POST` sent; duplicate post not created |
| `TC-SUB-06` | Locked account attempts `POST /api/v1/posts` | `403 ACCOUNT_LOCKED` |
