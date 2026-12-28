# US-AV5-001-002 — Nhập sở thích chuyến đi & tạo lịch trình từ dữ liệu DB

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV5-001-002` |
| **PRD cha** | [PRD-AV5-001 - AI Itinerary Chat](../../../04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat.md) |
| **REQ / Jira** | `REQ_14` / `AV-21` (Epic `AV-5`: AI Trip Planner — Sprint 2) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest` *(tùy cấu hình)*, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `US-AV5-001-001`, bảng `craft_villages`, AI Model API / Mock AI API |

---

## 1. User Story

> **Là một** người dùng,  
> **Tôi muốn** nhập mong muốn chuyến đi (làng nghề/vùng miền, thời lượng, ngân sách dự kiến) vào Chatbot AI và nhận lại lịch trình thực tế chia theo khung giờ **Sáng / Trưa / Chiều**,  
> **Để** có kế hoạch tham quan bám sát dữ liệu thật từ Database mà không mất thời gian tự tổng hợp.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Validate Prompt | Prompt sau khi `trim()` không được rỗng và phải nằm trong giới hạn ký tự cho phép (đề xuất tối đa `500` ký tự). Quá giới hạn hoặc rỗng sẽ báo lỗi inline và API trả `400 VALIDATION_ERROR`. |
| **BR-02** | Trạng thái đang nhập | Ngay sau khi gửi prompt hợp lệ, UI hiển thị **typing/loading indicator** và tạm khóa nút Gửi để tránh gửi trùng. |
| **BR-03** | Trích xuất & Truy vấn DB | Backend trích xuất từ khóa (**tên làng nghề / vùng miền / thời lượng / ngân sách**), truy vấn bảng **`craft_villages`** (chỉ bản ghi `PUBLISHED`/`ACTIVE`) lấy `address`, `opening_hours`, `activities`, `cost`. |
| **BR-04** | Grounding vào AI API | Gửi context thật lấy từ `craft_villages` sang **AI Model API** (hoặc **Mock AI API**) để sinh lịch trình chia rõ theo khung giờ **Sáng / Trưa / Chiều** (*Morning / Noon / Afternoon*). |
| **BR-05** | Phi thương mại | Chi phí ước tính trong lịch trình chỉ mang tính tham khảo — tuyệt đối không chèn link mua hàng hay nút thanh toán. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Gửi prompt hợp lệ & nhận lịch trình theo khung giờ
- **Given** bảng `craft_villages` có dữ liệu làng nghề hợp lệ (ví dụ: *Làng gốm Thanh Hà*, miền Trung)
- **When** người dùng nhập prompt *"Lên lịch trình 1 ngày ở Làng gốm Thanh Hà với ngân sách 300k"* và bấm Gửi
- **Then** UI hiện typing/loading indicator ngay lập tức; Backend trích xuất từ khóa, truy vấn `craft_villages`, gọi AI API / Mock API và trả về lịch trình rõ ràng theo **Sáng / Trưa / Chiều** bám đúng địa chỉ, giờ mở cửa, hoạt động và chi phí dự kiến từ DB.

### AC-2: Prompt rỗng hoặc vượt giới hạn ký tự
- **Given** người dùng nhập toàn khoảng trắng hoặc chuỗi dài hơn giới hạn ký tự cho phép
- **When** bấm Gửi
- **Then** hệ thống hiển thị thông báo lỗi validation rõ ràng và không gửi request lên API AI (hoặc Backend trả `400 VALIDATION_ERROR`).

### AC-3: Lỗi kết nối AI / Timeout
- **Given** AI API bên ngoài gặp sự cố hoặc timeout
- **When** Backend xử lý prompt hợp lệ
- **Then** hệ thống chuyển sang fallback an toàn (hoặc trả lỗi thân thiện) và UI tắt loading indicator kèm nút **Thử lại (`Retry`)**.

---

## 4. Hợp đồng Kỹ thuật

- **Endpoint:** `POST /api/v1/ai-planner/chat`
- **Request Body:** `{ "prompt": "...", "village_id": "optional_id", "session_id": "optional_session_id" }`
- **Response (`200 OK`):**
  ```json
  {
    "success": true,
    "data": {
      "reply": "Dưới đây là lịch trình gợi ý 1 ngày tại Làng gốm Thanh Hà...",
      "itinerary": {
        "morning": [...],
        "noon": [...],
        "afternoon": [...]
      },
      "villages": [
        { "id": "vil_01", "slug": "thanh-ha", "name": "Làng gốm Thanh Hà", "region": "Miền Trung" }
      ]
    }
  }
  ```
