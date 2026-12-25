# US-AV3-001-003 — Xem bài viết cộng đồng gắn tag & Tự động tăng lượt xem

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-003` |
| **Parent PRD** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Mở, không yêu cầu đăng nhập) |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `PRD-AV4-003` (`REQ_08` / `AV-15` Post Card dùng chung), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng xem trang chi tiết làng nghề,  
> **Tôi muốn** xem các bài viết, hình ảnh và đánh giá thực tế từ cộng đồng được gắn tag làng nghề này trong khi hệ thống tự động ghi nhận lượt xem,  
> **Để** tham khảo trải nghiệm thật trước khi quyết định ghé thăm.

---

## 2. Preconditions & Entry Points

- **Entry Point:** **Trang Chi tiết Làng nghề (`REQ_07` / `US-AV3-001-001`)** — khu vực **Bài viết cộng đồng** bên dưới phần thông tin làng nghề.
- **Target Precondition:** Làng nghề đang xem ở trạng thái `status = 'ACTIVE'` và `deleted_at IS NULL`.
- **Auth Context:** Hoạt động cho cả `Guest` và người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Phạm vi bài viết gắn tag | Bên dưới phần thông tin làng nghề, chỉ hiển thị các bài viết `status = 'PUBLISHED'` (`deleted_at IS NULL`) có `village_id === currentVillage.id`, tái sử dụng component Post Card từ `PRD-AV4-003` (`REQ_08`). |
| **BR-02** | Điều hướng | Nhấn vào bài viết gắn tag sẽ mở trang Chi tiết Bài viết (`US-AV4-003-003`). |
| **BR-03** | Tự động tăng `view_count` | Khi tải thành công trang chi tiết làng nghề `ACTIVE`, tự động ghi nhận tăng `craft_villages.view_count` thêm `+1` theo cơ chế nguyên tử (atomic increment). |
| **BR-04** | Cô lập lỗi | Nếu quá trình tăng `view_count` hoặc tải bài viết gắn tag gặp lỗi, KHÔNG được chặn hoặc làm hỏng phần thông tin chi tiết làng nghề phía trên. |
| **BR-05** | Không tăng cho làng không hoạt động | Không tăng `view_count` với làng nghề không tồn tại hoặc đang ở trạng thái `PENDING` / `INACTIVE` / đã xóa mềm (`404 NOT_FOUND`). |

---

## 4. User Flows

### 4.1. Happy Path — Xem bài viết gắn tag & tăng lượt xem
1. Người dùng mở thành công trang chi tiết một làng nghề `ACTIVE`.
2. Ứng dụng tự động ghi nhận tăng `view_count` `+1` ở chế độ chạy nền (fire-and-forget).
3. Người dùng cuộn xuống khu vực bài viết cộng đồng bên dưới để xem danh sách bài viết & ảnh gắn tag làng nghề (hiển thị bằng Post Card dùng chung).
4. Nhấn vào một thẻ bài viết để mở trang Chi tiết Bài viết (`US-AV4-003-003`).

### 4.2. Alternate Flow — Chưa có bài viết gắn tag
1. Làng nghề chưa có bài viết `PUBLISHED` nào được gắn tag.
2. Khu vực cộng đồng hiển thị Empty State thân thiện: `"Chưa có bài viết cộng đồng nào về làng nghề này."`.

### 4.3. Error Flow — Lỗi tải bài viết hoặc lỗi tăng lượt xem
1. **Lỗi tăng `view_count`:** Không hiển thị popup chặn màn hình; phần nội dung làng nghề vẫn sử dụng bình thường.
2. **Lỗi tải danh sách bài viết:** Chỉ hiển thị lỗi và nút **`Thử lại`** gói gọn bên trong khu vực bài viết cộng đồng.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Bố cục:** Danh sách/lưới Post Card dùng chung từ `PRD-AV4-003` đặt bên dưới thông tin chi tiết làng nghề trên nền `#FAF6E9`.
- **4 Required UI States:**
  - **Loading:** Skeleton Post Cards ở khu vực cộng đồng bên dưới.
  - **Loaded:** Danh sách bài viết và ảnh cộng đồng gắn tag (bấm mở `US-AV4-003-003`).
  - **Empty:** Thông báo `"Chưa có bài viết cộng đồng nào về làng nghề này."`.
  - **Error:** Nút **`Thử lại` (`Retry`)** gói gọn trong khu vực bài viết cộng đồng.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Happy Path — Hiển thị bài viết & ảnh cộng đồng gắn tag):**  
   **Given** có bài viết `PUBLISHED` gắn tag `currentVillage.id`,  
   **When** người dùng cuộn xuống dưới phần thông tin làng nghề,  
   **Then** ứng dụng hiển thị các bài viết và ảnh đó bằng component Post Card dùng chung (chỉ gồm bài `PUBLISHED`, bấm được để xem chi tiết).

2. **AC-02 (Empty State — Chưa có bài viết nào):**  
   **Given** chưa có bài viết `PUBLISHED` nào gắn tag làng nghề này,  
   **When** khu vực cộng đồng tải xong,  
   **Then** hiển thị thông báo thân thiện `"Chưa có bài viết cộng đồng nào về làng nghề này."`.

3. **AC-03 (Tự động tăng lượt xem — `view_count`):**  
   **Given** người dùng mở trang chi tiết một làng nghề `ACTIVE`,  
   **When** dữ liệu chi tiết tải thành công,  
   **Then** hệ thống tự động tăng `craft_villages.view_count` thêm `+1`.

4. **AC-04 (Lỗi tăng `view_count` không làm hỏng trang):**  
   **Given** việc tăng `view_count` gặp lỗi mạng / `5xx`,  
   **When** người dùng xem trang chi tiết,  
   **Then** nội dung làng nghề vẫn hiển thị bình thường, không bật popup lỗi chặn thao tác.

5. **AC-05 (Không tăng `view_count` cho làng nghề không hoạt động):**  
   **Given** người dùng truy cập URL làng nghề `PENDING` / `INACTIVE` hoặc không tồn tại,  
   **When** trang xử lý,  
   **Then** `view_count` không bị tăng.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-VCP-01` | Làng nghề có 3 bài `PUBLISHED` và 1 bài `PRIVATE` gắn tag | Chỉ hiển thị đúng 3 bài `PUBLISHED` bằng Post Card dùng chung |
| `TC-VCP-02` | Nhấn vào 1 bài viết gắn tag | Điều hướng sang trang Chi tiết Bài viết (`US-AV4-003-003`) |
| `TC-VCP-03` | Làng nghề chưa có bài viết nào | Hiển thị Empty State thân thiện |
| `TC-VCP-04` | Mở trang chi tiết làng nghề `ACTIVE` | `view_count` tăng thêm `+1` |
| `TC-VCP-05` | Giả lập lỗi API tăng `view_count` | Nội dung chi tiết làng nghề vẫn hiển thị bình thường, không chặn UI |
| `TC-VCP-06` | Giả lập lỗi API tải bài viết gắn tag | Hiện nút **`Thử lại`** riêng trong khu vực bài viết, thông tin phía trên không mất |
