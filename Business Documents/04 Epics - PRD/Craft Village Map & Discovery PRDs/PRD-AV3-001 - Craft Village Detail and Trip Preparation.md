# PRD-AV3-001 — Chi tiết Làng nghề & Chuẩn bị Chuyến đi (Craft Village Detail and Trip Preparation)

| Trường thông tin | Giá trị |
| :--- | :--- |
| **PRD ID** | `PRD-AV3-001` |
| **Epic** | `AV-3` — Craft Village Map & Discovery |
| **Requirement / Jira** | `REQ_07` / `AV-14` — *"Là người dùng, tôi muốn xem đầy đủ thông tin chi tiết của một làng nghề (lịch sử, địa chỉ, giờ mở cửa, hoạt động trải nghiệm, chi phí dự kiến và đánh giá cộng đồng) để chuẩn bị cho chuyến đi."* |
| **Ưu tiên / Sprint** | **Must** — Sprint 1 (22/12 – 29/12/2026) |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Trạng thái** | Ready for Development |
| **Phiên bản** | v2.0 (2026-12-24 — Chuyển sang tiếng Việt & đồng bộ với `RFP v2.1` và `Persona` mới nhất) |
| **Repository liên quan** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Mục tiêu Nghiệp vụ & Bài toán

Người trẻ (18–30) muốn ghé thăm làng nghề truyền thống thường gặp khó khăn vì thông tin thực tế bị phân mảnh: thiếu giờ mở cửa, không rõ có được trải nghiệm làm nghề trực tiếp hay không, chi phí tham khảo khoảng bao nhiêu và không có đánh giá thật từ cộng đồng.

**Mục tiêu:** Cung cấp **trang chi tiết làng nghề toàn diện** (`craft_villages`) giúp người dùng:
- Nắm đủ thông tin văn hóa + thông tin thực tế cho chuyến đi trong một màn hình, kèm huy hiệu **`Đã xác thực`** (`Verified`) khi đã được Admin kiểm chứng (`REQ_17`).
- Thực hiện nhanh 2 hành động: **`Lập lịch trình với AI`** (*Plan Trip with AI* — mở Chatbot AI đã nạp sẵn ngữ cảnh làng nghề từ DB) và **`Lưu làng nghề`** (*Save Village* — đồng bộ với hệ thống Bookmark `REQ_12` / tab **`Đã lưu`**).
- Xem các **bài viết & hình ảnh cộng đồng** gắn tag làng nghề này ngay bên dưới.
- Tự động tăng **lượt xem (`view_count`)** mỗi khi truy cập.

---

## 2. Phạm vi (Scope)

### 2.1. In-Scope (Sprint 1 — `REQ_07` / `AV-14`)
- Hiển thị đầy đủ thông tin làng nghề:
  - Ảnh bìa (`Cover Image`)
  - Tên làng nghề (`Village Name`)
  - Huy hiệu **`Đã xác thực`** (chỉ hiển thị khi `is_verified === true`)
  - Lịch sử hình thành (`history_timeline` / `overview`)
  - Địa chỉ (`Address`) & Vùng miền (`Region` — Bắc / Trung / Nam)
  - Giờ mở cửa (`Opening Hours`)
  - Thời lượng gợi ý (`Suggested Duration`)
  - Chi phí dự kiến (`Estimated Cost` — *chỉ là thông tin tham khảo cho chuyến đi*)
  - Danh sách hoạt động trải nghiệm thực tế (`Hands-on Activities`)
- Hiển thị 2 nút hành động nhanh (**Quick Actions**):
  - **`Lập lịch trình với AI`**: Mở AI Chatbot với ngữ cảnh làng nghề hiện tại được nạp sẵn (`village_id`, `slug`, `name`, `address`, `region`, `opening_hours`, `suggested_duration`, `estimated_cost`, `hands_on_activities`).
  - **`Lưu làng nghề`**: Bật/tắt lưu làng nghề qua hệ thống Bookmark dùng chung (`REQ_12` / `US-AV4-002-002`); nhắc đăng nhập nếu là `Guest`.
