# US-AV3-001-001 — Xem đầy đủ thông tin chi tiết làng nghề

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-001` |
| **Parent PRD** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Mở, không yêu cầu đăng nhập) |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `REQ_04` – `REQ_06` (Bản đồ/Khám phá), `REQ_17` (CMS `craft_villages`), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng (`Guest`, `Member`, `Artisan`, hoặc `Admin`) đang chuẩn bị đi trải nghiệm làng nghề,  
> **Tôi muốn** xem đầy đủ thông tin về một làng nghề (ảnh bìa, tên, huy hiệu `Đã xác thực`, lịch sử, địa chỉ, vùng miền, giờ mở cửa, thời lượng gợi ý, chi phí dự kiến và hoạt động trải nghiệm),  
> **Để** chuẩn bị chu đáo cho chuyến tham quan thực tế.

---

## 2. Preconditions & Entry Points

- **Entry Points:**
  1. **Bản đồ làng nghề / Danh sách khám phá (`REQ_04` – `REQ_06`)** — nhấn nút **`"Xem chi tiết"`** từ quick-info drawer hoặc thẻ làng nghề.
  2. **Tag Làng nghề trên Social Feed / Chi tiết bài viết (`REQ_08` / `AV-15`)**.
  3. **Tab `'Đã lưu'` trên Hồ sơ cá nhân (`REQ_03` / `REQ_12`)** hoặc **liên kết chia sẻ công khai (`REQ_12`)**.
- **Target Precondition:** Làng nghề tồn tại trong bảng `craft_villages` với `status = 'ACTIVE'` và `deleted_at IS NULL`.
- **Auth Context:** Hoạt động giống nhau cho cả `Guest` và người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Trường bắt buộc hiển thị | Ảnh bìa (`cover_image_url`), Tên làng nghề (`name`), Huy hiệu **`Đã xác thực`** (khi `is_verified === true`), Lịch sử (`history`), Địa chỉ (`address`), Tỉnh/Thành (`province`), Vùng miền (`region`: `NORTH` / `CENTRAL` / `SOUTH`), Giờ mở cửa (`opening_hours`), Thời lượng gợi ý (`visit_duration_minutes`), Chi phí dự kiến (`estimated_cost`) và Danh sách hoạt động trải nghiệm (từ bảng `village_experiences`, `is_active = true`). |
| **BR-02** | Huy hiệu Xác thực | Chỉ hiển thị huy hiệu **`Đã xác thực`** khi `is_verified === true`. |
| **BR-03** | Phi thương mại | `estimated_cost` chỉ là chi phí tham khảo cho chuyến đi — tuyệt đối không có giỏ hàng, thanh toán, đặt vé online hay nút "Mua ngay". |
| **BR-04** | Dữ liệu tùy chọn thiếu | Nếu `opening_hours`, `visit_duration_minutes`, `estimated_cost` hoặc danh sách `village_experiences` chưa có dữ liệu thì hiển thị `"Đang cập nhật"` hoặc ẩn gọn — không hiển thị `null`/`undefined` hay crash. |
| **BR-05** | Kiểm soát hiển thị | Chỉ cho phép xem làng nghề ở trạng thái `status = 'ACTIVE'` và `deleted_at IS NULL`. Làng nghề `PENDING`, `INACTIVE`, đã xóa mềm hoặc không tồn tại trả về `404 NOT_FOUND`. |
| **BR-06** | Khám phá mở | Không yêu cầu đăng nhập để xem trang chi tiết làng nghề. |

---

## 4. User Flows

### 4.1. Happy Path — Xem đầy đủ thông tin làng nghề
1. Người dùng (`Guest`, `Member`, `Artisan`, hoặc `Admin`) chọn một làng nghề `ACTIVE` từ bản đồ, danh sách, tag bài viết hoặc liên kết chia sẻ.
2. Ứng dụng hiển thị trạng thái Loading skeleton trong khi tải dữ liệu chi tiết làng nghề.
3. Giao diện render ảnh bìa, tên làng nghề, huy hiệu **`Đã xác thực`** (nếu được xác thực), lịch sử, địa chỉ, tỉnh/thành, vùng miền, giờ mở cửa, thời lượng gợi ý, chi phí dự kiến và danh sách hoạt động trải nghiệm (`village_experiences`).

### 4.2. Alternate Flow — Làng nghề thiếu metadata tùy chọn
1. Làng nghề `ACTIVE` chưa được cập nhật `opening_hours`, `visit_duration_minutes`, `estimated_cost` hoặc chưa có bản ghi `village_experiences`.
2. Hệ thống hiển thị nhãn `"Đang cập nhật"` gọn gàng thay vì `null`/`undefined` và giữ nguyên bố cục trang.

### 4.3. Error Flows — Không tìm thấy (`404`) hoặc lỗi mạng
1. **Không tìm thấy / `PENDING` / `INACTIVE` (`404`):** Hiển thị màn hình `"Không tìm thấy làng nghề"` kèm nút quay lại bản đồ/khám phá.
2. **Lỗi mạng / `5xx`:** Hiển thị Error State kèm nút **`Thử lại` (`Retry`)**.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Hero & Bảng màu:** Nền `#FAF6E9`, thẻ `#FFFDF5`, viền `1px #E6DEC5`; ảnh bìa bo góc rõ nét, tiêu đề `Playfair Display` `#183F32`.
- **Huy hiệu `Đã xác thực`:** Pill `#F6EBC9` với icon/viền `#D6B85A` và chữ `#183F32` SemiBold.
- **4 Required UI States:**
  - **Loading:** Skeleton cho ảnh bìa, tiêu đề, lưới thông tin nhanh và danh sách hoạt động trải nghiệm.
  - **Loaded:** Ảnh bìa + huy hiệu **`Đã xác thực`** + thẻ thông tin cấu trúc rõ ràng + lịch sử + danh sách hoạt động.
  - **Empty (Danh sách hoạt động):** `"Đang cập nhật hoạt động trải nghiệm"`.
  - **Error:** Trạng thái `404` thân thiện hoặc Error Card kèm nút **`Thử lại`**.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Happy Path — Hiển thị đầy đủ thông tin làng nghề):**  
   **Given** tồn tại một làng nghề ở trạng thái `ACTIVE` với đầy đủ metadata,  
   **When** người dùng mở trang chi tiết làng nghề,  
   **Then** hệ thống hiển thị Ảnh bìa, Tên làng nghề, Huy hiệu **`Đã xác thực`** (nếu `is_verified === true`), Lịch sử, Địa chỉ, Tỉnh/Thành, Vùng miền, Giờ mở cửa, Thời lượng gợi ý, Chi phí dự kiến và Danh sách hoạt động trải nghiệm (`village_experiences`).

