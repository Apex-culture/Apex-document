---
name: apex-dev-workflow
description: Kỹ năng Developer Full-stack (DEV-1 đến DEV-6) trên Google Antigravity cho dự án Làng nghề Việt Nam (Apex). Kích hoạt khi thiết kế kiến trúc 3-repo, Prisma PostgreSQL ERD, REST API Express/Zod/JWT, phát triển Frontend Monorepo (Expo Mobile + Next.js Web Admin + @apex/shared), debug, review PR hoặc chuẩn bị deploy (Gates 2–5).
---

# Developer Full-Stack Workflow – Apex

## Kiến trúc 3 Repository & Tech Stack chuẩn hiện tại

```text
Apex-culture/
├── Apex-document/    # Tài liệu dự án, RFP, Personas, .agents/skills/, Spec-Kit specs
├── Apex-Frontend/    # Monorepo (npm workspaces)
│   ├── packages/shared   (@apex/shared: Design Tokens, Domain Types, publishGuard, quizScoring, vietnameseSearch)
│   ├── apps/mobile       (@apex/mobile: React Native + Expo Router cho Người trẻ, Giáo viên, Cộng tác viên)
│   └── apps/web-admin    (@apex/web-admin: Next.js App Router + Tailwind CSS cho Quản trị viên CMS)
└── Apex-Backend/     # Standalone REST API
    ├── prisma/           (schema.prisma 11 bảng PostgreSQL + seed.ts)
    ├── src/modules/      (auth, villages, artisans, glossary, library, learning, quizzes, contributions, users, admin)
    ├── src/middleware/   (auth JWT RBAC, validate Zod, error handler)
    └── tests/            (Vitest + Supertest unit & integration tests)
```

- **Frontend Mobile:** React Native + Expo Router + TypeScript (`apps/mobile`)
- **Frontend Web Admin CMS:** Next.js App Router + React 19 + Tailwind CSS + TypeScript (`apps/web-admin`)
- **Shared Package:** `@apex/shared` (nguồn sự thật duy nhất cho Domain Types & Design Tokens phía Frontend)
- **Backend API:** Node.js + Express + TypeScript (`strict: true`) + Zod + JWT (`jsonwebtoken`) + `bcryptjs` + Helmet + CORS
- **Database:** PostgreSQL 16 (Docker Compose local / Supabase / Neon) + Prisma ORM (`@prisma/client`)
- **Media:** Cloudinary (ảnh WebP) + YouTube/Vimeo embed cho video phỏng vấn có phụ đề

## DEV-1: Solution Architecture & Database Design (Tuần 2 – Gate 2)
1. Duy trì sơ đồ kiến trúc Mermaid (`Mobile / Web Admin <-> Express REST API /api/v1 <-> Prisma PostgreSQL <-> Cloudinary/YouTube`).
2. Đồng bộ 11 bảng cốt lõi trong `Apex-Backend/prisma/schema.prisma` với Domain Types trong `Apex-Frontend/packages/shared/src/types/`:
   - **Di sản làng nghề:** `villages`, `craft_steps`
   - **Nghệ nhân:** `artisans` (có `attribution_name`, `consent_verified`, `consent_signed_date`, `status`)
   - **Thư viện & Từ điển:** `glossary_terms`, `library_media`
   - **Học tập & Gamification:** `learning_packs`, `quiz_questions`, `heritage_badges`
   - **Người dùng & Assisted CMS:** `users`, `user_badges`, `contributions`
3. Mọi thay đổi API phải cập nhật bảng RESTful API Contract trong `Apex-Backend/README.md` (Method, Path, Auth/RBAC, Request Zod Schema, Response JSON `{ success, data, meta | error }`).

## DEV-2 & DEV-5: Code Generation & Feature Integration (Tuần 3–4)
- Sinh code hoàn chỉnh, chạy được ngay, **không để lại `// TODO`** hay hàm rỗng.
- Validate toàn bộ payload bằng **Zod** (`validateBody(schema)`), trả mã lỗi nhất quán (`400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `403 FORBIDDEN`, `422 ETHICAL_GUARDRAIL_BLOCKED`).
- Bảo vệ toàn bộ `/api/v1/admin/*` bằng `requireAuth` + `requireRole('admin')`.
- Xử lý đủ 4 trạng thái UI (`Loading`, `Success`, `Empty`, `Error`) trong `apps/mobile` và `apps/web-admin`.
- Chạy kiểm chứng trước khi commit:
  - `Apex-Frontend`: `npm run typecheck` (kiểm tra cả `@apex/shared`, `@apex/web-admin`, `@apex/mobile`).
  - `Apex-Backend`: `npm run typecheck && npm run build && npm test`.

## DEV-3: Systematic Debugging (Tuần 3–4)
1. Đọc kỹ stack trace và giải thích chính xác nguyên nhân gốc rễ.
2. Đưa ra bản vá tối thiểu, an toàn nhất (không sửa lan sang module không liên quan).
3. Viết thêm test case tái hiện lỗi (regression test) trong `Apex-Backend/tests/` hoặc workspace tương ứng để xác nhận lỗi không tái phát.

## DEV-4: Code Review & Security Audit (Tuần 3–5)
Kiểm tra mọi Pull Request trên 4 tiêu chí:
1. **Logic & Guardrails:** Kiểm tra `consent_verified === true` và `attribution_name` ở cả API public và Admin publish; không lọt thành phần thương mại điện tử.
2. **Bảo mật:** SQL Injection (dùng Prisma parameterized queries), XSS, không commit `.env`, kiểm tra JWT + RBAC cho `/api/v1/admin/*`, tuân thủ Nghị định 13/2023/NĐ-CP.
3. **Clean Code & Type Safety:** Đồng bộ type giữa `Apex-Backend` và `@apex/shared`, tách controller/schema/routes gọn gàng.
4. **Hiệu năng:** Index đúng cột lọc (`region`, `category`, `status`, `consent_verified`), tránh N+1 query, tối ưu ảnh lazy-load trên Mobile.

## DEV-6: Deployment Assistant & Release Docs (Tuần 5 – Gate 5)
- Kiểm tra Pre-deployment Checklist: biến môi trường (`DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGIN`), chạy `prisma migrate deploy` / `prisma db push`, backup PostgreSQL, HTTPS/SSL, tắt debug log.
- Soạn **Release Notes** và **Product Usage Guide** cho đội kiểm thử UAT.
