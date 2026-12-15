---
name: craft-heritage-guardrails
description: Quy tắc nghiệp vụ, định vị phi thương mại và chuẩn đạo đức số hóa di sản bắt buộc cho dự án Làng nghề Việt Nam (Apex). Kích hoạt mỗi khi thiết kế UI, Prisma schema, REST API, viết code Frontend/Backend hoặc sinh nội dung liên quan đến làng nghề, nghệ nhân, đóng góp cộng đồng và quiz.
---

# Quy tắc cốt lõi dự án Làng nghề Việt Nam (Apex)

## 1. Định vị phi thương mại (BẮT BUỘC)
- Tên thương hiệu: **Apex – Làng nghề Việt Nam** (*Trải nghiệm văn hóa Việt*).
- Khẩu hiệu: **Làng nghề Việt Nam – Kết nối quá khứ, lan tỏa giá trị truyền thống**.
- Giá trị cốt lõi: **Lưu giữ – Lan tỏa – Kết nối**.
- Nghệ nhân là **Người nắm giữ và truyền tải di sản văn hóa**, KHÔNG phải người bán hàng.
- **CẤM** tự ý sinh bất kỳ thành phần thương mại điện tử nào trong phạm vi MVP (cả Frontend lẫn Backend/Database): giỏ hàng (`cart`), nút "Mua ngay", bảng giá bán lẻ, đơn hàng, mã giảm giá hay cổng thanh toán.

## 2. Đạo đức số hóa & Quyền ghi công nghệ nhân (Enforced ở cả Shared & Backend)
- Mọi bản ghi hồ sơ nghệ nhân (`artisans`), bước quy trình (`craft_steps`) và bài đóng góp cộng đồng (`contributions`) **BẮT BUỘC** có:
  - `attribution_name`: Tên đầy đủ của nghệ nhân hoặc cộng đồng làng nghề.
  - `village_id`: Khóa ngoại liên kết tới làng nghề gốc (`villages.id`).
  - `consent_verified`: Cờ boolean xác nhận nghệ nhân / chủ thể đã đồng thuận cho phép xuất bản.
- **Ràng buộc hiển thị công khai (Public API & Mobile App):**
  - Chỉ trả về bản ghi khi `status = 'PUBLISHED'` và `consent_verified = true` (và `attribution_name` không rỗng).
  - Ràng buộc này được cưỡng chế đồng nhất tại `packages/shared/src/utils/publishGuard.ts` (`Apex-Frontend`) và `src/utils/publishGuard.ts` (`Apex-Backend`).
- **Ràng buộc Admin CMS (`/api/v1/admin/*`):**
  - Chặn xuất bản nghệ nhân (`POST /api/v1/admin/artisans/:id/publish`) hoặc duyệt/xuất bản đóng góp (`PATCH /api/v1/admin/contributions/:id/moderate`) bằng mã lỗi HTTP `422 ETHICAL_GUARDRAIL_BLOCKED` nếu thiếu `consent_verified = true`, `attribution_name` hoặc `village_id`.

## 3. Tiêu chuẩn UX cho 3 Persona mục tiêu
- **Người trẻ (18–30 tuổi) — Mobile App (`apps/mobile`):** Thiết kế Mobile-first (Expo / React Native), cho phép khám phá bản đồ, đọc thư viện, tra từ điển thuật ngữ, học Knowledge Cards và làm thử Quiz **không bắt buộc đăng nhập**. Chỉ yêu cầu đăng nhập khi lưu bộ sưu tập, gửi đóng góp hoặc đồng bộ huy hiệu cá nhân.
- **Nghệ nhân & Hộ làm nghề — Assisted CMS (`apps/web-admin` & luồng đóng góp):** Không bắt nghệ nhân lớn tuổi tự thao tác dashboard phức tạp; mọi nội dung đi qua Biên tập viên hiện trường kèm bước Xem trước (Preview) và xác nhận `consent_verified`.
- **Giáo viên (Giáo dục địa phương – 35 tiết/năm):** Giao diện rõ chữ, độ tương phản cao (WCAG >= 4.5:1), luôn hiển thị nguồn trích dẫn (`sources`, `source_citation`) minh bạch để trình chiếu trong tiết học 45 phút.

## 4. Phạm vi kiến trúc 3 Repository MVP
- **`Apex-document`:** Tài liệu khám phá (Discovery, RFP, Persona, CJM), AI Skills Kit (`.agents/skills/`) và đặc tả Spec-Kit.
- **`Apex-Frontend`:** Monorepo npm workspaces gồm `apps/mobile` (React Native / Expo Router), `apps/web-admin` (Next.js App Router + Tailwind CSS) và `packages/shared` (`@apex/shared`).
- **`Apex-Backend`:** RESTful API độc lập (Express + TypeScript + Prisma ORM + PostgreSQL + Zod + JWT RBAC + Vitest/Supertest).
- Mọi màn hình UI phải xử lý đủ **4 trạng thái**: `Loading`, `Success`, `Empty`, `Error`.
- Không tự ý đưa tính năng Phase 2 (VR360, hiện vật 3D, đặt vé, đa ngôn ngữ) vào code MVP.
