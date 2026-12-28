# US-AV5-001-001 — Mở widget AI Trip Planner & chọn Quick Prompt Templates

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV5-001-001` |
| **PRD cha** | [PRD-AV5-001 - AI Itinerary Chat](../../../04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat.md) |
| **REQ / Jira** | `REQ_14` / `AV-21` (Epic `AV-5`: AI Trip Planner — Sprint 2) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `REQ_07` / `AV-14` (Trang Chi tiết Làng nghề), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng (`Guest`, `Member`, `Artisan`, `Admin`),  
> **Tôi muốn** mở nhanh widget chat **`AI Trip Planner`** trên giao diện chính hoặc bấm **`Plan a trip here` (`Lập lịch trình tại đây`)** trên trang Chi tiết Làng nghề, và chọn sẵn các mẫu câu hỏi gợi ý (**quick prompt templates**),  
> **Để** bắt đầu lên kế hoạch chuyến đi dễ dàng mà không phải tự nghĩ câu hỏi từ đầu.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Hai điểm mở widget | Widget **`AI Trip Planner`** luôn hiển thị dễ thấy trên giao diện chính **và** có nút **`Plan a trip here`** trên mỗi trang Chi tiết Làng nghề (`AV-14`). |
| **BR-02** | Nạp sẵn ngữ cảnh làng nghề | Khi mở từ trang Chi tiết Làng nghề (`AV-14`), widget tự nạp ngữ cảnh của làng nghề đó (`village_id`, `name`, `region`, `address`, `opening_hours`, `activities`, `cost`). |
| **BR-03** | Quick Prompt Templates | Cung cấp tối thiểu 2–4 mẫu câu hỏi gợi ý thực tế, ví dụ: *"Plan a 1-day trip to Thanh Ha Pottery Village"*, *"Suggest 2 craft villages in Central Vietnam for the weekend"*. |
| **BR-04** | Hành vi bấm mẫu gợi ý | Chạm vào 1 mẫu câu hỏi sẽ tự điền vào ô nhập prompt (hoặc gửi ngay theo thiết kế UI thống nhất) để người dùng tiện chỉnh sửa thời lượng/ngân sách. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Mở widget từ giao diện chính
- **Given** người dùng đang ở giao diện chính (Trang chủ / Bản đồ)
- **When** nhấn vào nút widget **`AI Trip Planner`**
- **Then** khung chat mở ra, hiển thị ô nhập prompt và danh sách **quick prompt templates**.

### AC-2: Happy Path — Mở từ nút **`Plan a trip here`** trên trang làng nghề (`AV-14`)
- **Given** người dùng đang xem chi tiết một làng nghề `PUBLISHED` (ví dụ: *Làng gốm Thanh Hà*)
- **When** nhấn nút **`Plan a trip here`**
- **Then** widget **`AI Trip Planner`** mở ra và đã nạp sẵn ngữ cảnh của làng nghề hiện tại để người dùng lập lịch trình ngay.

### AC-3: Chọn Quick Prompt Template
- **Given** widget chat đang mở
- **When** người dùng chọn một mẫu gợi ý (ví dụ: *"Suggest 2 craft villages in Central Vietnam for the weekend"*)
- **Then** nội dung mẫu được đưa vào ô nhập / sẵn sàng gửi mà không gây lỗi giao diện.

---

## 4. Trạng thái UI / UX (`DESIGN.md`)

- **Loading:** Hiển thị mượt khi mở khung chat và nạp context làng nghề.
- **Loaded:** Khung chat chuẩn *Imperial Jade & Gold* (`#FFFDF5`, nút chính `#17634B`, viền `#E6DEC5`), các quick prompt dạng chip dễ chạm.
- **Empty:** Lời chào mở đầu ngắn gọn hướng dẫn nhập làng nghề/vùng miền, thời lượng và ngân sách dự kiến.
- **Error:** Nếu thiếu dữ liệu làng nghề khi mở từ `AV-14`, vẫn mở widget ở chế độ hỏi tự do bình thường.
