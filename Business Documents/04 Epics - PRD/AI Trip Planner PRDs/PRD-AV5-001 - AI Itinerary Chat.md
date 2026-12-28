# PRD-AV5-001 — Trợ lý AI Gợi ý Lịch trình (AI Itinerary Chat)

| Trường thông tin | Giá trị |
| :--- | :--- |
| **PRD ID** | `PRD-AV5-001` |
| **Epic** | `AV-5` — AI Trip Planner |
| **Requirement / Jira** | `REQ_14` / `AV-21` — *"As a user, I want to enter my trip preferences (target village/region, duration, estimated budget) into the AI Chatbot to receive a realistic itinerary based on data in the Database."* |
| **Ưu tiên / Sprint** | **Must** — Sprint 2 (29/12/2026 – 05/01/2027) |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Trạng thái** | Ready for Development |
| **Phiên bản** | v1.0 (2026-12-28) |
| **Repository liên quan** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Mục tiêu Nghiệp vụ & Bài toán

Người trẻ muốn đi trải nghiệm làng nghề thường mất 25–30 phút tự tra Google Maps, bài review và blog để ghép thành lịch trình thực tế. Nếu dùng AI đại trà không nối dữ liệu thật, AI rất dễ "bịa" (hallucinate) giờ mở cửa, địa chỉ hoặc tên làng nghề không có thật.

**Mục tiêu:** Xây dựng Chatbot **`AI Trip Planner`** dựa trên **dữ liệu thật trong bảng `craft_villages`** giúp người dùng:
- Mở nhanh từ widget trên giao diện chính **hoặc** nút **`Plan a trip here` (`Lập lịch trình tại đây`)** trên từng trang Chi tiết Làng nghề (`AV-14`).
- Chọn nhanh các mẫu gợi ý (**quick prompt templates**) hoặc tự nhập sở thích chuyến đi (làng nghề/vùng miền, thời lượng, ngân sách dự kiến).
- Nhận về lịch trình **theo khung giờ (`Sáng / Trưa / Chiều`)** có link trực tiếp về trang Chi tiết Làng nghề; nếu làng nghề chưa có trong DB thì phản hồi lịch sự và gợi ý các làng nghề sẵn có.

---

## 2. Phạm vi (Scope)

### 2.1. In-Scope (Sprint 2 — `REQ_14` / `AV-21`)
- Hiển thị widget chat **`AI Trip Planner`** trên giao diện chính.
- Hiển thị nút **`Plan a trip here`** trên mỗi trang Chi tiết Làng nghề (`AV-14`) để mở widget nạp sẵn ngữ cảnh làng nghề đó.
- Cung cấp các **quick prompt templates** gợi ý sẵn, ví dụ:
  - *"Lên lịch trình 1 ngày tham quan Làng gốm Thanh Hà"* (`"Plan a 1-day trip to Thanh Ha Pottery Village"`)
  - *"Gợi ý 2 làng nghề ở miền Trung cho dịp cuối tuần"* (`"Suggest 2 craft villages in Central Vietnam for the weekend"`)
- Kiểm tra prompt hợp lệ (không rỗng sau khi trim, nằm trong giới hạn ký tự) và hiển thị hiệu ứng **đang nhập / đang xử lý (typing/loading indicator)**.
- Backend trích xuất từ khóa (**tên làng nghề / vùng miền / thời lượng / ngân sách dự kiến**), truy vấn bảng **`craft_villages`** (`address`, `opening_hours`, `activities`, `cost`), rồi gửi ngữ cảnh sang **AI Model API** (hoặc **Mock AI API**) để sinh lịch trình theo khung giờ **Sáng / Trưa / Chiều** (*Morning / Noon / Afternoon*).
- Hiển thị lịch trình rõ ràng kèm **liên kết trực tiếp đến trang Chi tiết Làng nghề** (`AV-14`).
- Nếu người dùng hỏi làng nghề **không có trong Database**: trả lời lịch sự, nói rõ chưa có dữ liệu và **gợi ý các làng nghề khả dụng** trong DB.

### 2.2. Out-of-Scope
- Lưu lịch sử chat theo phiên, hỏi tiếp tinh chỉnh lịch trình và lưu vào mục `My Itineraries` *(thuộc `PRD-AV5-002` / `AV-22`)*.
- Triển khai Vector DB / RAG phức tạp.
- Đặt vé, đặt tour, giỏ hàng hoặc thanh toán online.

---

## 3. Phân quyền Người dùng (Permissions Matrix)

| Tính năng | Guest (Chưa đăng nhập) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Mở widget **`AI Trip Planner`** & xem quick prompts | ✅ *(Hoặc nhắc đăng nhập tùy cấu hình)* | ✅ | ✅ | ✅ |
| Bấm **`Plan a trip here`** từ trang làng nghề (`AV-14`) | ✅ *(Tùy cấu hình)* | ✅ | ✅ | ✅ |
| Gửi prompt & nhận lịch trình dựa trên DB | ✅ *(Tùy cấu hình)* | ✅ | ✅ | ✅ |
| Chuyển sang lưu phiên/lịch trình (`AV-22`) | ❌ *(Nhắc đăng nhập)* | ✅ | ✅ | ✅ |

