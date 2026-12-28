# PRD-AV5-002 — Hỏi tiếp Tinh chỉnh & Lưu Lịch trình (Follow-up Chat and Save Itinerary)

| Trường thông tin | Giá trị |
| :--- | :--- |
| **PRD ID** | `PRD-AV5-002` |
| **Epic** | `AV-5` — AI Trip Planner |
| **Requirement / Jira** | `REQ_15` / `AV-22` — *"As a user, I want to refine my itinerary by sending follow-up messages to the AI and save my favorite itineraries to my profile for real-world use."* |
| **Ưu tiên / Sprint** | **Must** — Sprint 2 (29/12/2026 – 05/01/2027) |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Trạng thái** | Ready for Development |
| **Phiên bản** | v1.0 (2026-12-28) |
| **Repository liên quan** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Mục tiêu Nghiệp vụ & Bài toán

Một lịch trình AI sinh ra ở lượt hỏi đầu tiên hiếm khi vừa ý ngay — người dùng thường muốn điều chỉnh thêm (ví dụ: *"Đổi thành chuyến đi chỉ buổi chiều"* / *"Change it to an afternoon-only trip"*). Sau đó họ cần lưu lại lịch trình ưng ý để xem lại khi đi thực tế.

**Mục tiêu:** Bổ sung khả năng **nhớ ngữ cảnh hội thoại theo phiên**, **lưu lịch trình vào hồ sơ cá nhân** và **bảo mật tuyệt đối quyền sở hữu dữ liệu** cho từng người dùng.

---

## 2. Phạm vi (Scope)

### 2.1. In-Scope (Sprint 2 — `REQ_15` / `AV-22`)
- Lưu lịch sử chat theo phiên (**`session`**) trong cơ sở dữ liệu PostgreSQL.
- Khi người dùng gửi **tin nhắn hỏi tiếp (follow-up)** (ví dụ: *"Đổi thành chuyến đi chỉ buổi chiều"*), Backend lấy **3–5 tin nhắn gần nhất** của phiên đó gửi kèm sang AI API / Mock AI API để cập nhật lại lịch trình nhất quán.
- Hiển thị nút **`Lưu lịch trình này`** (*"Save this itinerary"*) bên dưới mỗi lịch trình AI tạo ra.
- Khi bấm lưu, lưu lịch trình vào mục **`Lịch trình của tôi`** (*"My Itineraries"*) trong hồ sơ cá nhân (`REQ_03` / `AV-10`) để người dùng **xem lại hoặc xóa bất cứ lúc nào**.
- Đảm bảo kiểm soát quyền sở hữu nghiêm ngặt: **mỗi người dùng chỉ được truy cập, gửi tiếp, xem và xóa lịch sử chat cũng như lịch trình đã lưu của chính mình**.

### 2.2. Out-of-Scope
- Chia sẻ công khai lịch trình cho người khác xem (có thể mở rộng Phase 2).
- Đồng bộ lịch Google Calendar hoặc xuất file PDF tự động.
- Đặt vé, đặt tour hay thanh toán online.

---

## 3. Phân quyền Người dùng (Permissions Matrix)

| Tính năng | Guest (Chưa đăng nhập) | Member / Artisan / Admin (Chủ sở hữu) | User khác (Không phải chủ sở hữu) |
| :--- | :---: | :---: | :---: |
| Lưu lịch sử chat theo phiên trong DB | ❌ *(Nhắc đăng nhập)* | ✅ | ❌ (`403` / `404`) |
| Gửi tin nhắn follow-up trong phiên cũ | ❌ *(Nhắc đăng nhập)* | ✅ | ❌ (`403` / `404`) |
| Bấm **`Lưu lịch trình này`** | ❌ *(Nhắc đăng nhập)* | ✅ | ❌ (`403` / `404`) |
| Xem / xóa lịch trình trong **`Lịch trình của tôi`** | ❌ (`401`) | ✅ *(Chỉ của chính mình)* | ❌ (`403` / `404`) |

---

## 4. Luồng Nghiệp vụ Tổng thể

