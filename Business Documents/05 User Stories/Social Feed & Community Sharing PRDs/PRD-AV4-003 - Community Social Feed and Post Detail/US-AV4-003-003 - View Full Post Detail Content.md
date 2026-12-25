# US-AV4-003-003 — Xem toàn bộ nội dung Chi tiết Bài viết

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-003` |
| **Parent PRD** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P0 (**Must**) |
| **Target Roles** | **All Users** (`Guest`, `Member`, `Artisan`, `Admin` — Mở, không yêu cầu đăng nhập) |
| **Owner** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Dependencies** | `PRD-AV4-001` (`REQ_11` / `AV-18` Bình luận), `PRD-AV4-002` (`REQ_12` / `AV-19` Action Bar), `PRD-AV3-001` (`REQ_07` / `AV-14` Chi tiết làng nghề) |

---

## 1. User Story

> **Là một** người dùng đang lướt bảng tin hoặc trang chi tiết làng nghề,  
> **Tôi muốn** nhấn vào một thẻ bài viết để mở toàn bộ nội dung, hình ảnh/video, thông tin tác giả, tag làng nghề, thanh tương tác và phần bình luận,  
> **Để** đọc trọn vẹn câu chuyện trải nghiệm và tương tác cùng cộng đồng.

---

## 2. Preconditions & Entry Points

- **Entry Points:**
  1. **Bảng tin trang chủ (`US-AV4-003-001`)** — nhấn vào bất kỳ Post Card nào.
  2. **Trang Chi tiết Làng nghề (`US-AV3-001-003`)** — nhấn vào bài viết cộng đồng gắn tag làng nghề.
  3. **Tab `'Đã lưu'` / `'Bài viết của tôi'` (`REQ_03`, `REQ_10`)** hoặc **liên kết chia sẻ công khai (`REQ_12`)**.
- **Target Precondition:** Bài viết tồn tại với `status = 'PUBLISHED'`.
- **Auth Context:** Hoạt động cho cả `Guest` và người dùng đã đăng nhập (`Member`, `Artisan`, `Admin`).

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Nội dung đầy đủ | Hiển thị trọn vẹn `title`, `content` (không bị cắt), media từ `post_media` (`IMAGE` / `VIDEO`) độ phân giải đầy đủ, `Timestamp`, tag `Village` & `Region`, `Author` (kèm badge **`Nghệ nhân`** nếu đã xác thực), `likes_count`, `comments_count` và `shares_count`. |
| **BR-02** | Khu vực tích hợp | Gắn thanh **3 nút tương tác** dùng chung (`REQ_12` / `PRD-AV4-002`: Thích, Lưu, Chia sẻ — đồng bộ `post_likes`, `post_bookmarks`, `post_shares`) và **Khu vực Bình luận** (`REQ_11` / `PRD-AV4-001`). |
| **BR-03** | Chặn bài không công khai | Truy cập bài không tồn tại, đã xóa mềm (`deleted_at IS NOT NULL`) hoặc `status = 'PRIVATE'` (không phải chủ bài viết) bắt buộc trả `404 NOT_FOUND`. |
| **BR-04** | Điều hướng chéo | Nhấn vào tag **Làng nghề** trên trang Chi tiết Bài viết sẽ điều hướng sang trang Chi tiết Làng nghề tương ứng (`REQ_07` / `PRD-AV3-001`). |
| **BR-05** | Quyền riêng tư | Tuyệt đối không lộ `email`, `phone_number`, `password_hash`, `business_license_url` của tác giả. |

---

## 4. User Flows

### 4.1. Happy Path — Mở xem toàn bộ nội dung bài viết
1. Người dùng nhấn vào một Post Card `PUBLISHED` trên trang chủ hoặc trong trang chi tiết làng nghề.
2. Màn hình hiển thị skeleton trong khi tải toàn bộ nội dung bài viết.
3. Giao diện render tiêu đề, nội dung đầy đủ không bị cắt, media rõ nét, tác giả (kèm badge **`Nghệ nhân`** nếu có), thời gian đăng, tag Làng nghề & Vùng miền, bộ đếm tương tác, Action Bar (`REQ_12`) và Khu vực Bình luận (`REQ_11`).

### 4.2. Alternate Flow — Điều hướng sang Chi tiết Làng nghề
1. Người dùng nhấn vào **tag Làng nghề** trên trang Chi tiết Bài viết.
2. Ứng dụng điều hướng sang trang Chi tiết Làng nghề tương ứng (`REQ_07` / `PRD-AV3-001`).

### 4.3. Error Flows — Không tìm thấy (`404`) hoặc lỗi mạng
1. **Bài không tồn tại / `PRIVATE` / đã xóa mềm (`404`):** Hiển thị màn hình `"Không tìm thấy bài viết"` kèm nút quay lại bảng tin trang chủ.
2. **Lỗi mạng / `5xx`:** Hiển thị Error State kèm nút **`Thử lại` (`Retry`)**.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Bố cục & Màu sắc:** Thẻ `#FFFDF5` trên nền `#FAF6E9`, tiêu đề `Playfair Display` `#183F32`, nội dung dễ đọc, media tỷ lệ cân đối.
- **Tích hợp:** Action Bar (`REQ_12`) và Khu vực Bình luận (`REQ_11`) đặt trực tiếp bên dưới nội dung bài viết.
- **4 Required UI States:**
  - **Loading:** Skeleton cho tiêu đề, dòng tác giả, khung media và đoạn văn nội dung.
  - **Loaded:** Toàn bộ nội dung, media, Action Bar và khu vực Bình luận.
  - **Empty / Not Found:** Giao diện `404` `"Không tìm thấy bài viết"` kèm nút quay lại trang chủ.
  - **Error:** Thông báo lỗi rõ ràng kèm nút **`Thử lại`**.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Happy Path — Mở xem toàn bộ nội dung bài viết):**  
   **Given** người dùng nhấn vào 1 Post Card `PUBLISHED` trên trang chủ hoặc trang chi tiết làng nghề,  
   **When** trang Chi tiết Bài viết tải xong,  
   **Then** hiển thị toàn bộ nội dung không bị cắt, media đầy đủ, tác giả (kèm badge **`Nghệ nhân`** nếu có), thời gian đăng, tag Làng nghề & Vùng miền, `likes_count`, `comments_count`, Action Bar (`REQ_12`) và khu vực Bình luận (`REQ_11`).

