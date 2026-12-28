# US-AV5-002-001 — Lưu lịch sử chat theo phiên & hỏi tiếp tinh chỉnh lịch trình

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV5-002-001` |
| **PRD cha** | [PRD-AV5-002 - Follow-up Chat and Save Itinerary](../../../04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary.md) |
| **REQ / Jira** | `REQ_15` / `AV-22` (Epic `AV-5`: AI Trip Planner — Sprint 2) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Member`, `Artisan`, `Admin` *(yêu cầu đăng nhập)* |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `PRD-AV5-001` (`REQ_14` / `AV-21`), `REQ_02` (Đăng nhập/JWT), AI API / Mock AI API |

---

## 1. User Story

> **Là một** người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`),  
> **Tôi muốn** lưu lại lịch sử trò chuyện theo phiên (`session`) và gửi các tin nhắn hỏi tiếp (ví dụ: *"Đổi thành chuyến đi chỉ buổi chiều"*),  
> **Để** AI hiểu ngữ cảnh trước đó và cập nhật lại lịch trình phù hợp hơn thay vì phải hỏi lại từ đầu.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Lưu lịch sử theo phiên | Mỗi lượt chat của người dùng đã đăng nhập được lưu vào `ai_chat_sessions` và `ai_chat_messages` trong PostgreSQL theo `session_id`. |
| **BR-02** | Ngữ cảnh 3–5 tin nhắn | Khi người dùng gửi tin nhắn follow-up trong một phiên có sẵn, Backend tự động lấy **3–5 tin nhắn gần nhất** của phiên đó gửi kèm tới AI API / Mock AI API. |
| **BR-03** | Cập nhật lịch trình nhất quán | Phản hồi follow-up phải dựa trên ngữ cảnh lịch trình trước đó (ví dụ: rút gọn còn buổi chiều) và vẫn bám dữ liệu thật từ `craft_villages`. |
| **BR-04** | Khôi phục khi tải lại trang | Khi người dùng mở lại phiên chat cũ của mình, giao diện hiển thị đầy đủ các tin nhắn và lịch trình trước đó theo đúng thứ tự thời gian. |
| **BR-05** | Giới hạn token | Chỉ đính kèm cửa sổ **3–5 tin nhắn gần nhất** vào prompt gọi AI, không gửi toàn bộ lịch sử phiên quá dài. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Lưu phiên & gửi tin nhắn follow-up
- **Given** người dùng đã đăng nhập đang có 1 phiên chat đã sinh lịch trình 1 ngày cho *Làng gốm Thanh Hà*
- **When** người dùng gửi tin nhắn tiếp theo: *"Change it to an afternoon-only trip"* (*"Đổi thành chuyến đi chỉ buổi chiều"*)
- **Then** Backend lưu tin nhắn mới vào `ai_chat_messages`, lấy **3–5 tin nhắn gần nhất** của phiên gửi sang AI API / Mock API, lưu phản hồi mới và UI hiển thị lịch trình đã điều chỉnh chỉ còn khung giờ buổi chiều.

### AC-2: Mở lại phiên chat cũ
- **Given** người dùng đã đăng nhập từng trò chuyện trong một phiên hợp lệ
- **When** tải lại trang hoặc chọn lại phiên chat đó từ danh sách lịch sử
- **Then** UI gọi `GET /api/v1/ai-planner/sessions/:sessionId/messages` và khôi phục nguyên vẹn cuộc trò chuyện.

### AC-3: Lỗi gọi AI khi follow-up
- **Given** người dùng gửi tin nhắn follow-up nhưng AI API bị lỗi/timeout
- **When** nhận lỗi từ server
- **Then** lịch sử cũ trong phiên không bị mất, UI tắt loading indicator và cho phép **Thử lại (`Retry`)**.

---

## 4. Hợp đồng Kỹ thuật

- **Lấy danh sách phiên:** `GET /api/v1/ai-planner/sessions` (`requireAuth`)
- **Lấy tin nhắn theo phiên:** `GET /api/v1/ai-planner/sessions/:sessionId/messages` (`requireAuth`)
- **Gửi follow-up:** `POST /api/v1/ai-planner/chat` (`requireAuth` khi kèm `session_id`)
  - Body: `{ "session_id": "sess_01", "prompt": "Change it to an afternoon-only trip" }`
