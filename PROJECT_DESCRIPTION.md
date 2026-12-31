# Mô Tả Dự Án — Apex Culture (Vietnamese Craft Villages)

> **Khẩu hiệu:** *Làng nghề Việt Nam – Kết nối quá khứ, lan tỏa giá trị truyền thống*  
> **Giá trị cốt lõi:** **Lưu giữ (Preserve) – Lan tỏa (Spread) – Kết nối (Connect)**  
> **Nguồn tổng hợp:** `Apex-document` (`RFP v2.1`, `Requirement Backlog 20-REQ`, `Persona & Target User`, `Business Documents/04 Epics - PRD`, `README.md`)  
> **Cập nhật:** 28/12/2026

---

## 1. Thông tin chung

| Hạng mục | Chi tiết |
| :--- | :--- |
| **Tên dự án** | **Vietnamese Craft Villages** (Apex Culture) — Nền tảng Khám phá, Trải nghiệm & Lập lịch trình AI cho Làng nghề Truyền thống Việt Nam |
| **Nhóm phát triển** | **Apex** (Group 3 — 6 thành viên) |
| **Mã dự án Jira** | `AV` |
| **Định vị sản phẩm** | Nền tảng khám phá và lập kế hoạch trải nghiệm làng nghề truyền thống (tương tự TripAdvisor / Riviu chuyên biệt cho làng nghề). **100% phi thương mại** — không có giỏ hàng, thanh toán, bán lẻ hay đặt tour trực tuyến trong phạm vi MVP. |
| **Phạm vi MVP** | **5 Epics · 20 Core Requirements (`REQ_01` – `REQ_20`) · 2 Sprints** (thí điểm với 5–10 làng nghề đại diện Bắc – Trung – Nam) |
| **Sprint 1** | 22/12/2026 – 29/12/2026 (Hạ tầng, Tài khoản, Bản đồ, Khám phá, Bảng tin cộng đồng) |
| **Sprint 2** | 30/12/2026 – 05/01/2027 (Báo cáo vi phạm, AI Trip Planner Chatbot, Admin CMS & Dashboard) |

---

## 2. Bối cảnh & Bài toán cần giải quyết

### Thực trạng
- Việt Nam có hơn **5.400 làng nghề truyền thống** (Báo Nhân Dân / Hiệp hội Làng nghề Việt Nam, 12/2025), trong đó **1.975 làng nghề được công nhận** với hơn **2,1 triệu lao động** (VnEconomy, 09/2025).
- **63%** người khảo sát quan tâm làng nghề tại Huế ở độ tuổi **18–30** (Tạp chí Khoa học HUIT), và **76%** du khách Gen Z Việt Nam chủ động tìm kiếm điểm đến địa phương ít người biết (Tạp chí Công Thương, 11/2026).
- Ngược lại, nhiều làng nghề đang đối mặt nguy cơ mai một (ví dụ: sơn mài Hạ Thái, múa rối nước Đào Thục thiếu nhân lực trẻ; thêu tay Quất Động chỉ còn 1–2 hộ giữ nghề), và gần **70%** chủ hộ làng nghề thiếu đào tạo bài bản về kỹ thuật/quản lý (Làng Nghề Việt, 01/2026).

### 4 vấn đề cốt lõi cần giải quyết
1. **Thông tin phân mảnh, thiếu tính thực tế:** Người trẻ phải tự ghép thông tin từ Google Maps, TikTok, blog cũ mà vẫn không rõ giờ mở cửa, chi phí dự kiến hay hoạt động trải nghiệm trực tiếp.
2. **Lập lịch trình thủ công tốn thời gian:** Không có công cụ chuyển đổi dữ liệu làng nghề thành lịch trình tham quan thực tế theo thời gian & ngân sách (Sáng – Trưa – Chiều).
3. **Rào cản công nghệ & thiếu kênh xác thực cho nghệ nhân:** Nghệ nhân lớn tuổi khó tự quản lý tài khoản mạng xã hội, dễ bị giả mạo hoặc đưa tin sai lệch về lịch sử, quy trình làm nghề.
4. **Bài viết chất lượng dễ bị trôi & nghẽn kiểm duyệt:** Thiếu không gian cộng đồng neo theo địa điểm làng nghề, đồng thời cần cân bằng giữa độ tin cậy văn hóa và tốc độ đăng/sửa bài (**post-moderation + báo cáo cộng đồng**).

---

## 3. Tầm nhìn & 3 Trụ cột sản phẩm

