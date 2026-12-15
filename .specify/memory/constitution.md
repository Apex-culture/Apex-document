# Apex – Làng nghề Việt Nam Project Constitution

> **Slogan:** Làng nghề Việt Nam – Kết nối quá khứ, lan tỏa giá trị truyền thống  
> **Core Values:** Lưu giữ (Preserve) – Lan tỏa (Spread) – Kết nối (Connect)

## I. Architectural Boundaries (3-Repository Clean Separation)

1. **`Apex-document`** — Single Source of Truth for Product Discovery (RFP, Personas, CJM, PRD), AI Skills Kit (`.agents/skills/`), and Spec-Kit Specifications (`.specify/` & `specs/`). Never place runnable frontend or backend code here.
2. **`Apex-Frontend`** — npm Workspaces Monorepo:
   - `packages/shared` (`@apex/shared`): Domain Types, Design Tokens (*Concept 01 – Imperial Jade & Gold*), `publishGuard`, `quizScoring`, `vietnameseSearch`.
   - `apps/mobile` (`@apex/mobile`): React Native + Expo Router for Youth (18–30), Educators, and Community Contributors.
   - `apps/web-admin` (`@apex/web-admin`): Next.js App Router + Tailwind CSS for Editorial Admins (Assisted CMS).
3. **`Apex-Backend`** — Standalone RESTful API:
   - Express + TypeScript (`strict: true`) + Prisma ORM + PostgreSQL 16 + Zod + JWT RBAC (`explorer`, `contributor`, `admin`) + Vitest + Supertest.

## II. Non-Negotiable Ethical & Product Guardrails

1. **100% Non-Commercial Positioning (MVP):** Artisans are cultural heritage custodians, never e-commerce vendors. Cart, checkout, retail pricing, coupons, and payment gateways are strictly prohibited.
2. **Informed Consent & Attribution (`publishGuard`):** Every `Artisan`, `CraftStep`, and `ContributionSubmission` record requires `attribution_name`, `village_id`, and `consent_verified`. Public APIs only return `status = 'PUBLISHED'` and `consent_verified = true`. Admin publish/approval endpoints MUST reject non-compliant records with HTTP `422 ETHICAL_GUARDRAIL_BLOCKED`.
3. **Open Youth Discovery:** Public exploration (Map, Village Detail, Artisan Portrait, Library, Glossary, Learning Packs, Quiz) MUST work without login.
4. **4-State UI Completeness:** Every screen in `apps/mobile` and `apps/web-admin` MUST handle `Loading`, `Loaded`, `Empty`, and `Error` states.

## III. Engineering & Verification Standards

1. **Spec-Driven First:** New features MUST go through `/speckit-specify` -> `/speckit-plan` -> `/speckit-tasks` -> `/speckit-implement` before touching code.
2. **Contract Synchronization:** Any new field or endpoint MUST stay synchronized across `Apex-Backend/prisma/schema.prisma`, `Apex-Backend/src/modules/*`, `Apex-Backend/README.md`, and `Apex-Frontend/packages/shared/src/types/`.
3. **Mandatory Verification Gates:**
   - `Apex-Frontend`: `npm run typecheck` must exit 0 across all 3 workspaces.
   - `Apex-Backend`: `npm run typecheck && npm run build && npm test` must exit 0 with all unit and integration tests passing.
4. **Security & Privacy:** All `/api/v1/admin/*` routes require JWT + `admin` role. All request bodies are validated with Zod. Comply with Vietnam Decree 13/2023/ND-CP.
