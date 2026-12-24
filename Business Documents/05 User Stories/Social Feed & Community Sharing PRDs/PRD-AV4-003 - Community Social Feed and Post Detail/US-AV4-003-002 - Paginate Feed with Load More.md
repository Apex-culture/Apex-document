# US-AV4-003-002 — Phân trang bảng tin với nút Xem thêm (Load more)

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-002` |
| **Parent PRD** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Mở, không yêu cầu đăng nhập) |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `US-AV4-003-001`, `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng đang lướt bảng tin trên trang chủ,  
> **Tôi muốn** tải thêm bài viết mượt mà qua phân trang hoặc nút **`Xem thêm` (`Load more`)**,  
> **Để** xem tiếp các câu chuyện cộng đồng mà không làm chậm lần tải đầu và không bị trùng lặp bài viết.

---

## 2. Preconditions & Entry Points

- **Entry Point:** Cuối danh sách bảng tin trên **Trang chủ (`US-AV4-003-001`)**.
- **Target Precondition:** Trang 1 của bảng tin đã tải thành công và vẫn còn dữ liệu trang tiếp theo (`has_more = true`).
- **Auth Context:** Hoạt động cho cả `Guest` và người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Kích thước trang | Mặc định `10` bài/lần (server kiểm tra `limit` trong khoảng `1..50`). |
| **BR-02** | Giữ nguyên Sort | Khi tải trang `N+1` bắt buộc giữ nguyên chế độ `sort` đang chọn (`latest` hoặc `popular`). |
| **BR-03** | Khử trùng lặp | Các bài tải thêm phải được loại trùng theo `post.id` ở client để tránh hiện lặp bài nếu có bài mới vừa được xuất bản. |
| **BR-04** | Hết dữ liệu | Khi `has_more === false`, ẩn nút **`Xem thêm`** và hiển thị `"Đã hiển thị tất cả bài viết"`. |
| **BR-05** | Lỗi không làm mất dữ liệu cũ | Nếu tải trang `N+1` bị lỗi, giữ nguyên các bài đã tải ở trên và chỉ hiện thông báo lỗi + nút **`Thử lại`** ở cuối danh sách. |
| **BR-06** | Chống bấm đúp | Vô hiệu hóa nút **`Xem thêm`** trong lúc request đang chạy. |

---

## 4. User Flows

### 4.1. Happy Path — Tải batch tiếp theo
1. Bảng tin đang hiển thị trang `1` với `has_more = true`.
2. Người dùng nhấn nút **`Xem thêm`** (hoặc cuộn tới cuối danh sách).
3. Nút hiển thị spinner loading và tạm khóa chống bấm đúp.
4. Các bài viết mới không trùng lặp được nối mượt vào cuối danh sách theo đúng chế độ `sort` hiện tại, giữ nguyên vị trí cuộn của người dùng.

### 4.2. Alternate Flow — Đã hết bài viết
1. Response trang tiếp theo trả về `has_more = false`.
2. Hệ thống ẩn nút **`Xem thêm`** và hiển thị thông báo `"Đã hiển thị tất cả bài viết"`.

### 4.3. Error Flow — Lỗi tải trang `N+1`
1. Request tải trang `2` gặp lỗi mạng hoặc `5xx`.
2. Các bài ở trang `1` vẫn hiển thị bình thường; bên dưới thẻ cuối cùng hiện thông báo lỗi và nút **`Thử lại`** để tải lại trang `2`.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Nút `Xem thêm`:** Căn giữa cuối danh sách, viền/chữ `#17634B`, vùng chạm `>= 44×44px`.
- **4 Required UI States:**
  - **Loading (trang 2+):** Spinner nhỏ ngay trong nút **`Xem thêm`** (các bài cũ vẫn hiển thị nguyên vẹn).
  - **Loaded:** Nối tiếp thẻ bài mượt mà, giữ nguyên vị trí cuộn.
  - **Empty (trang 2 trả 0 bài):** Ẩn nút gọn gàng và báo `"Đã hiển thị tất cả bài viết"`.
  - **Error:** Banner lỗi + nút **`Thử lại`** ngay dưới thẻ bài cuối cùng.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Happy Path — Tải batch tiếp theo):**  
   **Given** bảng tin đang hiện trang `1` với `has_more = true`,  
   **When** người dùng bấm **`Xem thêm`** (hoặc cuộn tới cuối danh sách),  
   **Then** nút hiện trạng thái loading, tải các bài tiếp theo giữ nguyên `sort` hiện hành, nối thêm các bài không trùng lặp và giữ nguyên vị trí cuộn.

2. **AC-02 (Đã hết bài viết):**  
   **Given** response trả về `has_more = false`,  
   **When** render xong danh sách mới,  
   **Then** ẩn nút **`Xem thêm`** và hiện thông báo `"Đã hiển thị tất cả bài viết"`.

3. **AC-03 (Khử trùng lặp bài viết):**  
   **Given** có bài viết mới vừa xuất bản khiến dữ liệu trang `2` bị giao với cuối trang `1`,  
   **When** nối thêm bài viết vào giao diện,  
   **Then** không xuất hiện bất kỳ thẻ bài trùng `post.id` nào.

4. **AC-04 (Khôi phục lỗi khi phân trang):**  
   **Given** trang `1` đã hiển thị và người dùng bấm **`Xem thêm`**,  
   **When** request trang `2` lỗi mạng / `5xx`,  
   **Then** các bài ở trang `1` giữ nguyên và hiện nút **`Thử lại`** ngay phía dưới để tải lại trang `2`.

5. **AC-05 (Chống bấm đúp):**  
   **Given** request tải trang `2` đang chạy,  
   **When** người dùng nhấn liên tiếp vào nút **`Xem thêm`**,  
   **Then** nút bị vô hiệu hóa và không gửi request trùng lặp.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-PAG-01` | Nhấn **`Xem thêm`** khi đang ở sort `Mới nhất` | Tải trang 2 đúng thứ tự `Mới nhất`, nối mượt cuối danh sách |
| `TC-PAG-02` | Nhấn **`Xem thêm`** khi đang ở sort `Nổi bật nhất` | Giữ nguyên sort `Nổi bật nhất`, không reset về `Mới nhất` |
| `TC-PAG-03` | Danh sách trang 2 trùng 1 `post.id` với trang 1 | Bài trùng bị loại bỏ, không render lặp |
| `TC-PAG-04` | Response trả `has_more = false` | Ẩn nút **`Xem thêm`**, hiện `"Đã hiển thị tất cả bài viết"` |
| `TC-PAG-05` | Giả lập lỗi mạng khi tải trang 2 | Giữ nguyên bài trang 1 + hiện nút **`Thử lại`** |
| `TC-PAG-06` | Bấm đúp nhanh nút **`Xem thêm`** | Chỉ gửi 1 request duy nhất |
