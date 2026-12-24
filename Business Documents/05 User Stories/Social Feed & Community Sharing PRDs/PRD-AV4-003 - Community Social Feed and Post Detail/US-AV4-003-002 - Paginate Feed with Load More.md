# US-AV4-003-002 — Phân trang bảng tin với nút Xem thêm (Load more)

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-002` |
| **PRD cha** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `US-AV4-003-001`, `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng đang lướt bảng tin trên trang chủ,  
> **Tôi muốn** tải thêm bài viết mượt mà qua phân trang hoặc nút **`Xem thêm` (`Load more`)**,  
> **Để** xem tiếp các câu chuyện cộng đồng mà không làm chậm lần tải đầu và không bị trùng lặp bài viết.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Kích thước trang | Mặc định `10` bài/lần (server kiểm tra `limit` trong khoảng `1..50`). |
| **BR-02** | Giữ nguyên Sort | Khi tải trang `N+1` bắt buộc giữ nguyên chế độ `sort` đang chọn (`latest` hoặc `popular`). |
| **BR-03** | Khử trùng lặp | Các bài tải thêm phải được loại trùng theo `post.id` ở client để tránh hiện lặp bài nếu có bài mới vừa được xuất bản. |
| **BR-04** | Hết dữ liệu | Khi `meta.has_more === false`, ẩn nút **`Xem thêm`** và hiển thị `"Đã hiển thị tất cả bài viết"`. |
| **BR-05** | Lỗi không làm mất dữ liệu cũ | Nếu tải trang `N+1` bị lỗi, giữ nguyên các bài đã tải ở trên và chỉ hiện thông báo lỗi + nút **Thử lại** ở cuối danh sách. |
| **BR-06** | Chống bấm đúp | Vô hiệu hóa nút **`Xem thêm`** trong lúc request đang chạy. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Tải batch tiếp theo
- **Given** bảng tin đang hiện trang `1` với `meta.has_more = true`
- **When** người dùng bấm **`Xem thêm`** (hoặc cuộn tới cuối danh sách)
- **Then** nút hiện trạng thái loading, gọi `GET /api/v1/posts?sort=<active>&page=2&limit=10`, nối thêm các bài mới không trùng lặp và giữ nguyên vị trí cuộn.

### AC-2: Đã hết bài viết
- **Given** response trả về `meta.has_more = false`
- **When** render xong danh sách mới
- **Then** ẩn nút **`Xem thêm`** và hiện thông báo đã xem hết bài viết.

### AC-3: Khôi phục lỗi khi phân trang
- **Given** trang `1` đã hiển thị và người dùng bấm **`Xem thêm`**
- **When** request trang `2` lỗi mạng / `5xx`
- **Then** các bài ở trang `1` giữ nguyên, hiện nút **Thử lại** ngay phía dưới để tải lại trang `2`.

---

## 4. Trạng thái UI / UX

- **Loading (trang 2+):** Spinner nhỏ ngay trong nút **`Xem thêm`** (các bài cũ vẫn hiển thị).
- **Loaded:** Nối tiếp thẻ bài mượt mà.
- **Empty (trang 2 trả 0 bài):** Ẩn nút gọn gàng và báo đã hiển thị hết.
- **Error:** Banner lỗi + nút `Retry` ngay dưới thẻ bài cuối cùng.

---

## 5. Hợp đồng Kỹ thuật

- **Endpoint:** `GET /api/v1/posts?sort=latest|popular&page=<N>&limit=10` (`optionalAuth`)
- **Pagination Meta:** `{ "page": 2, "limit": 10, "total": 42, "has_more": true }`
- **Lỗi validation (`400 VALIDATION_ERROR`):** Khi `page < 1` hoặc `limit` ngoài `1..50`.