```mermaid
flowchart TD
    A["Người dùng đã đăng nhập gửi tin nhắn follow-up<br/>(vd: 'Change it to an afternoon-only trip')"] --> B["Backend kiểm tra JWT & session.user_id === currentUser.id"]
    B -- "Sai chủ sở hữu" --> F["Trả 403 FORBIDDEN / 404 NOT_FOUND"]
    B -- "Hợp lệ" --> C["Lấy 3–5 tin nhắn gần nhất của session + context craft_villages"]
    C --> D["Gọi AI API / Mock API cập nhật lịch trình mới"]
    D --> E["Lưu tin nhắn user & phản hồi AI vào DB"]
    E --> S["Hiển thị lịch trình cập nhật + nút 'Lưu lịch trình này'"]
    S -- "Bấm 'Lưu lịch trình này'" --> SV["POST /api/v1/ai-planner/itineraries<br/>Lưu vào 'Lịch trình của tôi' trong Profile"]
    SV --> P["Người dùng mở Profile -> 'Lịch trình của tôi':<br/>Xem chi tiết / Xóa lịch trình bất cứ lúc nào"]
```

---

## 5. Đặc tả Dữ liệu Đề xuất (Prisma / PostgreSQL)

> Cần bổ sung 3 model mới vào `Apex-Backend/prisma/schema.prisma` khi sang bước `/speckit-plan`:
- **`AiChatSession`:** `id`, `user_id`, `village_id?`, `title`, `created_at`, `updated_at`
- **`AiChatMessage`:** `id`, `session_id`, `role` (`user` | `assistant`), `content`, `itinerary_json?`, `created_at`
- **`AiTrip` (Saved Itineraries):** `id`, `user_id`, `session_id?`, `title`, `summary`, `itinerary_json`, `village_ids`, `created_at`

---

## 6. Hợp đồng API Đề xuất (`/api/v1`)

| Method | Path | Auth | Mô tả |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/ai-planner/sessions` | `requireAuth` | Danh sách phiên chat của **chính người dùng hiện tại**. |
| `GET` | `/api/v1/ai-planner/sessions/:sessionId/messages` | `requireAuth` | Lấy lịch sử tin nhắn của 1 phiên (kiểm tra ownership). |
| `POST` | `/api/v1/ai-planner/chat` | `requireAuth` *(follow-up)* | Nhận `session_id` + `prompt`, nạp **3–5 tin nhắn gần nhất**, gọi AI cập nhật lịch trình và lưu DB. |
| `GET` | `/api/v1/ai-planner/itineraries` | `requireAuth` | Lấy danh sách **`Lịch trình của tôi`** (chỉ bản ghi của `currentUser.id`). |
| `POST` | `/api/v1/ai-planner/itineraries` | `requireAuth` | Lưu lịch trình do AI tạo vào hồ sơ cá nhân. |
| `DELETE` | `/api/v1/ai-planner/itineraries/:id` | `requireAuth` | Xóa lịch trình đã lưu (kiểm tra ownership). |

---

## 7. Danh sách User Stories

| Story ID | Tên User Story | Ưu tiên | File liên kết |
| :--- | :--- | :---: | :--- |
| `US-AV5-002-001` | Lưu lịch sử chat theo phiên & hỏi tiếp tinh chỉnh lịch trình | Must | [US-AV5-002-001](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AV5-002-001%20-%20Persist%20Session%20History%20and%20Send%20Follow-up%20Refinements.md) |
| `US-AV5-002-002` | Lưu & quản lý lịch trình yêu thích trong `My Itineraries` | Must | [US-AV5-002-002](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AV5-002-002%20-%20Save%20and%20Manage%20My%20Itineraries%20in%20Profile.md) |
| `US-AV5-002-003` | Bảo mật quyền sở hữu lịch sử chat & lịch trình đã lưu | Must | [US-AV5-002-003](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AV5-002-003%20-%20Enforce%20User%20Ownership%20for%20Chat%20History%20and%20Itineraries.md) |

---

## 8. Yêu cầu Phi chức năng & Guardrails

- **Bảo mật & Riêng tư:** Tuân thủ **Nghị định 13/2023/NĐ-CP**; mọi truy vấn lịch sử chat và lịch trình bắt buộc lọc theo `user_id` lấy từ JWT (không bao giờ tin `user_id` gửi từ client).
- **Tránh trùng lặp:** Chống lưu trùng khi người dùng bấm đúp nút **`Lưu lịch trình này`** (khóa nút trong khi request đang chạy).
- **Hiệu năng:** Chỉ gửi **3–5 tin nhắn gần nhất** (không gửi toàn bộ lịch sử dài) để tiết kiệm token và giữ tốc độ phản hồi nhanh.
