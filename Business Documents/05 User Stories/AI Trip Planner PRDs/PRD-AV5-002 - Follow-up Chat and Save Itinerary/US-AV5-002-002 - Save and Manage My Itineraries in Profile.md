# US-AV5-002-002 — Lưu & quản lý lịch trình yêu thích trong `My Itineraries`

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV5-002-002` |
| **PRD cha** | [PRD-AV5-002 - Follow-up Chat and Save Itinerary](../../../04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary.md) |
| **REQ / Jira** | `REQ_15` / `AV-22` (Epic `AV-5`: AI Trip Planner — Sprint 2) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest` *(nhắc đăng nhập khi bấm lưu)*, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `US-AV5-002-001`, `REQ_03` / `AV-10` (Profile — mục `My Itineraries`), `REQ_02` (Đăng nhập) |

---

## 1. User Story

> **Là một** người dùng,  
> **Tôi muốn** bấm nút **`Lưu lịch trình này` (`Save this itinerary`)** ngay dưới mỗi lịch trình AI tạo ra và xem hoặc xóa chúng trong mục **`Lịch trình của tôi` (`My Itineraries`)** ở hồ sơ cá nhân,  
> **Để** dùng lại lịch trình yêu thích cho chuyến đi thực tế bất cứ lúc nào.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Hiển thị nút lưu | Hiển thị nút **`Save this itinerary` (`Lưu lịch trình này`)** ngay bên dưới mỗi lịch trình do AI tạo ra. |
| **BR-02** | Lưu vào Profile | Khi người dùng đã đăng nhập bấm lưu, hệ thống tạo bản ghi trong bảng **`ai_trips`** gắn với `user_id` từ JWT; lịch trình xuất hiện ngay trong mục **`My Itineraries` (`Lịch trình của tôi`)** trên trang Profile. |
| **BR-03** | Chống lưu trùng | Vô hiệu hóa tạm thời nút lưu trong khi request đang chạy và cập nhật nhãn thành **`Đã lưu`** sau khi lưu thành công để tránh bấm đúp tạo bản sao. |
| **BR-04** | Xem & Xóa bất cứ lúc nào | Trong mục **`My Itineraries`**, chủ sở hữu có thể mở xem lại chi tiết lịch trình (kèm link làng nghề `AV-14`) hoặc xóa lịch trình (có hộp thoại xác nhận trước khi xóa). |
| **BR-05** | Nhắc đăng nhập cho Guest | `Guest` chưa đăng nhập bấm **`Save this itinerary`** sẽ không gửi request ghi mà hiện popup nhắc đăng nhập điều hướng sang Login (`REQ_02`). |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Lưu lịch trình từ khung chat
- **Given** người dùng đã đăng nhập nhận được một lịch trình từ AI
- **When** bấm nút **`Save this itinerary`**
- **Then** gọi `POST /api/v1/ai-planner/itineraries`, lưu vào DB (`ai_trips`), chuyển nút sang trạng thái **`Đã lưu`** và hiển thị toast thông báo thành công.

### AC-2: Xem & Xóa trong mục **`My Itineraries`**
- **Given** người dùng đã đăng nhập mở trang Profile → mục **`My Itineraries`**
- **When** danh sách tải xong
- **Then** hiển thị tất cả lịch trình đã lưu của người dùng; khi bấm **Xóa** và xác nhận, gọi `DELETE /api/v1/ai-planner/itineraries/:id` và loại bỏ mục đó khỏi danh sách ngay lập tức.

### AC-3: `Guest` bấm **`Save this itinerary`**
- **Given** `Guest` chưa đăng nhập đang xem lịch trình AI
- **When** bấm **`Save this itinerary`**
- **Then** hiện popup nhắc đăng nhập, không gửi request ghi và không báo lỗi crash.

### AC-4: Empty State & Error State
- **Given** người dùng chưa lưu lịch trình nào, **Then** mục **`My Itineraries`** hiển thị Empty State thân thiện kèm nút gợi ý mở **`AI Trip Planner`**.
- **Given** API lưu hoặc xóa thất bại, **Then** hiển thị toast lỗi rõ ràng và giữ nguyên dữ liệu hiện có.

---

## 4. Hợp đồng Kỹ thuật

- **Lưu lịch trình:** `POST /api/v1/ai-planner/itineraries` (`requireAuth`)
- **Danh sách lịch trình của tôi:** `GET /api/v1/ai-planner/itineraries` (`requireAuth`)
- **Xóa lịch trình:** `DELETE /api/v1/ai-planner/itineraries/:id` (`requireAuth`)
