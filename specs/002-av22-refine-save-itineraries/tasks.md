# Tasks: AV-22 — Follow-up Itinerary Refinement & Save/Manage Itineraries

**Input**: Design documents from `/specs/002-av22-refine-save-itineraries/`  
**Prerequisites**: `plan.md`, `spec.md`, completed `AV-21` branches  
**Status**: Completed — `Apex-Frontend` merged into `develop` (PR #33 `093d981`, v2 PR #39 `80e7e8b`); `Apex-Backend` branch `feat/api-save-itineraries` (`871161c`) not merged directly (v2 merged via PR #30 `fd795e1` on `develop`)

## Phase 1: User Story 1 — Follow-up Itinerary Refinement (P1)

- [x] T001 [P] [US1] Add `ChatHistoryItemDto` and optional `history` field to `Apex-Backend/src/modules/ai-trip-planner/dto/send-chat-message.dto.ts`
- [x] T002 [US1] Add `historyText` and schedule-update prompt instructions to `Apex-Backend/src/modules/ai-trip-planner/services/ai-trip-planner.service.ts`
- [x] T003 [P] [US1] Add `history` to `SendAiChatPayload` in `Apex-Frontend/apps/mobile/src/services/api/aiPlanner.service.ts`
- [x] T004 [US1] Add `history` state, `handleRefine`, 3 quick refinement chips, and bottom composer bar to `Apex-Frontend/apps/mobile/app/(public)/ai-planner.tsx`

## Phase 2: User Story 2 & 3 — Save, Manage & Enforce Ownership (P1)

- [x] T005 [P] [US2] Add `CreateItineraryDto` in `Apex-Backend/src/modules/itineraries/dto/create-itinerary.dto.ts`
- [x] T006 [US2] Implement `findByUser`, `findOwnedById`, `createForUser`, and `softDeleteForUser` scoped by `userId` in `Apex-Backend/src/modules/itineraries/repositories/itineraries.repository.ts`
- [x] T007 [US3] Enforce `404` on missing/unowned/non-UUID IDs in `Apex-Backend/src/modules/itineraries/services/itineraries.service.ts`
- [x] T008 [US2] Wire JWT-protected `GET /me`, `GET /:id`, `POST /`, and `DELETE /:id` in `Apex-Backend/src/modules/itineraries/controllers/itineraries.controller.ts`
- [x] T009 [P] [US2] Create `ItineraryService` client in `Apex-Frontend/apps/mobile/src/services/api/itinerary.service.ts` and export from `api/index.ts`
- [x] T010 [US2] Wire **Lưu lịch trình** button with `requireAuth` and duplicate-save guard in `Apex-Frontend/apps/mobile/app/(public)/ai-planner.tsx`
- [x] T011 [US2] Build `Lịch trình của tôi` screen (4 UI states, expandable timeline, delete confirmation modal) in `Apex-Frontend/apps/mobile/app/(explorer)/profile/itineraries.tsx`

## Phase 3: Verification & Git Delivery

- [x] T012 [P] [US3] Write ownership unit tests (4 cases) in `Apex-Backend/src/modules/itineraries/services/itineraries.service.spec.ts`
- [x] T013 [US3] Verify Backend Prettier, ESLint, `typecheck`, Jest (`11/11` suites, `81/81` tests) and Mobile ESLint + `typecheck:mobile`
- [x] T014 [US3] Commit and push `feat/api-save-itineraries` (`871161c`) and `feat/mobile-save-itineraries` (`726d82d`) without merging