**Vietnamese Craft Villages** kết nối mượt mà từ khâu **khám phá trên bản đồ** đến **chuyến trải nghiệm thực tế**, dựa trên 3 trụ cột:

1. **Bản đồ tương tác Bắc – Trung – Nam (Single Source of Truth):** Dữ liệu marker, tọa độ, giờ mở cửa, chi phí tham khảo và hoạt động trải nghiệm được đồng bộ trực tiếp từ bảng `craft_villages` trong database.
2. **AI Trip Planner Chatbot dựa trên dữ liệu thật:** Sinh lịch trình Sáng / Trưa / Chiều từ database `craft_villages` (hạn chế AI bịa địa điểm), hỗ trợ hội thoại nối tiếp và lưu lịch trình cá nhân.
3. **Cộng đồng chia sẻ có xác thực:** Người dùng đăng trải nghiệm kèm ảnh/video & nguồn minh chứng, nghệ nhân có huy hiệu **`Nghệ nhân xác thực`**, Admin gắn nhãn **`Đã xác thực`** và xử lý báo cáo vi phạm.

---

## 4. Đối tượng người dùng & Phân quyền hệ thống

Bản phạm vi MVP tinh gọn gồm **3 nhóm người dùng mục tiêu** và **4 vai trò hệ thống** (`Guest` + 3 vai trò đăng nhập):

| Vai trò hệ thống | Đối tượng đại diện (Persona) | Quyền hạn chính |
| :--- | :--- | :--- |
| **`Guest`** *(Chưa đăng nhập)* | Khách ghé thăm lần đầu | Tìm kiếm/lọc làng nghề, xem bản đồ tương tác, xem chi tiết làng nghề, đọc bảng tin cộng đồng, xem bình luận & sao chép link chia sẻ. |
| **`MEMBER`** | **Persona 1 — Người trẻ khám phá (18–30)** (*Nguyễn Minh Anh*) & **Persona 3 — Người đóng góp nội dung** (*Lê Hoàng Nam*) | Đăng ký/đăng nhập, quản lý hồ sơ cá nhân, tạo/sửa/xóa bài viết kèm minh chứng, bình luận, thích/lưu/chia sẻ, báo cáo vi phạm, chat AI lập & lưu lịch trình. |
| **`ARTISAN`** | **Persona 2 — Nghệ nhân & Đại diện hộ làm nghề** (*Ông Trần Văn Bảy & con trai Trần Minh Hùng*) | Toàn bộ quyền của `MEMBER`, cộng thêm đăng ký xác thực bằng **giấy đăng ký hộ kinh doanh**, hiển thị huy hiệu **`Nghệ nhân xác thực`**, ưu tiên kiểm duyệt bài viết. |
| **`ADMIN`** | Quản trị viên nền tảng | Toàn quyền trên Web Admin CMS: quản lý user & duyệt `Nghệ nhân xác thực`, CRUD dữ liệu làng nghề/tọa độ, kiểm duyệt & gắn nhãn `Đã xác thực` cho bài viết, xử lý báo cáo vi phạm, xem Dashboard tổng quan. |

> **Lưu ý phạm vi:** Các vai trò/tính năng từ bản khám phá ban đầu như `Teacher`, `Quiz`, `Learning Packs`, `Heritage Badges`, `Audio/TTS`, `Offline PWA`, hay thương mại điện tử **không thuộc phạm vi MVP hiện tại**.

---

## 5. Phạm vi tính năng (5 Epics · 20 Requirements)

