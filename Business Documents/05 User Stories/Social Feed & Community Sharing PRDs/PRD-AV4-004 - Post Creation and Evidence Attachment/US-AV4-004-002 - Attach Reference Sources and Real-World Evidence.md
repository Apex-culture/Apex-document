# US-AV4-004-002 — Attach Reference Sources and Real-World Evidence

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-004-002` |
| **Parent PRD** | [PRD-AV4-004 - Post Creation and Evidence Attachment](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment.md) |
| **REQ / Jira** | `REQ_09` / `AV-16` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` |
| **Owner** | TT |
| **Dependencies** | `US-AV4-004-001` (Post Composer), `REQ_18` (Admin Post Moderation & `'Đã xác thực'` Badge) |

---

## 1. User Story

> **As a** `Member` or `Artisan` creating a craft village post,  
> **I want to** attach `'Nguồn tham khảo / Minh chứng thực tế'` (real-world photos, interviewed artisan's name, or reference document links),  
> **So that** Admins can verify the cultural and factual accuracy of my post during moderation.

---

## 2. Preconditions & Entry Points

- **Entry Point:** Inside the `'Tạo bài viết mới'` composer form (`US-AV4-004-001`), under the dedicated section **`'Nguồn tham khảo / Minh chứng thực tế'`**.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Supported Evidence Types | Users can add 1 to `5` evidence entries (`post_evidences`). Each entry supports: (1) **Ảnh chụp thực tế** (uploaded evidence photo URL), (2) **Tên nghệ nhân phỏng vấn / nguồn trực tiếp** (`title` + optional `description`), and/or (3) **Link tài liệu tham khảo** (`source_url` starting with `http://` or `https://`). |
| **BR-02** | Per-Item Validation | Every added evidence item MUST have a non-empty `title` (`2..200` chars, e.g., `"Nghệ nhân Trần Văn Bảy - Xưởng gốm Thanh Hà"` or `"Ảnh chụp biển hiệu làng nghề"`). If `source_url` is provided, it MUST be a valid `http(s)://` URL. Optional `description` max `500` chars. |
| **BR-03** | Dynamic Add / Remove | Users can click `"+ Thêm nguồn minh chứng"` to add multiple items (up to `5`) and click `"Xóa"` on any item to remove it before saving. |
| **BR-04** | Persistence Mapping | Each evidence item is stored in `post_evidences` (`post_id`, `title`, `source_url`, `description`) inside the same transaction as `posts`. |
| **BR-05** | Moderation Visibility | Attached `post_evidences` are surfaced in the Admin CMS moderation drawer (`REQ_18`) so Admins can inspect proof and decide whether to approve and grant the `'Đã xác thực'` badge. |
| **BR-06** | Privacy & Safety | Sanitize URLs (reject `javascript:` or non-HTTP schemes). Remind users not to enter private phone numbers or ID card numbers in evidence descriptions (Decree 13/2023/ND-CP). |

---

## 4. User Flows

### 4.1. Happy Path — Attach Artisan Interview + Document Link
1. Inside `'Tạo bài viết mới'`, user scrolls to **`'Nguồn tham khảo / Minh chứng thực tế'`**.
2. User clicks `"+ Thêm nguồn minh chứng"`.
3. User enters `Tiêu đề / Tên nghệ nhân`: `"Phỏng vấn Nghệ nhân Nguyễn Văn An (Làng lụa Vạn Phúc)"`, adds `Mô tả ngắn`: `"Phỏng vấn trực tiếp ngày 20/12/2026 tại xưởng dệt gia đình"`.
4. User clicks `"+ Thêm nguồn minh chứng"` again, enters `Tiêu đề`: `"Tài liệu lịch sử làng lụa Vạn Phúc"`, and pastes `Link tài liệu`: `"https://vanphuc.gov.vn/lich-su-lang-nghe"`.
5. Optionally, user uploads a real-world proof photo (stored via `POST /api/v1/media/upload` and attached as `source_url`).

### 4.2. Error Flows
- **Invalid URL:** Typing `"htp://bad-link"` or `"javascript:alert(1)"` shows inline error `"Đường dẫn tài liệu phải bắt đầu bằng http:// hoặc https://."`.
- **Empty Title on Added Row:** Trying to submit with a blank evidence row highlights `Tiêu đề / Nguồn minh chứng` as required (or user removes the unused row).

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Section Container:** Distinct subtle parchment block (`#F6F1E0` tint, `1px #D6B85A` accent border) with info tooltip: *"Đính kèm ảnh chụp thực tế, tên nghệ nhân phỏng vấn hoặc link tài liệu giúp Admin kiểm chứng nhanh và gắn nhãn 'Đã xác thực'."*
- **4 Required UI States:**
  - **Loading:** Spinner while uploading an evidence photo.
  - **Loaded:** List of editable evidence cards with `+ Thêm nguồn minh chứng` button (disabled at 5/5).
  - **Empty:** Helper card with CTA `"+ Thêm nguồn minh chứng"` showing the 3 supported proof examples.
  - **Error:** Inline `#C0392B` validation message per evidence card.

---

## 6. Technical Contract (Backend & Frontend)

- **Zod Schema (`postEvidenceSchema`):**
  ```ts
  export const postEvidenceSchema = z.object({
    title: z.string().trim().min(2, 'Vui lòng nhập tên nguồn hoặc tên nghệ nhân (tối thiểu 2 ký tự).').max(200),
    source_url: z
      .string()
      .trim()
      .url('Đường dẫn minh chứng không hợp lệ.')
      .refine((v) => /^https?:\/\//i.test(v), 'Chỉ chấp nhận đường dẫn http:// hoặc https://.')
      .optional()
      .nullable(),
    description: z.string().trim().max(500).optional().nullable(),
  });
  ```
- **Nested Field in `POST /api/v1/posts`:**
  ```json
  {
    "evidences": [
      {
        "title": "Nghệ nhân Trần Văn Bảy — Làng gốm Thanh Hà",
        "source_url": "https://cdn.apex.vn/evidence/proof-01.webp",
        "description": "Ảnh chụp thực tế tại lò gốm ngày 20/12/2026"
      },
      {
        "title": "Cổng thông tin Di sản Hội An",
        "source_url": "https://hoianheritage.net/thanh-ha",
        "description": "Tài liệu tham khảo lịch sử hình thành làng nghề"
      }
    ]
  }
  ```

---

## 7. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Attach Multiple Evidence Items):**  
   **Given** a user composing a post,  
   **When** they add an interviewed artisan name, a reference link, and an evidence photo,  
   **Then** all 3 entries are validated and saved to `post_evidences` linked to the created `post_id`.

2. **AC-02 (URL Validation & XSS Prevention):**  
   **Given** a user enters an invalid URL or `javascript:` URI in `source_url`,  
   **When** validating client-side or calling `POST /api/v1/posts`,  
   **Then** submission is rejected with `400 VALIDATION_ERROR` and a clear Vietnamese message.

3. **AC-03 (Max Evidence Limit):**  
   **Given** the user has already added `5` evidence items,  
   **When** viewing the evidence section,  
   **Then** `"+ Thêm nguồn minh chứng"` is disabled with note `"Tối đa 5 nguồn minh chứng"`.

---

## 8. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-EVD-01` | Add artisan name + valid HTTPS reference link | Saved in `post_evidences` with correct `post_id` |
| `TC-EVD-02` | Upload real-world evidence photo | Returns CDN URL stored in `post_evidences.source_url` |
| `TC-EVD-03` | Submit `javascript:alert(1)` in `source_url` | Blocked with `400 VALIDATION_ERROR` |
| `TC-EVD-04` | Add 5 items and attempt to add 6th | Button disabled on FE; API rejects > 5 items with `400` |
| `TC-EVD-05` | Remove an evidence row before submitting | Deleted row is excluded from request payload |