2. **AC-02 (Điều hướng sang Chi tiết Làng nghề):**  
   **Given** người dùng đang đọc 1 bài viết gắn tag làng nghề,  
   **When** người dùng nhấn vào **tag Làng nghề**,  
   **Then** ứng dụng điều hướng sang trang Chi tiết Làng nghề (`REQ_07` / `PRD-AV3-001`).

3. **AC-03 (Không tìm thấy / bài `PRIVATE` — `404`):**  
   **Given** người dùng truy cập URL của bài đã xóa, không tồn tại hoặc đang ở trạng thái `PRIVATE`,  
   **When** hệ thống trả `404 NOT_FOUND`,  
   **Then** hiển thị màn hình `"Không tìm thấy bài viết"` kèm nút quay lại bảng tin trang chủ.

4. **AC-04 (Lỗi mạng / Server Error):**  
   **Given** API lỗi mạng hoặc `5xx`,  
   **When** đang tải trang Chi tiết Bài viết,  
   **Then** hiển thị Error State kèm nút **`Thử lại`**.

5. **AC-05 (Bảo vệ quyền riêng tư tác giả):**  
   **Given** bất kỳ người dùng nào mở trang Chi tiết Bài viết,  
   **When** dữ liệu tác giả được hiển thị,  
   **Then** không lộ `email`, `phone`, `password_hash`, hay `business_license_url`.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-PDT-01` | Nhấn Post Card `PUBLISHED` từ trang chủ | Hiện đủ tiêu đề, nội dung đầy đủ, media, tác giả, tag, Action Bar & Bình luận |
| `TC-PDT-02` | Bài viết của Nghệ nhân xác thực | Hiển thị badge **`Nghệ nhân`** bên cạnh tên tác giả |
| `TC-PDT-03` | Nhấn vào tag Làng nghề trên trang chi tiết | Điều hướng đúng sang trang Chi tiết Làng nghề (`PRD-AV3-001`) |
| `TC-PDT-04` | Truy cập URL của bài `PRIVATE` / đã xóa mềm / ID sai | Hiện màn hình `404` `"Không tìm thấy bài viết"` + nút quay lại |
| `TC-PDT-05` | Giả lập lỗi mạng / `5xx` khi tải bài viết | Hiện Error State kèm nút **`Thử lại`** |
| `TC-PDT-06` | Kiểm tra dữ liệu tác giả hiển thị | Không có thông tin nhạy cảm (`email`, `phone`, v.v.) |
