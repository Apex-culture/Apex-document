# US-AV4-003-001 — Lướt & sắp xếp Bảng tin Cộng đồng trên trang chủ

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-001` |
| **Parent PRD** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Mở, không yêu cầu đăng nhập) |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `REQ_09` – `REQ_10` (`posts`), `REQ_12` / `AV-19` (Action Bar), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng (`Guest`, `Member`, `Artisan`, hoặc `Admin`),  
> **Tôi muốn** lướt bảng tin gồm các bài viết, hình ảnh và câu chuyện trải nghiệm đã xuất bản trên trang chủ và sắp xếp theo **`Mới nhất`** hoặc **`Nổi bật nhất`**,  
> **Để** khám phá ngay những câu chuyện làng nghề chân thực từ cộng đồng và đại diện nghệ nhân.

---

## 2. Preconditions & Entry Points

- **Entry Point:** **Trang chủ (`Homepage`)** — Bảng tin cộng đồng (`Social Feed`).
- **Target Precondition:** Tồn tại các bài viết `PUBLISHED` trong bảng `posts`.
- **Auth Context:** Hoạt động cho cả `Guest` và người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`). Với `Guest`, trạng thái cá nhân hóa (`is_liked`, `is_bookmarked`) mặc định là `false`.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Kiểm soát hiển thị | Chỉ trả về các bài viết `status = 'PUBLISHED'` và `deleted_at IS NULL` (theo `PostStatus` trong `Apex-Backend/prisma/schema.prisma`). Bài `PRIVATE` hoặc đã xóa mềm tuyệt đối không xuất hiện trên bảng tin công khai. |
| **BR-02** | Thành phần Post Card | Mỗi thẻ bài hiển thị đủ: **Tác giả** (kèm badge **`Nghệ nhân`** / **`Nghệ nhân xác thực`** nếu tác giả có `artisan_profile.verification_status === 'APPROVED'`), **Timestamp**, tag **Làng nghề**, tag **Vùng miền**, **Tiêu đề**, **Ảnh/Video** (`post_media`: `IMAGE` / `VIDEO`, nếu có), **`likes_count`**, và **`comments_count`** (kèm `shares_count` khi hiển thị). |
| **BR-03** | Sắp xếp | Mặc định là **`Mới nhất`** (`published_at DESC`). **`Nổi bật nhất`** sắp xếp theo độ phổ biến (`likes_count + comments_count DESC`, tie-breaker `published_at DESC`). Đổi chế độ sort sẽ reset `page = 1`. |
| **BR-04** | Quyền riêng tư | Thông tin tác giả công khai chỉ gồm `{ id, full_name, avatar_url, role, is_verified_artisan }` — không lộ `email`, `phone_number`, `password_hash`, `business_license_url` (Nghị định 13/2023/NĐ-CP). |
| **BR-05** | Bộ đếm không `null` | `likes_count` và `comments_count` khi chưa có tương tác hiển thị là `0` (không hiển thị `null`/`undefined`). |
| **BR-06** | Khám phá mở | Không yêu cầu đăng nhập để lướt và sắp xếp bảng tin. |

---

## 4. User Flows

### 4.1. Happy Path — Tải bảng tin trang chủ
1. Người dùng (`Guest`, `Member`, `Artisan`, hoặc `Admin`) mở trang chủ.
2. Giao diện hiển thị skeleton Post Cards trong khi tải trang đầu tiên (`page = 1`, mặc định **`Mới nhất`**).
3. Hệ thống hiển thị danh sách bài viết `PUBLISHED` với đầy đủ metadata trên từng Post Card (kèm badge **`Nghệ nhân`** với tác giả đã xác thực).

### 4.2. Alternate Flow — Đổi chế độ sắp xếp
1. Người dùng nhấn chuyển từ **`Mới nhất`** sang **`Nổi bật nhất`** (hoặc ngược lại).
2. Phân trang tự động reset về `page = 1`.
3. Danh sách bài viết tải lại và sắp xếp đúng theo tiêu chí mới.

