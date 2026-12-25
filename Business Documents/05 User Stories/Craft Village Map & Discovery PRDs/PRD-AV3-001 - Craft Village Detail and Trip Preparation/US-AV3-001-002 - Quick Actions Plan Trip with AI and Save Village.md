# US-AV3-001-002 — Nút hành động nhanh: Lập lịch trình với AI & Lưu làng nghề

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-002` |
| **Parent PRD** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | `Guest` *(nhắc đăng nhập khi bấm Lưu làng nghề)*, `Member`, `Artisan`, `Admin` |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `REQ_12` / `AV-19` (`US-AV4-002-002` Bookmark dùng chung), `REQ_14` – `REQ_15` (AI Trip Planner), `REQ_02` / `AV-9` (Đăng nhập) |

---

## 1. User Story

> **Là một** người dùng đang xem trang chi tiết làng nghề,  
> **Tôi muốn** bấm **`Lập lịch trình với AI`** để mở Chatbot AI được nạp sẵn ngữ cảnh làng nghề, hoặc bấm **`Lưu làng nghề`** để lưu vào hồ sơ cá nhân,  
> **Để** nhanh chóng chuyển từ bước khám phá sang lên kế hoạch tham quan thực tế.

---

## 2. Preconditions & Entry Points

- **Entry Point:** **Trang Chi tiết Làng nghề (`REQ_07` / `US-AV3-001-001`)** — cụm 2 nút hành động nhanh **`Lập lịch trình với AI`** và **`Lưu làng nghề`**.
- **Target Precondition:** Làng nghề đang xem ở trạng thái `status = 'ACTIVE'` và `deleted_at IS NULL`.
- **Auth Context:**
  - **`Lập lịch trình với AI`:** Cho phép mở cho cả `Guest` và người dùng đã đăng nhập *(theo chính sách cấu hình của `REQ_14`)*.
  - **`Lưu làng nghề`:** Chỉ người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`); `Guest` được nhắc đăng nhập.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Vị trí & Kích thước | Hiển thị nổi bật 2 nút **`Lập lịch trình với AI`** và **`Lưu làng nghề`** trên trang chi tiết làng nghề (vùng chạm tối thiểu `44×44px`). |
| **BR-02** | Truyền ngữ cảnh AI | Khi bấm **`Lập lịch trình với AI`**, mở AI Chatbot đã nạp sẵn payload: `{ village_id, slug, name, address, province, region, opening_hours, visit_duration_minutes, estimated_cost, experiences }` (lưu phiên chat với `chat_sessions.village_id`). |
| **BR-03** | Đồng bộ Lưu làng nghề | **`Lưu làng nghề`** lưu vào bảng **`saved_villages`** (đồng bộ với `REQ_12` / `US-AV4-002-002`) để tự động xuất hiện trong tab **`Đã lưu`** của hồ sơ (`REQ_03`). |
| **BR-04** | Chặn Guest | `Guest` chưa đăng nhập bấm **`Lưu làng nghề`** KHÔNG được gửi request ghi lên server; hiển thị popup nhắc đăng nhập điều hướng về trang Login (`REQ_02`) kèm `returnUrl`. |
| **BR-05** | Optimistic UI & Rollback | Với người dùng đã đăng nhập, cập nhật trạng thái nút ngay và đối chiếu response server; nếu lỗi (`5xx`, `401`, `403 ACCOUNT_LOCKED`, `404`), hoàn tác (rollback) và báo toast lỗi. |
| **BR-06** | Chống bấm đúp | Tạm khóa nút **`Lưu làng nghề`** trong lúc request toggle đang chạy để tránh gửi lặp. |

---

## 4. User Flows

### 4.1. Happy Path — Bấm `Lập lịch trình với AI`
1. Người dùng đang xem trang chi tiết một làng nghề `ACTIVE`.
2. Người dùng nhấn nút **`Lập lịch trình với AI`**.
3. Hệ thống mở AI Chatbot và nạp sẵn thông tin làng nghề hiện tại để người dùng tạo lịch trình ngay mà không cần nhập lại tên hay chi tiết.