| Epic | REQ ID | Tên yêu cầu | Vai trò | Ưu tiên | Sprint |
| :--- | :---: | :--- | :--- | :---: | :---: |
| **1. User & Account Management** | `REQ_01` | Đăng ký tài khoản (`Member` & `Artisan` kèm giấy ĐKKD) | Member, Artisan | Must | Sprint 1 |
| | `REQ_02` | Đăng nhập / Đăng xuất (phân quyền RBAC) | Member, Artisan, Admin | Must | Sprint 1 |
| | `REQ_03` | Quản lý hồ sơ cá nhân (avatar, bio, Bài viết của tôi, Đã lưu) | Member, Artisan | Should | Sprint 1 |
| **2. Craft Village Map & Discovery** | `REQ_04` | Tìm kiếm làng nghề & bài viết (đồng bộ List & Map) | Guest, Member, Artisan | Must | Sprint 1 |
| | `REQ_05` | Lọc theo Vùng miền (Bắc – Trung – Nam) & Loại nghề | Guest, Member, Artisan | Must | Sprint 1 |
| | `REQ_06` | Bản đồ văn hóa làng nghề tương tác | Guest, Member, Artisan | Must | Sprint 1 |
| | `REQ_07` | Trang chi tiết làng nghề (thông tin trải nghiệm & lượt xem) | Guest, Member, Artisan | Must | Sprint 1 |
| **3. Social Feed & Community Sharing** | `REQ_08` | Bảng tin cộng đồng (`Latest` / `Most Popular`, phân trang) | Guest, Member, Artisan | Must | Sprint 1 |
| | `REQ_09` | Đăng bài chia sẻ trải nghiệm kèm nguồn minh chứng | Member, Artisan | Must | Sprint 1 |
| | `REQ_10` | Quản lý bài viết cá nhân (xem, sửa trực tiếp, xóa) | Member, Artisan | Must | Sprint 1 |
| | `REQ_11` | Bình luận dưới bài viết (thêm, sửa, xóa, báo cáo) | Member, Artisan | Must | Sprint 1 |
| | `REQ_12` | Thích, lưu (bookmark) & chia sẻ bài viết/làng nghề | Member, Artisan | Should | Sprint 1 |
| | `REQ_13` | Báo cáo nội dung/bình luận không phù hợp hoặc sai sự thật | Member, Artisan | Should | Sprint 2 |
| **4. AI Trip Planner (Chatbot)** | `REQ_14` | Chat với AI sinh lịch trình trải nghiệm từ dữ liệu thật | Member, Artisan | Must | Sprint 2 |
| | `REQ_15` | Tiếp tục hội thoại điều chỉnh & lưu lịch trình cá nhân | Member, Artisan | Should | Sprint 2 |
| **5. Content Management (CMS)** | `REQ_16` | Quản lý tài khoản người dùng & duyệt `Nghệ nhân xác thực` | Admin | Must | Sprint 2 |
| | `REQ_17` | Quản lý dữ liệu làng nghề (tọa độ, giờ mở cửa, chi phí, ẩn mềm) | Admin | Must | Sprint 2 |
| | `REQ_18` | Kiểm duyệt bài viết & gắn nhãn `Đã xác thực` | Admin | Must | Sprint 2 |
| | `REQ_19` | Xử lý báo cáo vi phạm từ cộng đồng | Admin | Should | Sprint 2 |
| | `REQ_20` | Xem Dashboard tổng quan hệ thống (thống kê & Top 5) | Admin | Should | Sprint 2 |

### Ngoài phạm vi MVP (Phase 2+)
- Học ngôn ngữ, Quiz/bài học, Audio/TTS, tài liệu giảng dạy trường học, huy hiệu học tập.
- Thanh toán, giỏ hàng, đặt vé/tour trực tuyến, quyên góp.
- Vector DB/RAG phức tạp, Offline PWA, VR360/3D/AR, đa ngôn ngữ.

---

## 6. Chỉ số thành công (KPIs)

| Mục tiêu | Chỉ số mục tiêu |
| :--- | :--- |
| **Cơ sở dữ liệu bản đồ chuẩn hóa** | Seed **5–10** làng nghề đầy đủ thông tin ở Sprint 1; đạt **>= 25** làng nghề sau 90 ngày |
| **Rút ngắn thời gian lập kế hoạch** | Từ ~25–30 phút xuống **<= 3 phút** để tìm làng nghề và sinh lịch trình AI |
| **Mức độ sử dụng AI Trip Planner** | **>= 40%** người dùng đăng nhập dùng AI và lưu ít nhất 1 lịch trình trong 90 ngày đầu |
| **Độ tin cậy cộng đồng** | **100%** tài khoản Artisan được xác minh giấy tờ trước khi cấp badge; **100%** báo cáo xử lý trong **<= 48 giờ** |
| **Mức độ hài lòng** | Đánh giá trung bình **>= 4.2/5.0** (người trẻ) và **>= 4.5/5.0** (nghệ nhân/đại diện xưởng) |

---

## 7. Kiến trúc 3 Repository & Cấu trúc tài liệu

| Repository | Vai trò | Công nghệ |
| :--- | :--- | :--- |
| **`Apex-document`** | Single Source of Truth cho tài liệu Discovery, Business Documents (PRDs & User Stories), AI Skills Kit (`.agents/skills/`) và GitHub Spec-Kit (`.specify/`) | Markdown, GitHub Spec Kit (`specify-cli`) |
| **`Apex-Frontend`** | Monorepo giao diện người dùng & quản trị (`apps/mobile`, `apps/web-admin`, `packages/shared`) | Expo / React Native, Next.js App Router, Tailwind CSS, TypeScript |
| **`Apex-Backend`** | RESTful API độc lập, bảo mật JWT/RBAC, lưu trữ dữ liệu & kiểm soát nghiệp vụ | *(Xem ghi chú đồng bộ tài liệu bên dưới)* |