---

## 4. Luồng Nghiệp vụ Tổng thể

```mermaid
flowchart TD
    A1["Người dùng mở widget 'AI Trip Planner' trên UI chính"] --> B["Hiển thị Quick Prompt Templates + ô nhập prompt"]
    A2["Người dùng bấm 'Plan a trip here' ở trang làng nghề (AV-14)"] --> B
    B --> C["Gửi prompt -> Validate không rỗng & giới hạn ký tự"]
    C -- "Không hợp lệ" --> E1["Báo lỗi inline, không gọi API"]
    C -- "Hợp lệ" --> L["Hiện typing/loading indicator<br/>POST /api/v1/ai-planner/chat"]
    L --> K["Backend trích xuất từ khóa<br/>(làng nghề / vùng miền / thời lượng / ngân sách)"]
    K --> Q["Truy vấn bảng craft_villages (chỉ bản ghi PUBLISHED/ACTIVE)"]
    Q --> F{"Tìm thấy làng nghề khớp?"}
    F -- "Không" --> M["Phản hồi lịch sự + gợi ý các làng nghề đang có trong DB"]
    F -- "Có" --> AI["Gửi context (address, opening_hours, activities, cost)<br/>tới AI Model API / Mock AI API"]
    AI --> R["Trả về lịch trình Sáng / Trưa / Chiều<br/>kèm link tới trang Chi tiết Làng nghề (AV-14)"]
```

---

## 5. Quy tắc Nghiệp vụ & Dữ liệu

1. **BR-01 (Validate prompt):** Loại bỏ khoảng trắng đầu/cuối; từ chối chuỗi rỗng hoặc vượt giới hạn ký tự (ví dụ tối đa `500` ký tự) bằng `400 VALIDATION_ERROR`.
2. **BR-02 (DB-Grounded Only):** AI chỉ được nhận và sử dụng dữ liệu từ các bản ghi `craft_villages` đang hiển thị công khai (`PUBLISHED`/`ACTIVE`). Không tự bịa địa chỉ, giờ mở cửa hoặc chi phí không có trong context.
3. **BR-03 (Chống bịa làng nghề):** Khi truy vấn `craft_villages` không ra kết quả khớp, AI phản hồi lịch sự và trả kèm danh sách 2–5 làng nghề khả dụng để người dùng chọn lại.
4. **BR-04 (Phi thương mại):** Ngân sách / chi phí dự kiến trong lịch trình chỉ mang tính **tham khảo**, không hiển thị nút đặt tour hay thanh toán.
5. **BR-05 (Fallback Mock AI):** Nếu chưa cấu hình API key AI hoặc AI bên ngoài timeout, Backend có thể chuyển sang Mock AI API chuẩn hóa (dùng đúng dữ liệu thật từ `craft_villages`) hoặc trả lỗi thân thiện kèm nút **Thử lại (`Retry`)**.

---

## 6. Hợp đồng API Đề xuất (`/api/v1`)

| Method | Path | Auth | Mô tả |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/ai-planner/chat` | `optionalAuth` / `requireAuth` | Nhận `prompt`, `village_id` *(tùy chọn khi mở từ `AV-14`)*, trả về `reply`, danh sách khung giờ `itinerary` (`morning`, `noon`, `afternoon`) và mảng `villages` kèm `slug` để render link. |

---

## 7. Danh sách User Stories

| Story ID | Tên User Story | Ưu tiên | File liên kết |
| :--- | :--- | :---: | :--- |
| `US-AV5-001-001` | Mở widget AI Trip Planner & chọn Quick Prompt Templates | Must | [US-AV5-001-001](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat/US-AV5-001-001%20-%20Launch%20AI%20Trip%20Planner%20and%20Use%20Quick%20Prompts.md) |
| `US-AV5-001-002` | Nhập sở thích chuyến đi & tạo lịch trình từ dữ liệu DB | Must | [US-AV5-001-002](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat/US-AV5-001-002%20-%20Submit%20Trip%20Preferences%20and%20Generate%20DB-Grounded%20Itinerary.md) |
| `US-AV5-001-003` | Hiển thị lịch trình có link làng nghề & xử lý khi không có trong DB | Must | [US-AV5-001-003](../../05%20User%20Stories/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat/US-AV5-001-003%20-%20Display%20Itinerary%20Links%20and%20Handle%20Missing%20Villages.md) |

---

## 8. Yêu cầu Phi chức năng & Câu hỏi Mở

- **Hiệu năng:** Hiển thị typing/loading indicator ngay lập tức (`< 100ms`); timeout API AI hợp lý (ví dụ `15–20s`) kèm fallback/thử lại.
- **Bảo mật:** Không commit API key AI vào repo; luôn validate input bằng Zod và giới hạn rate-limit nếu dùng AI API trả phí.
- **Câu hỏi mở:**
  - [ ] Giới hạn ký tự chính xác của prompt (đề xuất `500` ký tự).
  - [ ] Cho phép `Guest` gửi tối đa bao nhiêu prompt dùng thử hay bắt buộc đăng nhập ngay.