### 4.2. Happy Path — Bấm `Lưu làng nghề` (đã đăng nhập)
1. Người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`) nhấn nút **`Lưu làng nghề`**.
2. Nút chuyển trạng thái ngay (`Đã lưu`) và tạm khóa chống bấm đúp.
3. Server lưu bookmark thành công; làng nghề xuất hiện trong tab **`Đã lưu`** ở Hồ sơ cá nhân (`REQ_03`). Nhấn lại sẽ bỏ lưu tương tự.

### 4.3. Alternate Flow — `Guest` bấm `Lưu làng nghề`
1. `Guest` chưa đăng nhập nhấn **`Lưu làng nghề`**.
2. Không có request ghi nào được gửi lên server.
3. Hệ thống mở popup `"Đăng nhập để lưu làng nghề"` với nút điều hướng sang trang Login (`REQ_02`) kèm `returnUrl`.

### 4.4. Error Flow — Lỗi API khi lưu
1. Request lưu/bỏ lưu thất bại (`5xx`, `401`, `403 ACCOUNT_LOCKED`, `404`).
2. Nút tự động rollback về trạng thái trước đó và hiển thị toast thông báo lỗi thân thiện.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Nút chính (`Lập lịch trình với AI`):** Nền `#17634B` (`colors.brand.jadeGreen`), chữ `#FFFDF5`, vùng chạm `>= 44×44px`.
- **Nút phụ (`Lưu làng nghề`):** Viền `#17634B` (chưa lưu) / nền nhấn `#F6EBC9` & icon bookmark tô kín (đã lưu), vùng chạm `>= 44×44px`.
- **4 Required UI States:**
  - **Loading:** Tạm khóa nút **`Lưu làng nghề`** trong lúc request đang xử lý.
  - **Loaded:** Hiển thị rõ trạng thái `Lưu làng nghề` / `Đã lưu` và nút **`Lập lịch trình với AI`**.
  - **Empty:** Không áp dụng riêng (hiển thị luôn trên trang chi tiết làng nghề).
  - **Error:** Toast báo lỗi khi lưu/bỏ lưu thất bại; thông báo thân thiện nếu AI Chatbot chưa khả dụng.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Happy Path — Bấm `Lập lịch trình với AI`):**  
   **Given** người dùng đang xem trang chi tiết một làng nghề `ACTIVE`,  
   **When** người dùng bấm nút **`Lập lịch trình với AI`**,  
   **Then** AI Chatbot mở ra kèm ngữ cảnh làng nghề hiện tại được nạp sẵn để tạo lịch trình ngay mà không cần nhập lại thông tin.

2. **AC-02 (Happy Path — Bấm `Lưu làng nghề` khi đã đăng nhập):**  
   **Given** `Member`, `Artisan` hoặc `Admin` đã đăng nhập đang xem chi tiết làng nghề `ACTIVE`,  
   **When** bấm **`Lưu làng nghề`** (hoặc bấm lại để bỏ lưu),  
   **Then** trạng thái trong `saved_villages` được bật/tắt thành công, nhãn nút cập nhật ngay (`Đã lưu` / `Lưu làng nghề`) và đồng bộ với tab **`Đã lưu`** trong Profile.

3. **AC-03 (`Guest` bấm `Lưu làng nghề`):**  
   **Given** `Guest` chưa đăng nhập đang xem trang chi tiết làng nghề,  
   **When** bấm **`Lưu làng nghề`**,  
   **Then** hiển thị popup `"Đăng nhập để lưu làng nghề"`, không gọi API ghi và trạng thái nút không thay đổi.

4. **AC-04 (Lỗi API khi lưu):**  
   **Given** người dùng đã đăng nhập bấm **`Lưu làng nghề`** nhưng API bị lỗi,  
   **When** nhận response lỗi,  
   **Then** trạng thái nút rollback về ban đầu và hiển thị toast thông báo lỗi.

5. **AC-05 (Chống bấm đúp khi toggle):**  
   **Given** người dùng đang gửi request **`Lưu làng nghề`**,  
   **When** nhấn liên tiếp nhiều lần vào nút trong lúc đang chờ phản hồi,  
   **Then** chỉ có 1 request duy nhất được gửi đi.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-ACT-01` | Nhấn **`Lập lịch trình với AI`** từ trang chi tiết làng nghề | Mở AI Chatbot kèm ngữ cảnh làng nghề hiện tại |
| `TC-ACT-02` | `Member` nhấn **`Lưu làng nghề`** | Chuyển sang `Đã lưu` và xuất hiện trong tab **`Đã lưu`** của Profile |
| `TC-ACT-03` | `Member` nhấn lại nút `Đã lưu` | Bỏ lưu thành công, đồng bộ mất khỏi tab **`Đã lưu`** |
| `TC-ACT-04` | `Guest` nhấn **`Lưu làng nghề`** | Hiện popup nhắc đăng nhập kèm `returnUrl`, không gửi request ghi |
| `TC-ACT-05` | Giả lập lỗi `5xx` khi nhấn **`Lưu làng nghề`** | Rollback trạng thái nút về cũ + hiện toast báo lỗi |
| `TC-ACT-06` | Nhấn đúp nhanh nút **`Lưu làng nghề`** | Chỉ gửi 1 request duy nhất, nút khóa trong lúc chờ |