- Bên dưới phần thông tin: hiển thị các **bài viết & ảnh cộng đồng** ở trạng thái `PUBLISHED` được gắn tag với làng nghề này (`GET /api/v1/posts?village_id=:villageId`).
- Tự động tăng **`view_count`** khi người dùng truy cập trang (`POST /api/v1/villages/:id/view`).

### 2.2. Out-of-Scope
- Đặt vé trực tuyến, đặt tour, giỏ hàng, thanh toán hay mã giảm giá.
- Logic hội thoại nội bộ bên trong AI Chatbot (thuộc `REQ_14` – `REQ_15`; PRD này chỉ đặc tả việc truyền context khi mở Chatbot).
- Bình luận trực tiếp trên trang làng nghề không qua bài viết (theo `PRD-AV4-001`, bình luận nằm dưới các bài viết gắn tag làng nghề).

---

## 3. Phân quyền Người dùng (Permissions Matrix)

| Tính năng | Guest (Chưa đăng nhập) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Xem chi tiết làng nghề (`PUBLISHED`) | ✅ | ✅ | ✅ | ✅ |
| Xem bài viết & ảnh cộng đồng gắn tag | ✅ | ✅ | ✅ | ✅ |
| Tự động tăng `view_count` khi vào trang | ✅ | ✅ | ✅ | ✅ |
| Bấm **`Lập lịch trình với AI`** | ✅ *(Tùy cấu hình)* | ✅ | ✅ | ✅ |
| Bấm **`Lưu làng nghề`** (Bookmark toggle) | ❌ *(Hiện popup đăng nhập)* | ✅ | ✅ | ✅ |
| Xem làng nghề đang `DRAFT` / bị ẩn | ❌ (`404`) | ❌ (`404`) | ❌ (`404`) | ❌ *(Qua CMS `REQ_17`)* |

---

## 4. Luồng Nghiệp vụ Tổng thể

```mermaid
flowchart TD
    A["Người dùng chọn làng nghề từ Bản đồ / Danh sách / Tag bài viết"] --> B["GET /api/v1/villages/:slug (optionalAuth)"]
    B --> C{"Tồn tại & PUBLISHED?"}
    C -- "Không" --> E404["Hiển thị trạng thái 404 Không tìm thấy"]
    C -- "Có" --> D["Hiển thị chi tiết làng nghề:<br/>Ảnh bìa, Tên, badge Đã xác thực, Lịch sử, Địa chỉ, Vùng miền,<br/>Giờ mở cửa, Thời lượng, Chi phí dự kiến, Hoạt động trải nghiệm"]
    D --> V["Gọi nền: POST /api/v1/villages/:id/view<br/>(Tăng view_count; lỗi không làm hỏng trang)"]
    D --> P["GET /api/v1/posts?village_id=:id<br/>Hiển thị bài viết & ảnh cộng đồng gắn tag"]
    D --> ACT{"Thao tác nút hành động nhanh"}
    ACT -- "'Lập lịch trình với AI'" --> AI["Mở AI Chatbot nạp sẵn ngữ cảnh làng nghề (REQ_14)"]
    ACT -- "'Lưu làng nghề'" --> BM{"Đã đăng nhập?"}
    BM -- "Chưa (Guest)" --> LP["Hiện popup Đăng nhập -> REQ_02"]
    BM -- "Rồi" --> TOG["Bật/tắt Bookmark (REQ_12 / US-AV4-002-002)"]
```

---

## 5. Đặc tả Dữ liệu (`craft_villages` / `Village`)

