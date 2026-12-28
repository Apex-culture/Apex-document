# US-AV5-002-003 — Bảo mật quyền sở hữu lịch sử chat & lịch trình đã lưu

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV5-002-003` |
| **PRD cha** | [PRD-AV5-002 - Follow-up Chat and Save Itinerary](../../../04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary.md) |
| **REQ / Jira** | `REQ_15` / `AV-22` (Epic `AV-5`: AI Trip Planner — Sprint 2) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest` (bị chặn `401`), `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `US-AV5-002-001`, `US-AV5-002-002`, JWT middleware (`requireAuth`) |

---

## 1. User Story

> **Là một** người dùng (`Member`, `Artisan`, `Admin`),  
> **Tôi muốn** lịch sử trò chuyện AI và các lịch trình đã lưu của mình chỉ có chính tôi mới truy cập, cập nhật hoặc xóa được,  
> **Để** đảm bảo quyền riêng tư dữ liệu cá nhân theo đúng tiêu chuẩn bảo mật của hệ thống.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Bắt buộc xác thực | Tất cả endpoint đọc/ghi/xóa lịch sử phiên chat và `My Itineraries` bắt buộc đi qua `requireAuth`. Thiếu/sai/hết hạn JWT trả về `401 UNAUTHORIZED` / `401 INVALID_TOKEN`. |
| **BR-02** | Không tin `user_id` từ client | Backend **chỉ** lấy `user_id` từ JWT đã xác minh (`req.user.id`), tuyệt đối bỏ qua mọi `user_id` client tự truyền trong body hoặc query. |
| **BR-03** | Cô lập quyền sở hữu (Ownership Check) | Mọi truy vấn `GET /sessions`, `GET /sessions/:id/messages`, `POST /chat` *(kèm `session_id`)*, `GET /itineraries`, `DELETE /itineraries/:id` đều phải kiểm tra `record.user_id === req.user.id`. Truy cập bản ghi của người khác bắt buộc trả `403 FORBIDDEN` (hoặc `404 NOT_FOUND` để tránh lộ ID tồn tại). |
| **BR-04** | Tài khoản bị khóa | Tài khoản có `status = 'LOCKED'` (bởi Admin qua `REQ_16`) bị chặn với `403 ACCOUNT_LOCKED`. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Chưa đăng nhập (`401`)
- **Given** request không có Bearer token hợp lệ
- **When** gọi `GET /api/v1/ai-planner/sessions`, `GET /api/v1/ai-planner/itineraries`, `POST /api/v1/ai-planner/itineraries` hoặc `DELETE /api/v1/ai-planner/itineraries/:id`
- **Then** API trả về `401 UNAUTHORIZED` và không lộ bất kỳ dữ liệu nào.

### AC-2: Người dùng A truy cập phiên chat hoặc lịch trình của người dùng B (`403` / `404`)
- **Given** `userA` đã đăng nhập biết `session_id` hoặc `itinerary_id` thuộc về `userB`
- **When** `userA` gọi:
  - `GET /api/v1/ai-planner/sessions/:sessionB/messages`
  - `POST /api/v1/ai-planner/chat` với `session_id = sessionB`
  - `DELETE /api/v1/ai-planner/itineraries/:itineraryB`
- **Then** Backend từ chối yêu cầu với `403 FORBIDDEN` hoặc `404 NOT_FOUND`; dữ liệu của `userB` không bị đọc hay thay đổi.

### AC-3: Danh sách chỉ chứa dữ liệu của chính mình
- **Given** cả `userA` và `userB` đều có nhiều phiên chat và lịch trình đã lưu trong DB
- **When** `userA` gọi `GET /api/v1/ai-planner/sessions` và `GET /api/v1/ai-planner/itineraries`
- **Then** kết quả trả về **chỉ** chứa các bản ghi có `user_id === userA.id`.

---

## 4. Ghi chú Kiểm thử Bảo mật (QA / Vitest + Supertest)

- Bắt buộc viết integration test kiểm tra các case:
  1. Unauthenticated → `401`
  2. Cross-user read session messages → `403` / `404`
  3. Cross-user follow-up into someone else's session → `403` / `404`
  4. Cross-user delete saved itinerary → `403` / `404`
  5. Locked account → `403 ACCOUNT_LOCKED`
