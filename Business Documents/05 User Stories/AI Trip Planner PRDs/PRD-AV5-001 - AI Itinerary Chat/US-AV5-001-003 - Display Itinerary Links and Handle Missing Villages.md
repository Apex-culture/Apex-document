# US-AV5-001-003 — Hiển thị lịch trình có link làng nghề & xử lý khi không có trong DB

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV5-001-003` |
| **PRD cha** | [PRD-AV5-001 - AI Itinerary Chat](../../../04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat.md) |
| **REQ / Jira** | `REQ_14` / `AV-21` (Epic `AV-5`: AI Trip Planner — Sprint 2) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `US-AV5-001-002`, `REQ_07` / `AV-14` (Trang Chi tiết Làng nghề) |

---

## 1. User Story

> **Là một** người dùng nhận kết quả từ **`AI Trip Planner`**,  
> **Tôi muốn** xem lịch trình trình bày rõ ràng kèm link bấm thẳng vào trang Chi tiết Làng nghề, và nhận phản hồi lịch sự kèm gợi ý làng nghề khả dụng nếu hỏi một nơi chưa có trong Database,  
> **Để** không bị dẫn đến thông tin sai lệch hoặc ngõ cụt khi lên kế hoạch.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Trình bày rõ ràng | Lịch trình hiển thị tách bạch theo **Sáng / Trưa / Chiều**, nêu rõ địa chỉ, giờ mở cửa, hoạt động và chi phí dự kiến tham khảo từ `craft_villages`. |
| **BR-02** | Liên kết điều hướng | Mỗi làng nghề xuất hiện trong lịch trình phải có **link/chip bấm được** điều hướng trực tiếp tới trang Chi tiết Làng nghề (`AV-14`). |
| **BR-03** | Không có trong DB | Khi Backend không tìm thấy làng nghề khớp trong bảng `craft_villages`, AI **không được tự bịa lịch trình**; thay vào đó trả lời lịch sự rằng hiện hệ thống chưa có dữ liệu và **gợi ý 2–5 làng nghề đang có sẵn** trong DB. |
| **BR-04** | Gợi ý bấm được | Các làng nghề gợi ý thay thế cũng có link/chip để người dùng xem chi tiết (`AV-14`) hoặc chọn nhanh để lập lịch trình mới. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Hiển thị lịch trình kèm link tới trang làng nghề (`AV-14`)
- **Given** AI trả về lịch trình có nhắc đến `Làng gốm Thanh Hà` (`slug = 'thanh-ha'`)
- **When** UI hiển thị phản hồi của AI
- **Then** người dùng thấy rõ từng khung giờ **Sáng / Trưa / Chiều** và bấm vào tên/link **Làng gốm Thanh Hà** sẽ mở đúng trang Chi tiết Làng nghề (`AV-14`).

### AC-2: Edge Case — Làng nghề không có trong Database
- **Given** người dùng hỏi lịch trình về một làng nghề chưa có dữ liệu trong bảng `craft_villages`
- **When** Backend truy vấn DB không có bản ghi khớp
- **Then** AI phản hồi lịch sự (*"Hiện hệ thống chưa có dữ liệu về làng nghề này..."*) và liệt kê các làng nghề sẵn có trong DB kèm link/chip gợi ý.

### AC-3: Edge Case — Database chưa có làng nghề `PUBLISHED` nào
- **Given** bảng `craft_villages` tạm thời chưa có bản ghi `PUBLISHED`
- **When** người dùng gửi yêu cầu
- **Then** AI thông báo lịch sự hệ thống đang cập nhật dữ liệu, không báo lỗi `500` hay crash UI.

---

## 4. Trạng thái UI / UX

- **Loaded (Có kết quả):** Card lịch trình gọn đẹp, phân tách rõ **Sáng / Trưa / Chiều**, link làng nghề màu xanh ngọc `#17634B`.
- **Empty (Không khớp DB):** Bong bóng phản hồi lịch sự + các nút/chip gợi ý làng nghề khả dụng.
- **Error:** Không render link gãy nếu `slug` bị thiếu.
