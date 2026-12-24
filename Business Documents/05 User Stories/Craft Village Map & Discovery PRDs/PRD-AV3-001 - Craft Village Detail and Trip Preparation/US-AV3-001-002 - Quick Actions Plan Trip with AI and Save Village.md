# US-AV3-001-002 — Nút hành động nhanh: Lập lịch trình với AI & Lưu làng nghề

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV3-001-002` |
| **PRD cha** | [PRD-AV3-001 - Craft Village Detail and Trip Preparation](../../../04%20Epics%20-%20PRD/Craft%20Village%20Map%20%26%20Discovery%20PRDs/PRD-AV3-001%20-%20Craft%20Village%20Detail%20and%20Trip%20Preparation.md) |
| **REQ / Jira** | `REQ_07` / `AV-14` (Epic `AV-3`: Craft Village Map & Discovery — Sprint 1) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest` *(nhắc đăng nhập khi bấm Lưu làng nghề)*, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `REQ_12` / `AV-19` (`US-AV4-002-002` Bookmark dùng chung), `REQ_14` – `REQ_15` (AI Trip Planner), `REQ_02` / `AV-9` (Đăng nhập) |

---

## 1. User Story

> **Là một** người dùng đang xem trang chi tiết làng nghề,  
> **Tôi muốn** bấm **`Lập lịch trình với AI`** để mở Chatbot AI được nạp sẵn ngữ cảnh làng nghề, hoặc bấm **`Lưu làng nghề`** để lưu vào hồ sơ cá nhân,  
> **Để** nhanh chóng chuyển từ bước khám phá sang lên kế hoạch tham quan thực tế.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Vị trí & Kích thước | Hiển thị nổi bật 2 nút **`Lập lịch trình với AI`** và **`Lưu làng nghề`** trên trang chi tiết làng nghề (vùng chạm tối thiểu `44×44px`). |
| **BR-02** | Truyền ngữ cảnh AI | Khi bấm **`Lập lịch trình với AI`**, mở AI Chatbot đã nạp sẵn payload: `{ village_id, slug, name, address, region, opening_hours, suggested_duration, estimated_cost, hands_on_activities }`. |
| **BR-03** | Đồng bộ Bookmark | **`Lưu làng nghề`** dùng chung hệ thống Bookmark (`REQ_12` / `US-AV4-002-002`) để tự động xuất hiện trong tab **`Đã lưu`** của hồ sơ (`REQ_03`). |
| **BR-04** | Chặn Guest | `Guest` chưa đăng nhập bấm **`Lưu làng nghề`** KHÔNG được gửi request ghi lên server; hiển thị popup nhắc đăng nhập điều hướng về trang Login (`REQ_02`) kèm `returnUrl`. |
| **BR-05** | Optimistic UI & Rollback | Với người dùng đã đăng nhập, cập nhật trạng thái nút ngay và đối chiếu response server; nếu lỗi (`5xx`, `401`, `403 ACCOUNT_LOCKED`, `404`), hoàn tác (rollback) và báo toast lỗi. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Bấm **`Lập lịch trình với AI`**
- **Given** người dùng đang xem trang chi tiết một làng nghề `PUBLISHED`
- **When** người dùng bấm nút **`Lập lịch trình với AI`**
- **Then** AI Chatbot mở ra kèm ngữ cảnh làng nghề hiện tại được nạp sẵn để người dùng tạo lịch trình ngay mà không cần nhập lại thông tin.

### AC-2: Happy Path — Bấm **`Lưu làng nghề`** (đã đăng nhập)
- **Given** `Member`, `Artisan` hoặc `Admin` đã đăng nhập đang xem chi tiết làng nghề `PUBLISHED`
- **When** bấm **`Lưu làng nghề`** (hoặc bấm lại để bỏ lưu)
- **Then** trạng thái Bookmark được bật/tắt thành công, nhãn nút cập nhật ngay (`Đã lưu` / `Lưu làng nghề`) và đồng bộ với tab **`Đã lưu`** trong Profile.

### AC-3: `Guest` bấm **`Lưu làng nghề`**
- **Given** `Guest` chưa đăng nhập đang xem trang chi tiết làng nghề
- **When** bấm **`Lưu làng nghề`**
- **Then** hiển thị popup `"Đăng nhập để lưu làng nghề"`, không gọi API ghi và trạng thái nút không thay đổi.

### AC-4: Lỗi API khi lưu
- **Given** người dùng đã đăng nhập bấm **`Lưu làng nghề`** nhưng API bị lỗi
- **When** nhận response lỗi
- **Then** trạng thái nút rollback về ban đầu và hiển thị toast thông báo lỗi.

---

## 4. Trạng thái UI / UX

- **Loading (nút Lưu):** Tạm khóa nút trong lúc request đang chạy để tránh bấm đúp.
- **Loaded:** Nút chính **`Lập lịch trình với AI`** (nền `#17634B`) và nút phụ **`Lưu làng nghề`** (outline / filled icon).
- **Error:** Toast báo lỗi khi lưu thất bại; thông báo thân thiện nếu AI Chatbot chưa khả dụng.

---

## 5. Hợp đồng Kỹ thuật

- **Bookmark Toggle:** Đồng bộ với `PRD-AV4-002` (`REQ_12` / `US-AV4-002-002`) — `POST /api/v1/bookmarks/toggle` *(hoặc `/api/v1/explorer/saved/villages/:villageId`)*.
- **AI Context Payload:** `{ village_id, slug, name, address, region, opening_hours, suggested_duration, estimated_cost, hands_on_activities }`.
