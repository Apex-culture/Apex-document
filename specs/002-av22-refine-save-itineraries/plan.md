# Implementation Plan: AV-22 — Follow-up Itinerary Refinement & Save/Manage Itineraries

**Branch**: `feat/api-save-itineraries` / `feat/mobile-save-itineraries` | **Date**: 2026-12-30 | **Spec**: [spec.md](./spec.md)

## Summary

Extend `AV-21` with multi-turn follow-up itinerary refinements (`history` passed to Gemini prompt) and full JWT-protected CRUD for saving, listing, expanding, and soft-deleting itineraries scoped strictly to the owning user.

## Technical Context

**Language/Version**: TypeScript 5.x (strict), Node.js  
**Primary Dependencies**: NestJS + Prisma + JWT Auth (Backend), React Native + Expo Router + `MobileStoreContext.requireAuth` (Frontend)  
**Storage**: PostgreSQL (`itineraries` table with soft delete)  
**Testing**: Jest (Backend: `itineraries.service.spec.ts` + full suite), ESLint + `tsc --noEmit`  
**Target Platform**: REST API (port `4000`), Expo Mobile & Web (port `8081`)  
**Project Type**: Mobile + API extending `AV-21`  
**Performance Goals**: Only last 4 messages forwarded in `history` to keep token usage and latency low  
**Constraints**: JWT required on all `/itineraries` routes; ownership enforced at repository layer (`userId` from JWT); no duplicate save submissions  
**Scale/Scope**: Sprint 2 follow-up feature extending `ai-trip-planner` + `itineraries` modules and adding `/profile/itineraries`

## Constitution Check

- **3-Repo Clean Separation**: Specs in `Apex-document`, API in `Apex-Backend`, UI in `Apex-Frontend`. PASS.
- **Security & Privacy**: JWT required; `userId` sourced exclusively from `@CurrentUser()`; Decree 13/2023/ND-CP ownership enforced. PASS.
- **4-State UI Completeness**: `Loading`, `Loaded`, `Empty`, `Error` on `/profile/itineraries`. PASS.
- **Verification Gates**: Backend `11/11` suites (`81/81` tests), ESLint, `typecheck` PASS; Mobile ESLint & `typecheck:mobile` PASS.

## Project Structure

### Documentation (this feature)

```text
specs/002-av22-refine-save-itineraries/
├── spec.md
├── plan.md
└── tasks.md
```

### Source Code (across repos)

```text
Apex-Backend/src/modules/
├── ai-trip-planner/
│   ├── dto/send-chat-message.dto.ts
│   └── services/ai-trip-planner.service.ts
└── itineraries/
    ├── controllers/itineraries.controller.ts
    ├── dto/create-itinerary.dto.ts
    ├── repositories/itineraries.repository.ts
    └── services/
        ├── itineraries.service.ts
        └── itineraries.service.spec.ts

Apex-Frontend/apps/mobile/
├── app/
│   ├── (public)/ai-planner.tsx
│   └── (explorer)/profile/itineraries.tsx
└── src/services/api/
    ├── aiPlanner.service.ts
    ├── itinerary.service.ts
    └── index.ts
```

**Structure Decision**: Reuses existing `itineraries` module and Prisma table with strict ownership scoping; branches cleanly from `AV-21` so both features can be reviewed independently.
