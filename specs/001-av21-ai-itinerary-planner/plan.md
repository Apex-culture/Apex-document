# Implementation Plan: AV-21 — AI Itinerary Planner (Form & Initial Generation)

**Branch**: `feat/api-ai-itinerary-chat` / `feat/mobile-ai-itinerary-chat` | **Date**: 2026-12-30 | **Spec**: [spec.md](./spec.md)

## Summary

Implement a DB-grounded AI itinerary generator with a 2-step form-to-result mobile flow. Users configure destination, duration, budget, and experience interests; the backend matches active craft villages in PostgreSQL and calls Gemini (`gemini-flash-lite-latest`) with automatic 1-retry on HTTP `503` and deterministic DB-grounded mock fallback.

## Technical Context

**Language/Version**: TypeScript 5.x (strict), Node.js  
**Primary Dependencies**: NestJS + Prisma (Backend), React Native + Expo Router + `@apex/shared` (Frontend)  
**Storage**: PostgreSQL (read-only query on `craft_villages` & `village_experiences`)  
**Testing**: Jest (Backend unit tests), ESLint + `tsc --noEmit` (Backend & Mobile)  
**Target Platform**: REST API (port `4000`), Expo Mobile & Web (port `8081`)  
**Project Type**: Mobile + API across 3-repo architecture  
**Performance Goals**: Immediate loading indicator (<100ms); AI request timeout `15s` with graceful fallback  
**Constraints**: Prompt max length `500` chars; throttle `15 req / 60s`; 100% non-commercial; no `history`/refinement/save in `AV-21`  
**Scale/Scope**: Sprint 2 MVP feature covering 1 endpoint and 1 mobile route

## Constitution Check

- **3-Repo Clean Separation**: Docs/specs in `Apex-document`, API in `Apex-Backend`, UI in `Apex-Frontend`. PASS.
- **100% Non-Commercial**: Reference costs only; no cart/checkout/booking. PASS.
- **Open Youth Discovery**: `POST /api/v1/ai-trip-planner/chat` is `@Public()` so guests can explore freely. PASS.
- **4-State UI Completeness**: `Loading`, `Loaded`, `Empty` (no match suggestions), `Error` (retry button). PASS.
- **Verification Gates**: Backend Jest + ESLint + `typecheck` PASS; Mobile ESLint + `typecheck:mobile` PASS.

## Project Structure

### Documentation (this feature)

```text
specs/001-av21-ai-itinerary-planner/
├── spec.md
├── plan.md
└── tasks.md
```

### Source Code (across repos)

```text
Apex-Backend/
├── .env.example
└── src/
    ├── config/configuration.ts
    └── modules/ai-trip-planner/
        ├── controllers/ai-trip-planner.controller.ts
        ├── dto/send-chat-message.dto.ts
        ├── repositories/ai-trip-planner.repository.ts
        └── services/
            ├── ai-trip-planner.service.ts
            └── ai-trip-planner.service.spec.ts

Apex-Frontend/
└── apps/mobile/
    ├── app/(public)/
    │   ├── ai-planner.tsx
    │   └── villages/[slug]/index.tsx
    └── src/services/api/
        ├── aiPlanner.service.ts
        └── index.ts
```

**Structure Decision**: Kept inside existing NestJS feature module (`ai-trip-planner`) and Expo Router `(public)` route group without introducing new packages or database migrations.
