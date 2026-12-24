# PRD-AV4-003 — Bảng tin Cộng đồng & Chi tiết Bài viết (Community Social Feed and Post Detail)

| Trường thông tin | Giá trị |
| :--- | :--- |
| **PRD ID** | `PRD-AV4-003` |
| **Epic** | `AV-4` — Social Feed & Community Sharing |
| **Requirement / Jira** | `REQ_08` / `AV-15` — *"Là người dùng, tôi muốn lướt bảng tin gồm bài viết, hình ảnh và câu chuyện trải nghiệm do cộng đồng và đại diện nghệ nhân chia sẻ."* |
| **Ưu tiên / Sprint** | **Must** — Sprint 1 (22/12 – 29/12/2026) |
| **Phụ trách (Owner)** | LN — Lê Minh Nhật (`minhnhatle218@gmail.com`) |
| **Trạng thái** | Ready for Development |
| **Phiên bản** | v2.0 (2026-12-24 — Chuyển sang tiếng Việt & đồng bộ với `RFP v2.1` và `Persona` mới nhất) |
| **Repository liên quan** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Mục tiêu Nghiệp vụ & Bài toán

Trong **Apex Culture** (*Nền tảng Khám phá, Trải nghiệm & Lập lịch trình AI cho Làng nghề Truyền thống Việt Nam*), trang chủ là nơi người dùng đọc những chia sẻ thực tế từ cộng tác viên (`Member`) và nghệ nhân/đại diện xưởng (`Artisan`).

**Mục tiêu:** Xây dựng **Bảng tin Cộng đồng (Social Feed)** mượt mà trên trang chủ và **trang Chi tiết Bài viết (Post Detail)** giúp:
- `Guest`, `Member`, `Artisan`, `Admin` đều có thể lướt đọc các bài viết đã xuất bản (`PUBLISHED`) mà không bắt buộc đăng nhập.
- Sắp xếp linh hoạt theo **`Mới nhất`** (`Latest`) hoặc **`Nổi bật nhất`** (`Most Popular`), tải thêm bằng **`Xem thêm` (`Load more`)** không bị trùng lặp.
- Phân biệt rõ bài viết từ nghệ nhân/đại diện xưởng đã xác minh bằng huy hiệu **`Nghệ nhân`** / **`Nghệ nhân xác thực`**.

---

## 2. Phạm vi (Scope)

### 2.1. In-Scope (Sprint 1 — `REQ_08` / `AV-15`)
- Bảng tin trên trang chủ chỉ hiển thị các bài viết ở trạng thái `PUBLISHED`.
- Bộ chuyển đổi sắp xếp: **`Mới nhất`** (`Latest`) và **`Nổi bật nhất`** (`Most Popular`).
- **Thẻ bài viết (Post Card)** chuẩn hóa hiển thị đầy đủ:
  - Tác giả (`Author`, kèm huy hiệu **`Nghệ nhân`** nếu `author.is_verified_artisan === true` / `role === 'ARTISAN'`)
  - Thời gian đăng (`Timestamp`)
  - Tag **Làng nghề** (`Village`) & tag **Vùng miền** (`Region`)
  - Tiêu đề (`Title`)
  - Hình ảnh / Video preview (`Photo` / `Video`, nếu có)
  - Số lượt thích (`likes_count`) & số bình luận (`comments_count`)
  - Tích hợp thanh 3 nút tương tác (**Thích / Lưu / Chia sẻ**) theo `PRD-AV4-002` (`REQ_12` / `AV-19`).
- Hỗ trợ phân trang mượt hoặc nút **`Xem thêm` (`Load more`)**, giữ nguyên tiêu chí sắp xếp và chống trùng bài.
- Nhấn vào Post Card mở **trang Chi tiết Bài viết** hiển thị toàn bộ nội dung, media đầy đủ, tags, thanh tương tác (`REQ_12`) và khu vực bình luận (`REQ_11` / `PRD-AV4-001`).

### 2.2. Out-of-Scope
- Thuật toán xếp hạng bảng tin cá nhân hóa bằng Machine Learning (ML feed ranking).
- Tạo, chỉnh sửa, xóa, hậu kiểm bài viết (`REQ_09` / `AV-16`, `REQ_10` / `AV-17`, `REQ_18`).
- Logic cập nhật Thích/Lưu/Chia sẻ (thuộc `PRD-AV4-002` / `REQ_12`).
- Logic CRUD bình luận & báo cáo vi phạm (thuộc `PRD-AV4-001` / `REQ_11`).

---

## 3. Phân quyền Người dùng (Permissions Matrix)

| Tính năng | Guest (Chưa đăng nhập) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Xem bảng tin trang chủ (`PUBLISHED`) | ✅ | ✅ | ✅ | ✅ |
| Đổi sắp xếp (`Mới nhất` / `Nổi bật nhất`) | ✅ | ✅ | ✅ | ✅ |
| Phân trang / bấm `Xem thêm` | ✅ | ✅ | ✅ | ✅ |
| Mở trang Chi tiết Bài viết (`PUBLISHED`) | ✅ | ✅ | ✅ | ✅ |
| Nhận cờ cá nhân `is_liked` / `is_bookmarked` | `false` *(mặc định)* | ✅ | ✅ | ✅ |
| Xem bài `DRAFT` / `PENDING` / `HIDDEN` / `REJECTED` trên feed công khai | ❌ (`404` khi mở chi tiết) | ❌ (`404`) | ❌ *(Xem bài của mình qua `REQ_10`)* | ❌ *(Qua CMS `REQ_18`)* |

