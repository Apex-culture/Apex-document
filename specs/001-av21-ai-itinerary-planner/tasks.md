# Tasks: AV-21 — AI Itinerary Planner (Form & Initial Generation)

**Input**: Design documents from `/specs/001-av21-ai-itinerary-planner/`  
**Prerequisites**: `plan.md`, `spec.md`  
**Status**: Completed & merged into `develop` (`Apex-Backend`: PR #22 `cdca459`; `Apex-Frontend`: `b8a3ed6` / PR #39 `80e7e8b`)

## Phase 1: Setup & Configuration

- [x] T001 Configure `ai.geminiApiKey`, `ai.geminiModel` (`gemini-flash-lite-latest`), and `ai.timeoutMs` (`15000`) in `Apex-Backend/src/config/configuration.ts` and `Apex-Backend/.env.example`
- [x] T002 Create `apps/mobile/.env` (gitignored) pointing `EXPO_PUBLIC_API_URL` to port `4000`

## Phase 2: User Story 1 & 2 — Generate DB-Grounded Itinerary (P1)

- [x] T003 [P] [US2] Implement `findActiveVillagesForChat()` in `Apex-Backend/src/modules/ai-trip-planner/repositories/ai-trip-planner.repository.ts`
- [x] T004 [P] [US2] Define `SendChatMessageDto` (`content`, `villageId?`, `sessionId?` — without `history`) in `Apex-Backend/src/modules/ai-trip-planner/dto/send-chat-message.dto.ts`
- [x] T005 [US2] Implement village/region/duration/budget detection, Gemini `generateContent` call with 1 retry on HTTP `503`, and DB-grounded mock fallback in `Apex-Backend/src/modules/ai-trip-planner/services/ai-trip-planner.service.ts`
- [x] T006 [US2] Expose `@Public()` `POST /api/v1/ai-trip-planner/chat` with rate limit (`15/60s`) in `Apex-Backend/src/modules/ai-trip-planner/controllers/ai-trip-planner.controller.ts`
- [x] T007 [P] [US1] Create `AiPlannerService` API client in `Apex-Frontend/apps/mobile/src/services/api/aiPlanner.service.ts` and export from `api/index.ts`
- [x] T008 [US1] Build 2-step `form` → `result` screen (quick chips + custom inputs, timeline card, **Xem bản đồ**, **Tạo lại**, **Chia sẻ**) in `Apex-Frontend/apps/mobile/app/(public)/ai-planner.tsx`
- [x] T009 [US1] Wire **Lên lịch trình AI** button on `Apex-Frontend/apps/mobile/app/(public)/villages/[slug]/index.tsx` to pass village params to `/ai-planner`

## Phase 3: User Story 3 — Links, Missing Villages & Verification (P2)

- [x] T010 [US3] Render `Xem làng nghề →` links on timeline slots and polite suggestions for missing villages
- [x] T011 [P] [US3] Write unit tests (4 cases) in `Apex-Backend/src/modules/ai-trip-planner/services/ai-trip-planner.service.spec.ts`
- [x] T012 [US3] Verify Prettier, ESLint, `typecheck`, and Jest pass with 0 errors
- [x] T013 [US3] Commit and push `feat/api-ai-itinerary-chat` (`ca29ab3`) and `feat/mobile-ai-itinerary-chat` (`b8a3ed6`) without merging