2. **AC-02 (Huy hiệu xác thực đúng điều kiện):**  
   **Given** làng nghề có `is_verified = false`,  
   **When** trang chi tiết làng nghề render,  
   **Then** huy hiệu **`Đã xác thực`** không hiển thị.

3. **AC-03 (Thiếu metadata tùy chọn):**  
   **Given** làng nghề `ACTIVE` bị trống `opening_hours` hoặc `estimated_cost`,  
   **When** trang chi tiết render,  
   **Then** các trường thiếu hiển thị `"Đang cập nhật"` mà không vỡ giao diện hoặc hiện `null`/`undefined`.

4. **AC-04 (Không tìm thấy / làng nghề không hoạt động — `404`):**  
   **Given** người dùng truy cập slug không hợp lệ hoặc làng nghề `PENDING` / `INACTIVE` / đã xóa mềm,  
   **When** hệ thống trả `404 NOT_FOUND`,  
   **Then** hiển thị màn hình `"Không tìm thấy làng nghề"` kèm nút quay lại bản đồ/khám phá.

5. **AC-05 (Lỗi mạng / Server Error):**  
   **Given** API lỗi mạng hoặc `5xx`,  
   **When** đang tải trang chi tiết,  
   **Then** hiển thị Error State kèm nút **`Thử lại`**.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-VLD-01` | `Guest` mở làng nghề `ACTIVE` đầy đủ thông tin | Hiển thị đủ ảnh bìa, tên, huy hiệu (nếu verified), lịch sử, địa chỉ, giờ mở cửa, chi phí dự kiến, hoạt động |
| `TC-VLD-02` | Mở làng nghề có `is_verified = false` | Không hiển thị huy hiệu **`Đã xác thực`** |
| `TC-VLD-03` | Mở làng nghề thiếu `opening_hours` / `estimated_cost` | Hiển thị `"Đang cập nhật"`, không crash / không hiện `null` |
| `TC-VLD-04` | Kiểm tra không có nút đặt vé/giỏ hàng/thanh toán | Chỉ hiển thị chi phí tham khảo, không có luồng e-commerce |
| `TC-VLD-05` | Truy cập URL của làng nghề `PENDING` / `INACTIVE` hoặc slug sai | Hiện màn hình `404` `"Không tìm thấy làng nghề"` + nút quay lại |
| `TC-VLD-06` | Giả lập lỗi mạng / `5xx` khi tải trang | Hiện Error State kèm nút **`Thử lại`** hoạt động được |