---

## 4. Luồng Nghiệp vụ Tổng thể

```mermaid
flowchart TD
    A["Người dùng mở Trang chủ"] --> B["GET /api/v1/posts?sort=latest&page=1&limit=10<br/>(optionalAuth)"]
    B --> C{"Có bài PUBLISHED không?"}
    C -- "Không" --> E["Hiển thị Empty State"]
    C -- "Có" --> D["Hiển thị Post Cards<br/>(Tác giả + badge Nghệ nhân, Timestamp, tag Làng nghề & Vùng miền,<br/>Tiêu đề, Ảnh/Video, likes_count, comments_count)"]
    D --> S{"Thao tác người dùng"}
    S -- "Đổi Sort: Nổi bật nhất / Mới nhất" --> R["Reset page=1 & tải lại GET /api/v1/posts?sort=..."]
    S -- "Bấm 'Xem thêm' / Cuộn trang" --> P["Tải trang tiếp theo & nối vào danh sách (khử trùng lặp)"]
    S -- "Nhấn vào Post Card" --> V["Mở trang Chi tiết Bài viết"]
    V --> VD["GET /api/v1/posts/:postId<br/>Nội dung đầy đủ + Action Bar (REQ_12) + Bình luận (REQ_11)"]
```

---

## 5. Đồng bộ Mô hình Dữ liệu (`posts` & `users`)

- **Thông tin tác giả công khai (tuân thủ Nghị định 13/2023/NĐ-CP):**
  ```json
  {
    "id": "usr_...",
    "full_name": "Nguyễn Văn Bảy",
    "avatar_url": "https://...",
    "role": "ARTISAN",
    "is_verified_artisan": true
  }
  ```
  *Tuyệt đối không trả `email`, `phone`, `password_hash`, `business_license_url`.*
- **Các trường chính của `Post`:** `id`, `title`, `content`, `media_urls` / `media_type` (`image` | `video` | `none`), `author_id`, `village_id` (liên kết `village_name`, `village_slug`, `region`), `likes_count`, `comments_count`, `status` (`PUBLISHED`), `consent_verified`, `attribution_name`, `published_at`, `created_at`.
- **Cờ cá nhân hóa (`optionalAuth`):** `is_liked: boolean`, `is_bookmarked: boolean` (mặc định `false` cho `Guest`).

---

## 6. Tóm tắt Hợp đồng API (`/api/v1`)

| Method | Path | Auth | Mô tả |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/posts?sort=latest\|popular&page=1&limit=10&village_id=` | `optionalAuth` | Danh sách bài viết `PUBLISHED` cho trang chủ và trang chi tiết làng nghề (`REQ_07`). |
| `GET` | `/api/v1/posts/:postId` | `optionalAuth` | Lấy đầy đủ nội dung 1 bài viết `PUBLISHED` (`404 NOT_FOUND` nếu không tồn tại hoặc chưa xuất bản). |

---

## 7. Danh sách User Stories

| Story ID | Tên User Story | Ưu tiên | File liên kết |
| :--- | :--- | :---: | :--- |
| `US-AV4-003-001` | Lướt & sắp xếp Bảng tin Cộng đồng trên trang chủ | Must | [US-AV4-003-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-001%20-%20Browse%20and%20Sort%20Social%20Feed%20on%20Homepage.md) |
| `US-AV4-003-002` | Phân trang bảng tin với nút Xem thêm (Load more) | Must | [US-AV4-003-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-002%20-%20Paginate%20Feed%20with%20Load%20More.md) |
| `US-AV4-003-003` | Xem toàn bộ nội dung Chi tiết Bài viết | Must | [US-AV4-003-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-003%20-%20Community%20Social%20Feed%20and%20Post%20Detail/US-AV4-003-003%20-%20View%20Full%20Post%20Detail%20Content.md) |

---

## 8. Yêu cầu Phi chức năng, Guardrails & Câu hỏi Mở

- **Hiệu năng:** Tải trang đầu < 3s trên thiết bị di động/4G; tối ưu thumbnail và lazy-load media.
- **Phi thương mại:** Không hiển thị giá bán lẻ, giỏ hàng, thanh toán hay mã giảm giá.
- **Quyền riêng tư & Ghi công:** Tuân thủ **Nghị định 13/2023/NĐ-CP**; tôn trọng `consent_verified` và `attribution_name`.
- **Khả năng truy cập (Accessibility):** Độ tương phản màu **WCAG >= 4.5:1**, bảng màu *Imperial Jade & Gold* (`Apex-Frontend/DESIGN.md`).
- **Câu hỏi mở cần chốt:**
  - [ ] Công thức chính xác cho **`Nổi bật nhất`** (`likes_count` đơn thuần hay `likes_count + comments_count`, toàn thời gian hay theo tuần/tháng).
  - [ ] Khi nhấn vào tag `Region` trên Post Card có lọc lại feed theo vùng miền đó không.