> **Ghi chú kỹ thuật về đồng bộ tài liệu:** Một số tài liệu khung cũ trong `Apex-document` (`README.md`, `.specify/memory/constitution.md`, `.agents/skills/`) vẫn ghi tech stack ban đầu là `Express + Zod + Vitest` và phạm vi cũ `F01–F10` (`Quiz`, `Teacher`, `Heritage Badges`). Trong thực tế triển khai hiện tại, `Apex-Backend` đang dùng **NestJS + TypeScript + Prisma ORM + PostgreSQL 16 (Docker) + `class-validator` + Jest** theo phạm vi **20-REQ** ở trên.

### Tổ chức thư mục `Apex-document`
```text
Apex-document/
├── README.md                              # Giới thiệu AI Skills Kit & Spec-Kit
├── PROJECT_DESCRIPTION.md                 # Tài liệu mô tả tổng quan dự án (file này)
├── Documet/
│   ├── W01_Discover & Validate/           # RFP v2.1, Requirement Backlog (20-REQ), Persona, CJM
│   └── W02_Define_and_Design/             # Slide báo cáo Gate 1–2 & screenshots prototype
├── Business Documents/
│   ├── 04 Epics - PRD/                    # Mục lục Epic & PRD chi tiết
│   │   ├── User & Account Management PRDs/    (PRD-AV2-001, 002, 003)
│   │   ├── Craft Village Map & Discovery PRDs/(PRD-AV3-001, 002)
│   │   └── Social Feed & Community Sharing PRDs/ (PRD-AV4-001, 002, 003)
│   └── 05 User Stories/                   # User Stories chi tiết ánh xạ 1–1 theo từng PRD
├── .agents/skills/                        # 7 Apex workflow skills + 9 Spec-Kit skills
└── .specify/                              # Cấu hình & Hiến pháp GitHub Spec Kit
```

---

## 8. Quy trình làm việc chuẩn (Spec-Driven Development)

Mọi tính năng mới đi theo chuỗi 6 bước qua **GitHub Spec Kit** tích hợp với Google Antigravity:

1. **`/speckit-constitution`** — Cập nhật Hiến pháp & quy tắc bất biến (phi thương mại, bảo mật, kiến trúc).
2. **`/speckit-specify`** — Đặc tả User Story, Acceptance Criteria (`Given / When / Then`) & Edge Cases.
3. **`/speckit-clarify`** — Chốt các điểm mơ hồ về Auth, RBAC, phân trang, trạng thái lỗi.
4. **`/speckit-plan`** — Thiết kế Prisma ERD, REST API Contract (`/api/v1/*`) và 4 trạng thái UI (`Loading`, `Loaded`, `Empty`, `Error`).
5. **`/speckit-tasks` + `/speckit-analyze`** — Phân rã task theo thứ tự `[BE-DB]` → `[BE-API]` → `[FE-SHARED]` → `[FE-MOBILE/ADMIN]` → `[QA-TEST]`.
6. **`/speckit-implement` + `/speckit-converge`** — Triển khai, chạy kiểm chứng (`typecheck`, `build`, `test`) và rà soát độ khớp với spec trước khi mở PR.

---

## 9. Chuẩn thiết kế & Bảo mật cốt lõi

- **Thiết kế UI/UX:** *Concept 01 – Imperial Jade & Gold* (`#FAF6E9`, `#FFFDF5`, `#17634B`, `#183F32`, `#D6B85A`, `#C0392B`), font `Playfair Display` + `Inter`, tương phản WCAG >= 4.5:1, đủ **4 trạng thái UI** (`Loading`, `Loaded`, `Empty`, `Error`).
- **Quyền riêng tư (Nghị định 13/2023/NĐ-CP):** Các API công khai chỉ trả thông tin tối thiểu của tác giả (`id`, `full_name`, `avatar_url`, `role`, `is_verified_artisan`); tuyệt đối không lộ `email`, `phone`, `password_hash`, hay `business_license_url`.
- **Bảo mật & API Contract:** Base path `/api/v1`, xác thực JWT Fail-closed (`optionalAuth` cho đọc công khai, `requireAuth` cho ghi), kiểm tra quyền sở hữu trên Backend, validate đầu vào đầy đủ.
