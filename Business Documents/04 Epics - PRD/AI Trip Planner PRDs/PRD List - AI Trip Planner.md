# Danh mục PRD — Epic AV-5: Lập lịch trình AI (AI Trip Planner)

> **Dự án:** Apex Culture — **Nền tảng Khám phá, Trải nghiệm & Lập lịch trình AI cho Làng nghề Truyền thống Việt Nam**  
> **Phạm vi:** Phiên bản tinh gọn **20 REQ** — 5 Epics, 3 vai trò đăng nhập cốt lõi (`Member`, `Artisan`, `Admin`) + `Guest`, **2 Sprints** (Sprint 2: 29/12/2026 – 05/01/2027)  
> **Jira Epic:** `AV-5` — AI Trip Planner (`REQ_14` – `REQ_15`)  
> **Thư mục gốc:** `Apex-document/Business Documents/`  
> **Cập nhật lần cuối:** `2026-12-28`  
> **Mục đích tài liệu:** Danh mục tổng hợp các PRD thuộc Epic `AV-5`, làm nguồn sự thật duy nhất (Single Source of Truth) cho AI Agent và đội ngũ Full-stack trên `Apex-Backend` và `Apex-Frontend`.

---

## 1. Tầm nhìn & Phạm vi Epic `AV-5`

Epic `AV-5` cung cấp trợ lý **AI Trip Planner** lấy **dữ liệu thật trực tiếp từ bảng `craft_villages`** (địa chỉ, giờ mở cửa, hoạt động trải nghiệm, chi phí dự kiến) để:
- Gợi ý lịch trình tham quan thực tế chia theo khung giờ (**Sáng / Trưa / Chiều**) kèm đường dẫn về trang Chi tiết Làng nghề (`AV-14`).
- Lưu lịch sử chat theo phiên (`session`), hỗ trợ hỏi tiếp/tinh chỉnh lịch trình (**3–5 tin nhắn gần nhất**) và lưu lịch trình yêu thích vào mục **`Lịch trình của tôi` (`My Itineraries`)** trong hồ sơ cá nhân.

| Vai trò | Enum hệ thống (`users.role`) | Quyền hạn cốt lõi trong Epic `AV-5` |
| :--- | :--- | :--- |
| **Guest** | *(Chưa đăng nhập)* | Mở widget chat & hỏi nhanh nếu được phép thử nghiệm; được nhắc đăng nhập khi lưu lịch sử phiên dài hạn hoặc bấm **`Lưu lịch trình này`**. |
| **Member** | `MEMBER` | Tạo/gửi prompt, hỏi tiếp tinh chỉnh theo phiên, xem/xóa **chỉ lịch sử chat & lịch trình đã lưu của chính mình**. |
| **Artisan** | `ARTISAN` | Toàn bộ quyền của `Member`. |
| **Admin** | `ADMIN` | Toàn bộ quyền của `Member`; quản trị dữ liệu gốc `craft_villages` làm ngữ cảnh cho AI (`REQ_17`). |

> **Lưu ý phạm vi:** Trong MVP **KHÔNG** dùng Vector DB/RAG phức tạp — Backend trích xuất từ khóa (tên làng nghề/vùng miền/thời lượng), truy vấn trực tiếp bảng `craft_villages`, rồi gửi ngữ cảnh sang AI Model API (hoặc Mock AI API).

---

## 2. Danh sách PRD thuộc Epic `AV-5`

### 2.1. PRD do `LN` — Lê Minh Nhật (`minhnhatle218@gmail.com`) phụ trách (Sprint 2)

| PRD ID | Tài liệu PRD | REQ ID | Jira Story | Ưu tiên | Sprint | Phụ trách | User Stories liên kết |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **PRD-AV5-001** | [PRD-AV5-001 - AI Itinerary Chat.md](./PRD-AV5-001%20-%20AI%20Itinerary%20Chat.md) | `REQ_14` | `AV-21` | **Must** | Sprint 2 | LN | • [US-AV5-001-001](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat/US-AV5-001-001%20-%20Launch%20AI%20Trip%20Planner%20and%20Use%20Quick%20Prompts.md)<br>• [US-AV5-001-002](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat/US-AV5-001-002%20-%20Submit%20Trip%20Preferences%20and%20Generate%20DB-Grounded%20Itinerary.md)<br>• [US-AV5-001-003](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat/US-AV5-001-003%20-%20Display%20Itinerary%20Links%20and%20Handle%20Missing%20Villages.md) |
| **PRD-AV5-002** | [PRD-AV5-002 - Follow-up Chat and Save Itinerary.md](./PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary.md) | `REQ_15` | `AV-22` | **Must** | Sprint 2 | LN | • [US-AV5-002-001](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AV5-002-001%20-%20Persist%20Session%20History%20and%20Send%20Follow-up%20Refinements.md)<br>• [US-AV5-002-002](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AV5-002-002%20-%20Save%20and%20Manage%20My%20Itineraries%20in%20Profile.md)<br>• [US-AV5-002-003](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary/US-AV5-002-003%20-%20Enforce%20User%20Ownership%20for%20Chat%20History%20and%20Itineraries.md) |

---

## 3. Phụ thuộc chéo giữa các Epic

| REQ / Jira | Epic | Tác động phụ thuộc |
| :--- | :--- | :--- |
| `REQ_07` / `AV-14` (LN) | Craft Village Map & Discovery | Nút **`Lập lịch trình tại đây` (`Plan a trip here`)** trên trang Chi tiết Làng nghề mở widget AI đã nạp sẵn ngữ cảnh làng nghề; kết quả AI link ngược về trang `AV-14`. |
| `REQ_03` / `AV-10` | User & Account Management | Trang Profile chứa mục **`Lịch trình của tôi` (`My Itineraries`)** hiển thị và cho phép xóa các lịch trình đã lưu. |
| `REQ_17` / `AV-24` | Content Management (CMS) | Admin thêm/sửa/ẩn dữ liệu `craft_villages` — nguồn dữ liệu duy nhất cho AI truy vấn. |
| `AV-29`, `AV-30` (HS) | Set up Project | Nền tảng Backend (Docker, Prisma, PostgreSQL, `/api/v1` envelope) và FE `HttpService`. |

---

## 4. Quy chuẩn Kỹ thuật Dùng chung

1. **API Base Path:** `/api/v1` (Node.js + Express + TypeScript + Zod + Prisma ORM + PostgreSQL).
2. **Response Envelope:**
   - Thành công: `{ "success": true, "data": { ... }, "meta": { ... } }`
   - Lỗi: `{ "success": false, "error": { "code": "...", "message": "...", "details": ... } }`
3. **Bảo mật & Quyền riêng tư:** Tuân thủ **Nghị định 13/2023/NĐ-CP**; bắt buộc kiểm tra **quyền sở hữu (`user_id === currentUser.id`)** trên mọi endpoint đọc/ghi/xóa lịch sử chat và lịch trình đã lưu (`403` / `404` khi truy cập trái phép).
4. **Phi thương mại:** AI chỉ gợi ý lịch trình trải nghiệm và chi phí dự kiến tham khảo — không đặt vé, không giỏ hàng, không thanh toán.
5. **UI/UX Tokens (`Apex-Frontend/DESIGN.md`):** *Imperial Jade & Gold* (`#FAF6E9`, `#FFFDF5`, `#17634B`, `#183F32`, `#D6B85A`). Đảm bảo đủ **4 trạng thái UI**: `Loading`, `Loaded`, `Empty`, `Error`.
