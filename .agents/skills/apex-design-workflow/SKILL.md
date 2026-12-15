---
name: apex-design-workflow
description: Kỹ năng Product Designer (UI/UX) cho dự án Làng nghề Việt Nam (Apex). Kích hoạt khi thiết kế màn hình cho Expo Mobile App (apps/mobile) hoặc Next.js Web Admin CMS (apps/web-admin), sử dụng Design Tokens từ @apex/shared (Concept Imperial Jade & Gold), kiểm tra 4 trạng thái UI hoặc tạo Prototype (Gate 2).
---

# Product Designer (UI/UX) Workflow – Apex

> **Tài liệu chuẩn bắt buộc tham chiếu:** `Apex-Frontend/DESIGN.md` (quy chuẩn đầy đủ 60-30-10 Color System, Typography tiếng Việt, Decor Layering, Bộ 15+5 `ApexIcon`, Core Components và Troubleshooting).

## 1. Hệ thống ngôn ngữ thiết kế chuẩn (`@apex/shared/src/theme`)
- **Phong cách:** *Concept 01 – Imperial Jade & Gold* kết hợp Tạp chí kể chuyện văn hóa đương đại (Editorial Cultural Storytelling) — trang nhã, truyền thống trên nền giấy dó nhưng hiện đại, dễ dùng với Gen Z.
- **Bảng màu chuẩn (đồng bộ 100% với `packages/shared/src/theme/colors.ts`):**
  - **Jade Green (Primary CTA, active tab, map pin, quiz đúng):** `#17634B`
  - **Deep Green (Tiêu đề serif, wordmark, điểm nhấn sâu):** `#183F32`
  - **Heritage Gold (Huy hiệu, pill nổi bật, viền accent):** `#D6B85A` (nền mềm `#F6EBC9`)
  - **Terracotta Brown (Điểm nhấn gốm/mộc thủ công):** `#A96F4C`
  - **Dó Paper Cream (Nền chính):** `#FAF6E9` | **Parchment:** `#F3EBD3` | **Card White:** `#FFFDF5`
  - **Chữ nội dung (WCAG >= 4.5:1):** `#1F2937` | **Phụ đề:** `#5C6660`
- **Typography (`packages/shared/src/theme/typography.ts`):**
  - Tiêu đề di sản (Serif): `Playfair Display`
  - Nội dung, điều hướng, biểu mẫu (Sans-serif): `Inter`

## 2. Phân tách 2 ứng dụng giao diện trong `Apex-Frontend`
1. **Mobile App (`apps/mobile` — Expo Router / React Native):** Dành cho Người trẻ (18–30), Giáo viên và Cộng tác viên/Nghệ nhân đóng góp.
   - **Tabs chính (`app/(tabs)/`):** Trang chủ Khám phá (`index.tsx`), Bản đồ Di sản (`map.tsx`), Thư viện Số & Từ điển (`library.tsx`), Hồ sơ & Huy hiệu (`profile.tsx`).
   - **Luồng chi tiết:** Chi tiết Làng nghề (`villages/[slug].tsx`), Quiz Di sản (`villages/[slug]/quiz.tsx`), Bộ thẻ học (`learning/[slug].tsx`), Chân dung Nghệ nhân (`artisans/[id].tsx`), Đóng góp tư liệu (`contribute/`), Đăng nhập tùy chọn (`(auth)/login.tsx`).
2. **Web Admin CMS (`apps/web-admin` — Next.js App Router + Tailwind CSS):** Dành riêng cho Quản trị viên & Biên tập viên hiện trường.
   - **Các trang (`src/app/`):** Tổng quan Dashboard (`/`), Quản lý Làng nghề (`/villages`), Quản lý Nghệ nhân kèm Preview & `consent_verified` (`/artisans`), Kiểm duyệt Đóng góp (`/moderation`), Ngân hàng Quiz & Từ điển (`/quizzes`), Đăng nhập Admin (`/login`).

## 3. Checklist bắt buộc cho mọi màn hình (DESIGN-1)
- Luôn dùng Design Tokens từ `@apex/shared` (không hardcode màu ngoài palette).
- Đáp ứng đủ **4 trạng thái UI**:
  1. `Loaded` (hiển thị đầy đủ nội dung & nguồn trích dẫn)
  2. `Loading` (skeleton mượt, không giật layout)
  3. `Empty` (thông báo thân thiện + nút xóa bộ lọc / quay lại)
  4. `Error` (thông báo lỗi rõ ràng + nút "Thử lại")
- Không chứa bất kỳ nút thương mại điện tử nào; mọi trang nghệ nhân bắt buộc có nhãn ghi công `attribution_name` và lưu ý ứng xử văn hóa (`etiquette_notes`).