> Các trường cần bổ sung vào model `Village` (`Apex-Backend/prisma/schema.prisma` hiện chưa có các trường chuẩn bị chuyến đi):
- `is_verified: Boolean @default(false)`
- `address: String`
- `opening_hours: String?`
- `suggested_duration: String?`
- `estimated_cost: String?` *(chỉ là chi phí tham khảo chuyến đi — KHÔNG phải giá bán lẻ)*
- `hands_on_activities: Json @default("[]")` *(danh sách hoạt động trải nghiệm)*
- `view_count: Int @default(0)`
- Cờ cá nhân hóa trả về từ API (`optionalAuth`): `is_bookmarked: boolean` (mặc định `false` với `Guest`).

---

## 6. Tóm tắt Hợp đồng API (`/api/v1`)

| Method | Path | Auth | Mô tả |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/villages/:slug` | `optionalAuth` | Lấy đầy đủ thông tin làng nghề `PUBLISHED`, kèm metadata chuyến đi, `view_count` và `is_bookmarked`. |
| `POST` | `/api/v1/villages/:id/view` | `optionalAuth` | Tăng nguyên tử `view_count` (`+1`). Lỗi không chặn việc hiển thị trang. |
| `GET` | `/api/v1/posts?village_id=:id&page=1&limit=10` | `optionalAuth` | Lấy bài viết & ảnh cộng đồng `PUBLISHED` gắn tag làng nghề (`REQ_08`). |
| `POST` | `/api/v1/bookmarks/toggle` *(hoặc `/api/v1/explorer/saved/villages/:villageId`)* | `requireAuth` | Bật/tắt lưu làng nghề đồng bộ với `PRD-AV4-002` (`REQ_12`). |

---

## 7. Danh sách User Stories

| Story ID | Tên User Story | Ưu tiên | File liên kết |
| :--- | :--- | :---: | :--- |
| `US-AV3-001-001` | Xem đầy đủ thông tin chi tiết làng nghề | Must | [US-AV3-001-001](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-001%20-%20View%20Craft%20Village%20Detail%20Information.md) |
| `US-AV3-001-002` | Nút hành động nhanh: Lập lịch trình với AI & Lưu làng nghề | Must | [US-AV3-001-002](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-002%20-%20Quick%20Actions%20Plan%20Trip%20with%20AI%20and%20Save%20Village.md) |
| `US-AV3-001-003` | Xem bài viết cộng đồng gắn tag & Tự động tăng lượt xem | Must | [US-AV3-001-003](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-003%20-%20View%20Tagged%20Community%20Posts%20and%20Increment%20View%20Count.md) |

---

## 8. Yêu cầu Phi chức năng, Guardrails & Câu hỏi Mở

- **Hiệu năng (KPI):** Tải trang chi tiết **< 2s** (và trên thiết bị di động/4G trung bình **< 3s**); ảnh bìa tối ưu CDN/lazy-load.
- **Phi thương mại:** Tuyệt đối không có giỏ hàng, thanh toán, đặt vé trực tuyến hay mã giảm giá.
- **Quyền riêng tư & Ghi công:** Tuân thủ **Nghị định 13/2023/NĐ-CP**; tôn trọng `consent_verified` và `attribution_name` đối với tư liệu nghệ nhân/cộng đồng.
- **Khả năng truy cập (Accessibility):** Độ tương phản màu **WCAG >= 4.5:1**, dùng bảng màu *Imperial Jade & Gold* (`Apex-Frontend/DESIGN.md`); vùng chạm nút hành động nhanh tối thiểu `44×44px`.
- **Câu hỏi mở cần chốt:**
  - [ ] Cơ chế chống đếm trùng `view_count` (tăng mỗi lần mở trang hay giới hạn theo session/IP/user).
  - [ ] Nút **`Lập lịch trình với AI`** có cho phép `Guest` sử dụng hay bắt buộc đăng nhập (`REQ_14`).
  - [ ] Đồng nhất đường dẫn API bookmark giữa `PRD-AV4-002` và `Apex-Backend` (`/api/v1/bookmarks/toggle` hay `/api/v1/explorer/saved/villages/:villageId`).
