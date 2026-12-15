---
name: apex-fullstack-speckit
description: Quy trình Fullstack Spec-Driven Development (Spec-Kit) chuẩn cho dự án 3-repo Apex (Apex-document + Apex-Frontend + Apex-Backend). Kích hoạt khi khởi tạo tính năng fullstack mới, đồng bộ API Contract giữa Backend (Express/Prisma) và Frontend (Expo Mobile + Next.js Admin + @apex/shared) bằng chuỗi lệnh /speckit-*.
---

# Apex Fullstack Spec-Kit Workflow (Spec-Driven Development)

Skill này kết nối bộ **GitHub Spec Kit (`specify-cli`)** đã cài đặt tại `.specify/` & `.agents/skills/speckit-*` với kiến trúc 3-repo thực tế của dự án **Apex – Làng nghề Việt Nam**.

## 1. Khi nào dùng Fullstack Spec-Kit?
- Khi xây dựng tính năng mới chạy xuyên suốt **Database -> Backend API -> Shared Types -> Mobile / Web Admin UI** (ví dụ: nối `MobileStoreContext` / `AdminStoreContext` với API thật, thêm chức năng upload media Cloudinary, thêm Educator Classroom Pack, v.v.).
- Khi cần tránh "vibe coding" rời rạc, đảm bảo Frontend và Backend không lệch contract.

## 2. Chuỗi 6 bước Fullstack Spec-Driven chuẩn

| Bước | Skill / Lệnh | Đầu ra chính | Repo tác động |
| :--- | :--- | :--- | :--- |
| **1. Hiến pháp** | `/speckit-constitution` | Cập nhật `.specify/memory/constitution.md` (ràng buộc phi thương mại, `consent_verified`, tech stack) | `Apex-document` |
| **2. Đặc tả** | `/speckit-specify` | Tạo `specs/<feature>/spec.md` gồm User Stories, Acceptance Criteria (`Given/When/Then`) & Edge Cases | `Apex-document` |
| **3. Làm rõ** *(tùy chọn)* | `/speckit-clarify` | Hỏi đáp chốt các điểm mơ hồ (Auth, RBAC, phân trang, trạng thái rỗng/lỗi) | `Apex-document` |
| **4. Kiến trúc & Kế hoạch** | `/speckit-plan` | Tạo `plan.md`, cập nhật Prisma ERD, Zod Schema, REST API Contract (`/api/v1/*`) và màn hình UI 4 trạng thái | `Apex-document` |
| **5. Phân rã tác vụ** | `/speckit-tasks` + `/speckit-analyze` | Tạo `tasks.md` chia rõ nhóm task: `[BE-DB]` -> `[BE-API]` -> `[FE-SHARED]` -> `[FE-MOBILE/ADMIN]` -> `[QA-TEST]` | `Apex-document` |
| **6. Thực thi & Kiểm chứng** | `/speckit-implement` | Code lần lượt theo thứ tự: Prisma/Backend -> `@apex/shared` -> Mobile/Web Admin -> Test & Typecheck | `Apex-Backend` & `Apex-Frontend` |

## 3. Quy tắc đồng bộ Fullstack bắt buộc khi `/speckit-implement`
1. **Backend trước (`Apex-Backend`):**
   - Cập nhật `prisma/schema.prisma` -> chạy `npm run prisma:generate`.
   - Viết Zod schema + Controller + Routes + áp dụng `publishGuard` (nếu liên quan nghệ nhân/đóng góp).
   - Viết Vitest + Supertest trong `tests/` và chạy `npm run typecheck && npm run build && npm test`.
2. **Shared Types tiếp theo (`Apex-Frontend/packages/shared`):**
   - Đồng bộ DTO/Type trong `packages/shared/src/types/` khớp 100% response JSON của Backend.
3. **UI cuối cùng (`apps/mobile` & `apps/web-admin`):**
   - Dùng Design Tokens từ `@apex/shared/src/theme` (*Imperial Jade & Gold*).
   - Đảm bảo đủ 4 trạng thái UI (`Loading`, `Loaded`, `Empty`, `Error`) và chạy `npm run typecheck`.
4. **Hội tụ (`/speckit-converge`):**
   - Rà soát lại codebase so với `spec.md` để bổ sung nốt task còn thiếu trước khi commit & push.
