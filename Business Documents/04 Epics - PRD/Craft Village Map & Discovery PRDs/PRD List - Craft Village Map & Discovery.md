# Danh mục PRD — Epic AV-3: Bản đồ & Khám phá Làng nghề (Craft Village Map & Discovery)

> **Dự án:** Apex Culture — **Nền tảng Khám phá, Trải nghiệm & Lập lịch trình AI cho Làng nghề Truyền thống Việt Nam** (*tương tự TripAdvisor / Riviu chuyên biệt cho làng nghề*)  
> **Phạm vi:** Phiên bản tinh gọn **20 REQ** — 5 Epics, 3 vai trò đăng nhập cốt lõi (`Member`, `Artisan`, `Admin`) + `Guest`, **2 Sprints** (Sprint 1: 22/12 – 29/12/2026, Sprint 2: 30/12 – 05/01/2027)  
> **Jira Epic:** `AV-3` — Craft Village Map & Discovery (`REQ_04` – `REQ_07`)  
> **Thư mục gốc:** `Apex-document/Business Documents/`  
> **Cập nhật lần cuối:** `2026-12-24` *(đã đồng bộ với `RFP v2.1` & `Persona` mới nhất của `ThuyTrang27` trên `origin/main`)*  
> **Mục đích tài liệu:** Danh mục tổng hợp các PRD thuộc Epic `AV-3`, làm nguồn sự thật duy nhất (Single Source of Truth) cho AI Agent và đội ngũ Full-stack trên `Apex-Backend` và `Apex-Frontend`.

---

## 1. Tầm nhìn Sản phẩm & Vai trò Người dùng

**Apex Culture** kết nối người trẻ đam mê trải nghiệm văn hóa, cộng tác viên sáng tạo nội dung và nghệ nhân/đại diện xưởng nghề trên khắp 3 miền Bắc – Trung – Nam. Trong Epic `AV-3`, người dùng tìm kiếm, lọc theo vùng miền/loại hình nghề, khám phá bản đồ tương tác và xem **trang chi tiết làng nghề đầy đủ** để chuẩn bị cho chuyến đi thực tế và mở nhanh trợ lý **AI Trip Planner** dùng dữ liệu thật từ bảng `craft_villages`.

| Vai trò | Enum hệ thống (`users.role`) | Quyền hạn cốt lõi trong Epic `AV-3` |
| :--- | :--- | :--- |
| **Guest** | *(Chưa đăng nhập)* | Tìm kiếm, lọc, xem bản đồ, xem chi tiết làng nghề, xem bài viết cộng đồng gắn tag, tăng `view_count`, bấm **`Lập lịch trình với AI`** *(tùy chính sách đăng nhập)*. Được nhắc đăng nhập khi bấm **`Lưu làng nghề`**. |
| **Member** | `MEMBER` | Toàn bộ quyền của `Guest` + lưu/bỏ lưu làng nghề yêu thích (**`Lưu làng nghề`**, đồng bộ với `REQ_12` / tab **`Đã lưu`** trong hồ sơ cá nhân). |
| **Artisan** | `ARTISAN` | Toàn bộ quyền của `Member` (nghệ nhân/đại diện xưởng đã xác minh có huy hiệu **`Nghệ nhân xác thực`**). |
| **Admin** | `ADMIN` | Toàn bộ quyền của `Member` + quản lý dữ liệu `craft_villages` (tọa độ, giờ mở cửa, chi phí dự kiến, hoạt động trải nghiệm, trạng thái xác thực) qua CMS (`REQ_17`). |

> **Lưu ý phạm vi (theo `RFP v2.1`):** Vai trò `Teacher`, tính năng `Quiz` / bài học / `Audio TTS` / `Offline PWA` / thương mại điện tử (giỏ hàng, thanh toán, đặt vé online) **KHÔNG** nằm trong phạm vi MVP.

---

## 2. Danh sách PRD thuộc Epic `AV-3`

### 2.1. PRD do `LN` — Lê Minh Nhật (`minhnhatle218@gmail.com`) phụ trách (Sprint 1)

| PRD ID | Tài liệu PRD | REQ ID | Jira Story | Ưu tiên | Sprint | Phụ trách | User Stories liên kết |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV3-001** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation.md](./PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) | `REQ_07` | `AV-14` | **Must** | Sprint 1 | LN | • [US-AV3-001-001](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-001%20-%20View%20Craft%20Village%20Detail%20Information.md)<br>• [US-AV3-001-002](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-002%20-%20Quick%20Actions%20Plan%20Trip%20with%20AI%20and%20Save%20Village.md)<br>• [US-AV3-001-003](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation/US-AV3-001-003%20-%20View%20Tagged%20Community%20Posts%20and%20Increment%20View%20Count.md) |

