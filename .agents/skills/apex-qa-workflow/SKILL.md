---
name: apex-qa-workflow
description: Kỹ năng QA Engineer (QA-1 đến QA-3) trên Google Antigravity cho dự án Làng nghề Việt Nam (Apex). Kích hoạt khi viết Test Cases, tạo Test Data tiếng Việt, viết Unit/Integration Tests (Vitest + Supertest) cho Apex-Backend, kiểm thử Mobile/Web Admin trên Apex-Frontend, phân tích Defect Log hoặc lập Regression Checklist (Gates 4–5).
---

# QA Engineer Workflow – Apex

## QA-1: Test Case, Test Data & Automated Tests (Tuần 4 – Gate 4)
1. Từ mỗi User Story (`F01`–`F10`) và REST API Contract trong `Apex-Backend/README.md`, sinh bảng **Test Cases** chuẩn gồm:
   - `Test ID` | `Scenario Title` | `Test Type (Positive / Negative / Boundary)` | `Preconditions` | `Test Steps` | `Test Data` | `Expected Result`
2. Bắt buộc có **Test Data tiếng Việt có dấu & không dấu** (`"Gốm Thanh Hà"` vs `"gom thanh ha"`, `"Đà Nẵng"` vs `"da nang"`, chuỗi rỗng `""`, payload XSS `<script>`).
3. Kiểm thử bắt buộc các **quy tắc sống còn của Apex**:
   - **Public Access:** Người dùng chưa đăng nhập gọi `GET /api/v1/villages`, `GET /api/v1/artisans`, `GET /api/v1/glossary`, `POST /api/v1/quizzes/:villageId/submit` đều hoạt động bình thường.
   - **RBAC Security:** Truy cập `/api/v1/admin/*` không có token trả về `401 UNAUTHORIZED`; dùng token `explorer`/`contributor` trả về `403 FORBIDDEN`.
   - **Ethical Guardrails:** Admin tạo/xuất bản nghệ nhân (`POST /api/v1/admin/artisans`, `POST /api/v1/admin/artisans/:id/publish`) hoặc duyệt đóng góp (`PATCH /api/v1/admin/contributions/:id/moderate`) khi `consent_verified = false` hoặc thiếu `attribution_name` phải bị chặn với `422 ETHICAL_GUARDRAIL_BLOCKED`.
   - **Quiz Scoring:** Đạt `>= 80%` trả `passed: true` và mở khóa `HeritageBadge`; `< 80%` trả `passed: false`, giữ đầy đủ `explanation` từng câu và cho phép làm lại.
4. Lệnh kiểm chứng tự động chuẩn trên 2 repo code:
   - `Apex-Backend`: `npm run typecheck && npm run build && npm test` (Vitest + Supertest tại `tests/`).
   - `Apex-Frontend`: `npm run typecheck` (kiểm tra `@apex/shared`, `@apex/web-admin`, `@apex/mobile`).

## QA-2: Test Execution Report & Defect Analysis (Tuần 5 – Gate 5)
1. Chuẩn hóa mọi lỗi phát hiện vào **Defect Log**:
   - `Bug ID` | `Repo (Frontend/Backend)` | `Severity (Critical / Major / Minor)` | `Priority` | `Environment` | `Steps to Reproduce` | `Actual Result` | `Expected Result`
2. Đề xuất **2 giả thuyết nguyên nhân kỹ thuật khả dĩ nhất** để Developer khoanh vùng lỗi nhanh.

## QA-3: Regression Testing Checklist (Tuần 5 – Gate 5)
1. Xác định vùng ảnh hưởng (blast radius) trên cả 3 repo (`Apex-Frontend`, `Apex-Backend`, `Apex-document`).
2. Xuất **Regression Checklist** ưu tiên theo luồng cốt lõi:
   - Mobile App: Bản đồ -> Chi tiết làng nghề -> Chân dung nghệ nhân -> Bộ thẻ học & Quiz (>= 80% mở khóa Huy hiệu) -> Đóng góp tư liệu.
   - Web Admin CMS: Đăng nhập Admin -> CRUD Làng nghề -> Preview & Publish Nghệ nhân (chặn khi thiếu consent) -> Kiểm duyệt Đóng góp.
   - Backend API: Health -> Auth JWT -> Public filtering -> Admin RBAC & Guardrails.
