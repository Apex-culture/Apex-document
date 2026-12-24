# US-AV3-001-001 — Xem đầy đủ thông tin chi tiết làng nghề

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-001` |
| **PRD cha** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `REQ_04` – `REQ_06` (Bản đồ/Khám phá), `REQ_17` (CMS `craft_villages`), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng (`Guest`, `Member`, `Artisan`) đang chuẩn bị đi trải nghiệm làng nghề,  
> **Tôi muốn** xem đầy đủ thông tin về một làng nghề (ảnh bìa, tên, huy hiệu `Đã xác thực`, lịch sử, địa chỉ, vùng miền, giờ mở cửa, thời lượng gợi ý, chi phí dự kiến và hoạt động trải nghiệm),  
> **Để** chuẩn bị chu đáo cho chuyến tham quan thực tế.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Trường bắt buộc hiển thị | Ảnh bìa (`Cover Image`), Tên làng nghề, Huy hiệu **`Đã xác thực`** (khi `is_verified === true`), Lịch sử, Địa chỉ, Vùng miền, Giờ mở cửa, Thời lượng gợi ý, Chi phí dự kiến và Danh sách hoạt động trải nghiệm. |
| **BR-02** | Huy hiệu Xác thực | Chỉ hiển thị huy hiệu **`Đã xác thực`** khi `is_verified === true`. |
| **BR-03** | Phi thương mại | `estimated_cost` chỉ là chi phí tham khảo cho chuyến đi — tuyệt đối không có giỏ hàng, thanh toán, đặt vé online hay nút "Mua ngay". |
| **BR-04** | Dữ liệu tùy chọn thiếu | Nếu `opening_hours`, `suggested_duration`, `estimated_cost`, `hands_on_activities` chưa có dữ liệu thì hiển thị `"Đang cập nhật"` hoặc ẩn gọn — không hiển thị `null`/`undefined` hay crash. |
| **BR-05** | Kiểm soát hiển thị | Chỉ cho phép xem làng nghề ở trạng thái `PUBLISHED`. Làng nghề `DRAFT` hoặc không tồn tại trả về `404 NOT_FOUND`. |
| **BR-06** | Khám phá mở | Không yêu cầu đăng nhập để xem trang chi tiết làng nghề. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Hiển thị đầy đủ thông tin làng nghề
- **Given** tồn tại một làng nghề ở trạng thái `PUBLISHED` với đầy đủ metadata
- **When** người dùng mở trang chi tiết làng nghề
- **Then** ứng dụng gọi `GET /api/v1/villages/:slug` và hiển thị đầy đủ ảnh bìa, tên, huy hiệu **`Đã xác thực`** (nếu có), lịch sử, địa chỉ, vùng miền, giờ mở cửa, thời lượng gợi ý, chi phí dự kiến và danh sách hoạt động trải nghiệm.

### AC-2: Thiếu dữ liệu chuyến đi tùy chọn
- **Given** một làng nghề `PUBLISHED` chưa cập nhật `opening_hours` hoặc `estimated_cost`
- **When** trang chi tiết được render
- **Then** các trường thiếu hiển thị `"Đang cập nhật"` gọn gàng, không vỡ bố cục.

### AC-3: Không tìm thấy hoặc làng nghề đang `DRAFT` (`404`)
- **Given** người dùng truy cập slug không tồn tại hoặc làng nghề `DRAFT`
- **When** `GET /api/v1/villages/:slug` trả về `404 NOT_FOUND`
- **Then** hiển thị màn hình `"Không tìm thấy làng nghề"` kèm nút quay lại bản đồ/khám phá.

### AC-4: Lỗi mạng / Server Error
- **Given** API bị lỗi mạng hoặc `5xx`
- **When** đang tải trang chi tiết
- **Then** hiển thị trạng thái Error kèm nút **Thử lại (`Retry`)**.

---

## 4. Trạng thái UI / UX (`DESIGN.md`)

- **Loading:** Skeleton cho ảnh bìa, tiêu đề, lưới thông tin nhanh và danh sách hoạt động.
- **Loaded:** Bố cục rõ ràng: Ảnh bìa + huy hiệu **`Đã xác thực`** (`#D6B85A` / `#17634B`) → thông tin chuyến đi → lịch sử → hoạt động trải nghiệm.
- **Empty (Danh sách hoạt động):** Hiển thị `"Đang cập nhật hoạt động trải nghiệm"`.
- **Error:** Trạng thái `404` hoặc nút `Retry`.

---

## 5. Hợp đồng Kỹ thuật

- **Endpoint:** `GET /api/v1/villages/:slug` (`optionalAuth`)
- **Các trường cần có trên `craft_villages`:** `is_verified`, `address`, `opening_hours`, `suggested_duration`, `estimated_cost`, `hands_on_activities`, `view_count`.
