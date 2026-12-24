# US-AV3-001-003 — Xem bài viết cộng đồng gắn tag & Tự động tăng lượt xem

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-003` |
| **PRD cha** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `PRD-AV4-003` (`REQ_08` / `AV-15` Post Card dùng chung & `GET /api/v1/posts`), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng xem trang chi tiết làng nghề,  
> **Tôi muốn** xem các bài viết, hình ảnh và đánh giá thực tế từ cộng đồng được gắn tag làng nghề này trong khi hệ thống tự động ghi nhận lượt xem,  
> **Để** tham khảo trải nghiệm thật trước khi quyết định ghé thăm.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Phạm vi bài viết gắn tag | Bên dưới phần thông tin làng nghề, chỉ hiển thị các bài viết `PUBLISHED` có `village_id === currentVillage.id`, tái sử dụng component Post Card từ `PRD-AV4-003` (`REQ_08`). |
| **BR-02** | Điều hướng | Nhấn vào bài viết gắn tag sẽ mở trang Chi tiết Bài viết (`US-AV4-003-003`). |
| **BR-03** | Tự động tăng `view_count` | Khi tải thành công trang chi tiết làng nghề `PUBLISHED`, tự động gọi API tăng `view_count` thêm `+1` theo cơ chế nguyên tử (atomic increment). |
| **BR-04** | Cô lập lỗi | Nếu `POST /api/v1/villages/:id/view` hoặc API lấy bài viết gắn tag gặp lỗi, KHÔNG được chặn hoặc làm hỏng phần thông tin chi tiết làng nghề phía trên. |
| **BR-05** | Không tăng cho `DRAFT` | Không tăng `view_count` với làng nghề không tồn tại hoặc đang ở trạng thái `DRAFT` (`404 NOT_FOUND`). |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Hiển thị bài viết & ảnh cộng đồng gắn tag
- **Given** có bài viết `PUBLISHED` gắn tag `currentVillage.id`
- **When** người dùng cuộn xuống dưới phần thông tin làng nghề
- **Then** ứng dụng gọi `GET /api/v1/posts?village_id=:id` và hiển thị các bài viết/ảnh đó bằng component Post Card dùng chung (bấm được để xem chi tiết).

### AC-2: Empty State — Chưa có bài viết nào
- **Given** chưa có bài viết `PUBLISHED` nào gắn tag làng nghề này
- **When** khu vực cộng đồng tải xong
- **Then** hiển thị thông báo thân thiện (ví dụ: `"Chưa có bài viết cộng đồng nào về làng nghề này."`).

### AC-3: Tự động tăng lượt xem (`view_count`)
- **Given** người dùng mở trang chi tiết một làng nghề `PUBLISHED`
- **When** dữ liệu chi tiết tải thành công
- **Then** client tự động gọi `POST /api/v1/villages/:id/view` để tăng `craft_villages.view_count` thêm `+1`.

### AC-4: Lỗi tăng `view_count` không làm hỏng trang
- **Given** request `POST /api/v1/villages/:id/view` bị lỗi mạng / `5xx`
- **When** người dùng xem trang chi tiết
- **Then** nội dung làng nghề vẫn hiển thị bình thường, không bật popup lỗi chặn thao tác.

---

## 4. Trạng thái UI / UX

- **Loading:** Skeleton Post Cards ở khu vực cộng đồng bên dưới.
- **Loaded:** Danh sách bài viết và ảnh cộng đồng gắn tag (bấm mở `US-AV4-003-003`).
- **Empty:** Thông báo chưa có chia sẻ nào.
- **Error:** Nút **Thử lại (`Retry`)** gói gọn trong khu vực bài viết cộng đồng.

---

## 5. Hợp đồng Kỹ thuật

- **Bài viết gắn tag:** `GET /api/v1/posts?village_id=:villageId&page=1&limit=10` (`optionalAuth`)
- **Tăng lượt xem:** `POST /api/v1/villages/:id/view` (`optionalAuth`)
  - **Thành công (`200 OK`):** `{ "success": true, "data": { "village_id": "vil_01", "view_count": 129 } }`
  - **Lỗi (`404 NOT_FOUND`):** Làng nghề không tồn tại hoặc chưa `PUBLISHED`.
