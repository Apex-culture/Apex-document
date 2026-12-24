# US-AV4-003-001 — Lướt & sắp xếp Bảng tin Cộng đồng trên trang chủ

| Trường thông tin | Giá trị |
| :--- | :--- |
| **User Story ID** | `US-AV4-003-001` |
| **PRD cha** | [PRD-AV4-003 - Community Social Feed and Post Detail](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail.md) |
| **REQ / Jira** | `REQ_08` / `AV-15` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Ưu tiên** | P0 (**Must**) |
| **Vai trò** | `Guest`, `Member`, `Artisan`, `Admin` |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Phụ thuộc** | `REQ_09` – `REQ_10` (`posts`), `REQ_12` / `AV-19` (Action Bar), `AV-29` – `AV-30` |

---

## 1. User Story

> **Là một** người dùng (`Guest`, `Member`, `Artisan`, `Admin`),  
> **Tôi muốn** lướt bảng tin gồm các bài viết, hình ảnh và câu chuyện trải nghiệm đã xuất bản trên trang chủ và sắp xếp theo **`Mới nhất`** hoặc **`Nổi bật nhất`**,  
> **Để** khám phá ngay những câu chuyện làng nghề chân thực từ cộng đồng và đại diện nghệ nhân.

---

## 2. Quy tắc Nghiệp vụ (Business Rules)

| Mã | Nhóm | Mô tả quy tắc |
| :--- | :--- | :--- |
| **BR-01** | Kiểm soát hiển thị | Chỉ trả về các bài viết `status = 'PUBLISHED'`. Bài `DRAFT`, `PENDING`, `HIDDEN`, `REJECTED` tuyệt đối không xuất hiện trên bảng tin công khai. |
| **BR-02** | Thành phần Post Card | Mỗi thẻ bài hiển thị đủ: **Tác giả** (kèm badge **`Nghệ nhân`** nếu `author.is_verified_artisan === true`), **Timestamp**, tag **Làng nghề**, tag **Vùng miền**, **Tiêu đề**, **Ảnh/Video** (nếu có), **`likes_count`**, và **`comments_count`**. |
| **BR-03** | Sắp xếp | Mặc định là **`Mới nhất`** (`published_at DESC`). **`Nổi bật nhất`** sắp xếp theo độ phổ biến (`likes_count + comments_count DESC`, tie-breaker `published_at DESC`). Đổi chế độ sort sẽ reset `page = 1`. |
| **BR-04** | Quyền riêng tư | Thông tin tác giả công khai chỉ gồm `{ id, full_name, avatar_url, role, is_verified_artisan }` (tuân thủ Nghị định 13/2023/NĐ-CP). |
| **BR-05** | Bộ đếm không `null` | `likes_count` và `comments_count` khi chưa có tương tác hiển thị là `0` (không hiển thị `null`/`undefined`). |
| **BR-06** | Khám phá mở | Không yêu cầu đăng nhập (`optionalAuth`); `is_liked` và `is_bookmarked` mặc định `false` với `Guest`. |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria — Given – When – Then)

### AC-1: Happy Path — Tải bảng tin trang chủ
- **Given** có ít nhất 1 bài viết ở trạng thái `PUBLISHED`
- **When** người dùng mở trang chủ (đã đăng nhập hoặc `Guest`)
- **Then** ứng dụng gọi `GET /api/v1/posts?sort=latest&page=1&limit=10`, hiển thị theo thứ tự `published_at DESC` và đủ các thông tin trên mỗi Post Card.

### AC-2: Đổi chế độ sắp xếp (`Mới nhất` ↔ `Nổi bật nhất`)
- **Given** có nhiều bài viết `PUBLISHED` khác nhau về thời gian và lượt tương tác
- **When** người dùng chọn **`Nổi bật nhất`** (hoặc quay lại **`Mới nhất`**)
- **Then** phân trang reset về `page = 1`, tải lại danh sách theo đúng chế độ sort đã chọn.

### AC-3: Hiển thị huy hiệu **`Nghệ nhân`**
- **Given** bài viết được đăng bởi tác giả có `is_verified_artisan = true`
- **When** Post Card được render
- **Then** hiển thị badge **`Nghệ nhân`** cạnh tên tác giả; với `MEMBER` thường thì không hiển thị badge này.

### AC-4: Empty State, Query lỗi & Lỗi mạng
- **Given** không có bài viết `PUBLISHED`, **Then** hiển thị Empty State thân thiện (không để trắng trang).
- **Given** tham số `sort` không hợp lệ, **Then** API trả `400 VALIDATION_ERROR`.
- **Given** lỗi mạng / `5xx`, **Then** hiển thị Error State kèm nút **Thử lại (`Retry`)**.

---

## 4. Trạng thái UI / UX (`DESIGN.md`)

- **Loading:** Skeleton Post Cards (`#FFFDF5` trên nền `#FAF6E9`).
- **Loaded:** Phân cấp chữ rõ ràng, giữ tỷ lệ ảnh/video ổn định (bài chỉ có chữ vẫn gọn đẹp), tag màu xanh ngọc `#17634B`, badge **`Nghệ nhân`** màu vàng cổ `#D6B85A`.
- **Empty:** Thông báo chưa có bài viết nào được chia sẻ.
- **Error:** Thông báo lỗi kèm nút `Retry`.

---

## 5. Hợp đồng Kỹ thuật

- **Endpoint:** `GET /api/v1/posts?sort=latest|popular&page=1&limit=10` (`optionalAuth`)
- **Response thành công (`200 OK`):**
  ```json
  {
    "success": true,
    "data": [
      {
        "id": "post_01",
        "title": "Trải nghiệm làm gốm Thanh Hà",
        "media_type": "image",
        "media_urls": ["https://..."],
        "village": { "id": "vil_01", "slug": "thanh-ha", "name": "Làng gốm Thanh Hà", "region": "Miền Trung" },
        "author": { "id": "usr_01", "full_name": "Nguyễn Văn Bảy", "avatar_url": "https://...", "role": "ARTISAN", "is_verified_artisan": true },
        "likes_count": 24,
        "comments_count": 5,
        "is_liked": false,
        "is_bookmarked": false,
        "published_at": "2026-12-20T08:00:00.000Z"
      }
    ],
    "meta": { "page": 1, "limit": 10, "total": 42, "has_more": true }
  }
  ```
