# US-AV4-003-003 — Xem toàn bộ nội dung Chi tiết Bài viết

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-003` |
| **PRD cha** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `PRD-AV4-001` (`REQ_11` / `AV-18` Bình luận), `PRD-AV4-002` (`REQ_12` / `AV-19` Action Bar), `PRD-AV3-001` (`REQ_07` / `AV-14` Chi tiết làng nghề) |

---

## 1. User Story

> **Là một** người dùng đang lướt bảng tin hoặc trang chi tiết làng nghề,  
> **Tôi muốn** nhấn vào một thẻ bài viết để mở toàn bộ nội dung, hình ảnh/video, thông tin tác giả, tag làng nghề, thanh tương tác và phần bình luận,  
> **Để** đọc trọn vẹn câu chuyện trải nghiệm và tương tác cùng cộng đồng.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Nội dung đầy đủ | Hiển thị trọn vẹn `title`, `content` (không bị cắt), `media_urls` độ phân giải đầy đủ, `Timestamp`, tag `Village` & `Region`, `Author` (kèm badge **`Nghệ nhân`** nếu `is_verified_artisan === true`), `likes_count` và `comments_count`. |
| **BR-02** | Khu vực tích hợp | Gắn thanh **3 nút tương tác** dùng chung (`REQ_12` / `PRD-AV4-002`: Thích, Lưu, Chia sẻ) và **Khu vực Bình luận** (`REQ_11` / `PRD-AV4-001`). |
| **BR-03** | Chặn bài chưa xuất bản | Truy cập bài không tồn tại hoặc không phải `PUBLISHED` (`DRAFT`, `PENDING`, `HIDDEN`, `REJECTED`) bắt buộc trả `404 NOT_FOUND`. |
| **BR-04** | Điều hướng chéo | Nhấn vào tag **Làng nghề** trên trang Chi tiết Bài viết sẽ điều hướng sang trang Chi tiết Làng nghề tương ứng (`REQ_07` / `PRD-AV3-001`). |
| **BR-05** | Quyền riêng tư | Tuyệt đối không lộ `email`, `phone`, `password_hash`, `business_license_url` của tác giả. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Mở xem toàn bộ nội dung bài viết
- **Given** người dùng nhấn vào 1 Post Card `PUBLISHED` trên trang chủ hoặc trong trang chi tiết làng nghề
- **When** trang Chi tiết Bài viết gọi `GET /api/v1/posts/:postId`
- **Then** hiển thị toàn bộ nội dung không bị cắt, media đầy đủ, tác giả (kèm badge **`Nghệ nhân`** nếu có), thời gian đăng, tag Làng nghề & Vùng miền, `likes_count`, `comments_count`, Action Bar (`REQ_12`) và khu vực Bình luận (`REQ_11`).

### AC-2: Điều hướng sang Chi tiết Làng nghề
- **Given** người dùng đang đọc 1 bài viết gắn tag làng nghề
- **When** người dùng nhấn vào **tag Làng nghề**
- **Then** ứng dụng điều hướng sang trang Chi tiết Làng nghề (`REQ_07` / `PRD-AV3-001`).

### AC-3: Không tìm thấy / bài chưa xuất bản (`404`)
- **Given** người dùng truy cập URL của bài đã xóa, không tồn tại hoặc chưa `PUBLISHED`
- **When** `GET /api/v1/posts/:postId` trả `404 NOT_FOUND`
- **Then** hiển thị màn hình `"Không tìm thấy bài viết"` kèm nút quay lại bảng tin trang chủ.

### AC-4: Lỗi mạng / Server Error
- **Given** API lỗi mạng hoặc `5xx`
- **When** đang tải trang Chi tiết Bài viết
- **Then** hiển thị Error State kèm nút **Thử lại (`Retry`)**.

---

## 4. Trạng thái UI / UX

- **Loading:** Skeleton cho tiêu đề, dòng tác giả, khung media và nội dung bài viết.
- **Loaded:** Bố cục dễ đọc theo bảng màu *Imperial Jade & Gold*, xem được media rõ nét, Action Bar và khu vực Bình luận ngay bên dưới.
- **Empty / Not Found:** Giao diện `404` thân thiện kèm nút quay lại trang chủ.
- **Error:** Thông báo lỗi rõ ràng kèm nút `Retry`.

---

## 5. Hợp đồng Kỹ thuật

- **Endpoint:** `GET /api/v1/posts/:postId` (`optionalAuth`)
- **Mã lỗi:** `404 NOT_FOUND`, `500 INTERNAL_ERROR`