### 2.2. PRD do `NA` — Nguyễn Thị Ngọc Anh phụ trách (Sprint 1)

| PRD ID | Tài liệu PRD | REQ ID | Jira Story | Ưu tiên | Sprint | Phụ trách | User Stories liên kết |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV3-002** | [PRD-AV3-002 - Interactive Craft Village Map.md](./PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map.md) | `REQ_06` | `AV-13` | **Must** | Sprint 1 | NA | • [US-AV3-002-001](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map/US-AV3-002-001%20-%20Display%20Approved%20Craft%20Village%20Markers%20with%20Zoom%20and%20Pan.md)<br>• [US-AV3-002-002](../../05%20User%20Stories/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-002%20-%20Interactive%20Craft%20Village%20Map/US-AV3-002-002%20-%20Preview%20Village%20Quick%20Info%20Drawer%20and%20Navigate%20to%20Detail.md) |

### 2.3. Các yêu cầu liền kề trong Epic `AV-3`

| REQ ID | Jira Story | Tóm tắt | Sprint | Quan hệ với `PRD-AV3-001` & `PRD-AV3-002` |
| :--- | :---: | :--- | :---: | :--- |
| `REQ_04` – `REQ_05` | `AV-11` – `AV-12` | Tìm kiếm và lọc `craft_villages` theo vùng miền / loại hình nghề | Sprint 1 | Đồng bộ marker trên bản đồ tương tác (`PRD-AV3-002`) và điều hướng trực tiếp vào trang chi tiết làng nghề (`PRD-AV3-001`). |

### 2.4. Phụ thuộc chéo giữa các Epic

| REQ / Jira | Epic | Tác động phụ thuộc |
| :--- | :--- | :--- |
| `REQ_08` / `AV-15` (LN) | Social Feed & Community Sharing | Hiển thị các bài viết và hình ảnh cộng đồng gắn tag làng nghề bằng component Post Card dùng chung. |
| `REQ_12` / `AV-19` (NT) | Social Feed & Community Sharing | Quản lý luồng Bookmark (`bookmarks`) & Share dùng chung cho nút **`Lưu làng nghề`**. |
| `REQ_14` – `REQ_15` | AI Trip Planner | Nhận ngữ cảnh làng nghề khi người dùng bấm **`Lập lịch trình với AI`** (dựa trên DB `craft_villages`, không dùng Vector DB/RAG phức tạp trong MVP). |
| `REQ_17` | Content Management (CMS) | Admin quản trị dữ liệu gốc `craft_villages` (`opening_hours`, `estimated_cost`, `hands_on_activities`, `is_verified`). |
| `AV-29`, `AV-30` (HS) | Set up Project | Nền tảng Backend (Docker, Prisma, PostgreSQL, seed 5–10 làng nghề mẫu, `/api/v1`) và FE `HttpService`. |

---

## 3. Quy chuẩn Kỹ thuật Dùng chung

1. **API Base Path:** `/api/v1` (Node.js + Express + TypeScript + Zod + Prisma ORM + PostgreSQL).
2. **Response Envelope:**
   - Thành công: `{ "success": true, "data": { ... }, "meta": { "page": 1, "limit": 20, "total": 42, "has_more": true } }`
   - Lỗi: `{ "success": false, "error": { "code": "...", "message": "...", "details": ... } }`
3. **Middleware xác thực:** `optionalAuth` cho thao tác đọc công khai (`GET` chi tiết làng nghề, bài viết gắn tag); `requireAuth` cho thao tác ghi (`Lưu làng nghề`, trả `401` / `403 ACCOUNT_LOCKED`).
4. **UI/UX Tokens (`Apex-Frontend/DESIGN.md`):** *Imperial Jade & Gold* (`#FAF6E9`, `#FFFDF5`, `#17634B`, `#183F32`, `#D6B85A`, `#C0392B`). Đảm bảo đủ **4 trạng thái UI**: `Loading`, `Loaded`, `Empty`, `Error`.
5. **Quyền riêng tư & Đạo đức (Nghị định 13/2023/NĐ-CP):** API công khai không lộ `email`, `phone`, `password_hash`, `business_license_url`; chỉ trả `{ id, full_name, avatar_url, role, is_verified_artisan }`. Tôn trọng `consent_verified` và `attribution_name` cho tư liệu nghệ nhân/cộng đồng.
