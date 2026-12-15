# Apex AI Skills Kit & Fullstack Spec-Kit — Dự án Làng nghề Việt Nam

> *Làng nghề Việt Nam – Kết nối quá khứ, lan tỏa giá trị truyền thống*  
> Bộ kỹ năng AI (`.agents/skills/`) và khung phát triển theo đặc tả **GitHub Spec Kit (`.specify/`)** chuẩn hóa cho **Google Antigravity** theo đúng kiến trúc 3-repository hiện tại của nhóm **Apex**.

---

## 1. Kiến trúc 3 Repository của Apex

| Repository | Vai trò | Tech Stack |
| :--- | :--- | :--- |
| **`Apex-document`** | Tài liệu Discovery (RFP, Persona, CJM), AI Skills Kit (`.agents/skills/`) và Spec-Kit (`.specify/`) | Markdown, GitHub Spec Kit (`specify-cli`) |
| **`Apex-Frontend`** | Monorepo giao diện người dùng & quản trị (`apps/mobile`, `apps/web-admin`, `packages/shared`) | Expo / React Native, Next.js App Router, Tailwind CSS, TypeScript |
| **`Apex-Backend`** | RESTful API độc lập, bảo mật RBAC & đạo đức số hóa (`publishGuard`) | Express, TypeScript, Prisma ORM, PostgreSQL, Zod, JWT, Vitest, Supertest |

---

## 2. Danh mục AI Skills Kit trong `.agents/skills/`

### A. Nhóm Kỹ năng Nghiệp vụ & Quy trình Apex (7 skills)
- **`craft-heritage-guardrails`**: Quy tắc bất biến — 100% phi thương mại, bắt buộc `attribution_name`, `village_id`, `consent_verified` (chặn HTTP `422 ETHICAL_GUARDRAIL_BLOCKED`).
- **`apex-fullstack-speckit`**: Cầu nối Fullstack Spec-Driven Development xuyên suốt `Apex-document` -> `Apex-Backend` -> `Apex-Frontend`.
- **`apex-po-workflow`**: Product Owner (PO-1 đến PO-4 — Opportunity Discovery, MoSCoW, Value Assessment).
- **`apex-ba-workflow`**: Business Analyst (BA-1 đến BA-4 — 5 Whys, Personas, CJM, PRD, User Stories -> Spec-Kit Handoff).
- **`apex-design-workflow`**: Product Designer UI/UX (*Concept 01 – Imperial Jade & Gold*, `Playfair Display` + `Inter`, 4 trạng thái UI cho Mobile & Web Admin).
- **`apex-dev-workflow`**: Full-stack Developer (DEV-1 đến DEV-6 — 3-repo Architecture, Prisma 11 bảng, Express/Zod/JWT, Expo + Next.js, Security Audit).
- **`apex-qa-workflow`**: QA Engineer (QA-1 đến QA-3 — Test Cases tiếng Việt, Vitest + Supertest, RBAC & Guardrail testing, Regression Checklist).

### B. Nhóm Kỹ năng GitHub Spec-Kit chính thức cho Antigravity (9 skills)
Đã cài đặt tự động qua `specify init --here --integration agy --script ps`:
- Core Workflow: `speckit-constitution`, `speckit-specify`, `speckit-plan`, `speckit-tasks`, `speckit-implement`, `speckit-converge`
- Quality Enhancement: `speckit-clarify`, `speckit-checklist`, `speckit-analyze`

---

## 3. Kế hoạch giới thiệu & áp dụng Fullstack Spec-Kit cho đội ngũ Apex

### Spec-Kit là gì?
**GitHub Spec Kit (`specify-cli`)** là bộ công cụ **Spec-Driven Development (SDD)** giúp biến tài liệu đặc tả (`spec.md`, `plan.md`, `tasks.md`) thành hợp đồng thực thi trực tiếp cho AI Agent (Google Antigravity). Thay vì prompt rời rạc dễ lệch giữa Frontend và Backend, mọi tính năng đều đi qua:

```mermaid
flowchart LR
    C["1. /speckit-constitution<br/>Hiến pháp & Guardrails"] --> S["2. /speckit-specify<br/>Đặc tả User Story & AC"]
    S --> CL["3. /speckit-clarify<br/>Chốt điểm mơ hồ"]
    CL --> P["4. /speckit-plan<br/>Prisma ERD + API + UI 4 trạng thái"]
    P --> T["5. /speckit-tasks<br/>Phân rã BE -> Shared -> FE -> QA"]
    T --> I["6. /speckit-implement<br/>Code & Verify tự động"]
```

### Lộ trình áp dụng 4 bước cho team
1. **Cài đặt CLI trên máy thành viên (chỉ làm 1 lần):**
   ```powershell
   uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
   specify version
   specify check
   ```
2. **Pull `Apex-document`:** Toàn bộ cấu hình `.specify/` (gồm Hiến pháp `.specify/memory/constitution.md`) và 16 skills trong `.agents/skills/` đã sẵn sàng ngay khi mở workspace trên Antigravity.
3. **Thí điểm tính năng đầu tiên bằng Spec-Kit:** Dùng `/speckit-specify` để đặc tả bài toán *"Tích hợp API thật từ `Apex-Backend` vào `MobileStoreContext` và `AdminStoreContext` của `Apex-Frontend`"* -> `/speckit-plan` -> `/speckit-tasks` -> `/speckit-implement`.
4. **Chuẩn hóa Review Gate:** Mọi PR mới trên `Apex-Backend` và `Apex-Frontend` phải đính kèm link `spec.md`, pass `npm run typecheck` (Frontend) và `npm test` (Backend).