### 4.3. Error Flows — Không có bài viết hoặc lỗi tải
1. **Chưa có bài `PUBLISHED`:** Hiển thị Empty State thân thiện (không để màn hình trắng).
2. **Lỗi mạng / `5xx`:** Hiển thị Error State kèm nút **`Thử lại` (`Retry`)**.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Bề mặt & Màu sắc:** Thẻ `#FFFDF5` trên nền `#FAF6E9`, viền `1px #E6DEC5`, tag làng nghề xanh ngọc `#17634B`, badge **`Nghệ nhân`** vàng cổ `#D6B85A` / nền `#F6EBC9`.
- **Media:** Tỷ lệ khung hình cân đối; bài chỉ có chữ (text-only) vẫn căn chỉnh gọn gàng.
- **4 Required UI States:**
  - **Loading:** Skeleton Post Cards đúng kích thước thẻ thật.
  - **Loaded:** Bố cục phân cấp typography rõ ràng kèm bộ chuyển đổi **`Mới nhất`** / **`Nổi bật nhất`**.
  - **Empty:** Thông báo thân thiện khi chưa có bài viết nào được xuất bản.
  - **Error:** Thông báo lỗi rõ ràng kèm nút **`Thử lại`**.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Happy Path — Tải bảng tin trang chủ):**  
   **Given** có ít nhất 1 bài viết ở trạng thái `PUBLISHED`,  
   **When** người dùng mở trang chủ (đã đăng nhập hoặc `Guest`),  
   **Then** hệ thống hiển thị bảng tin sắp xếp theo **`Mới nhất`** (`published_at DESC`) với đầy đủ metadata trên mỗi Post Card.

2. **AC-02 (Đổi chế độ sắp xếp `Mới nhất` ↔ `Nổi bật nhất`):**  
   **Given** có nhiều bài viết `PUBLISHED` với lượt thích/bình luận và thời gian đăng khác nhau,  
   **When** người dùng chọn **`Nổi bật nhất`** (hoặc quay lại **`Mới nhất`**),  
   **Then** phân trang reset về `page = 1` và các thẻ bài viết sắp xếp lại chính xác theo chế độ đã chọn.

3. **AC-03 (Hiển thị huy hiệu Nghệ nhân):**  
   **Given** một bài viết có tác giả `is_verified_artisan = true`,  
   **When** Post Card render,  
   **Then** badge **`Nghệ nhân`** hiển thị cạnh tên tác giả; bài của `MEMBER` thường không hiện badge này.

4. **AC-04 (Ẩn bài không công khai):**  
   **Given** trong hệ thống có bài ở trạng thái `PRIVATE` hoặc đã xóa mềm (`deleted_at IS NOT NULL`),  
   **When** tải bảng tin trang chủ,  
   **Then** các bài này tuyệt đối không xuất hiện.

5. **AC-05 (Empty State & Error Handling):**  
   **Given** chưa có bài viết `PUBLISHED` nào, **Then** hiển thị Empty State thân thiện.  
   **Given** xảy ra lỗi mạng / `5xx`, **Then** hiển thị Error State kèm nút **`Thử lại`**.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-FED-01` | `Guest` mở trang chủ có bài `PUBLISHED` | Hiện danh sách bài sắp xếp **`Mới nhất`**, đủ metadata, không yêu cầu login |
| `TC-FED-02` | Chuyển sort sang **`Nổi bật nhất`** | Reset `page = 1`, bài tương tác cao hiển thị lên đầu |
| `TC-FED-03` | Bài của Nghệ nhân xác thực vs Member thường | Nghệ nhân có badge **`Nghệ nhân`**, Member không có |
| `TC-FED-04` | Bài ở trạng thái `PRIVATE` hoặc đã xóa mềm | Không xuất hiện trên bảng tin công khai |
| `TC-FED-05` | Chưa có bài nào được xuất bản | Hiển thị Empty State, không để trang trắng |
| `TC-FED-06` | Giả lập lỗi mạng / `5xx` khi tải feed | Hiển thị Error State kèm nút **`Thử lại`** |
