# Feature Specification: AV-22 — Follow-up Itinerary Refinement & Save/Manage Itineraries

**Feature Branch**: `feat/api-save-itineraries` / `feat/mobile-save-itineraries` (branched off `AV-21`)  
**Created**: 2026-12-30  
**Status**: Implemented (Committed & pushed to origin, unmerged)  
**Source PRD**: [`PRD-AV5-002`](../../Business%20Documents/04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-002%20-%20Follow-up%20Chat%20and%20Save%20Itinerary.md)  
**Input**: Users refine an AI-generated itinerary using follow-up prompts with recent conversation history, save favorite itineraries to their profile, and view/delete only their own saved itineraries.

## User Scenarios & Testing

### User Story 1 - Follow-up Itinerary Refinement (Priority: P1)

As a user viewing a generated itinerary, I want to adjust it using quick refinement chips (`Giảm chi phí`, `Thêm hoạt động`, `Đổi thời gian`) or a bottom text composer so that the AI updates the schedule consistently using my recent context.

**Why this priority**: Initial AI output rarely fits every traveler's exact timing or budget.

**Independent Test**: Generate an itinerary, tap a quick refinement chip or submit a follow-up prompt (e.g., `"Đổi sang đi buổi chiều từ 13:30 đến 17:00"`), and verify `history` is sent to `POST /api/v1/ai-trip-planner/chat`.

**Acceptance Scenarios**:

1. **Given** an itinerary is displayed, **When** the user submits a refinement request, **Then** the mobile app sends the last 4 messages in `history` along with `content` and updates the displayed itinerary.
2. **Given** the user asks for hours outside a village's DB opening hours, **When** Gemini generates the update, **Then** the reply politely notes the DB opening hours constraint.

---

### User Story 2 - Save & Manage My Itineraries (Priority: P1)

As an authenticated user, I want to save an itinerary from the AI result screen and manage (`list`, `expand`, `delete`) saved itineraries inside **Lịch trình của tôi** in my profile.

**Why this priority**: Allows travelers to reuse their plans in real-world trips.

**Independent Test**: Log in, tap **Lưu lịch trình** on a generated result, navigate to `/profile/itineraries`, confirm the item appears, expand its timeline, and delete it via confirmation modal.

**Acceptance Scenarios**:

1. **Given** a guest taps **Lưu lịch trình**, **When** `requireAuth` checks login status, **Then** the user is prompted to log in before saving.
2. **Given** an authenticated user taps **Lưu lịch trình**, **When** `POST /api/v1/itineraries` succeeds, **Then** the button updates to **Đã lưu ✓** and prevents duplicate submissions while saving.
3. **Given** an authenticated user opens `/profile/itineraries`, **When** tapping delete and confirming, **Then** `DELETE /api/v1/itineraries/:id` soft-deletes the record and removes it from the list.

---

### User Story 3 - Enforce Strict User Ownership (Priority: P1)

As the system, I must ensure every itinerary query, read, and delete is strictly scoped to the authenticated user's JWT `sub` so no user can view or delete another user's saved itineraries.

**Why this priority**: Security and privacy requirement (Decree 13/2023/ND-CP).

**Independent Test**: Request `GET /api/v1/itineraries/:id` or `DELETE /api/v1/itineraries/:id` for a record owned by another user or a non-UUID ID; verify HTTP `404`.

**Acceptance Scenarios**:

1. **Given** an unauthenticated request to `/api/v1/itineraries/*`, **When** the JWT guard runs, **Then** it rejects with HTTP `401`.
2. **Given** User A requests User B's itinerary ID, **When** `ItinerariesRepository.findOwnedById(id, userId)` runs, **Then** it returns `null` and the service throws `404 NotFoundException`.

---

### Edge Cases

- Double-clicking **Lưu lịch trình** is disabled while `isSaving` is `true`; tapping after save navigates to `/profile/itineraries`.
- Invalid (non-UUID) itinerary IDs return `404` instead of crashing Prisma with `500`.
- All 4 UI states (`Loading`, `Loaded`, `Empty`, `Error`) are handled on `/profile/itineraries`.

## Requirements

### Functional Requirements

- **FR-001**: `SendChatMessageDto` in `AV-22` MUST accept optional `history?: ChatHistoryItemDto[]` (`role: 'user' | 'assistant'`, `content`).
- **FR-002**: `ai-planner.tsx` MUST provide quick refinement chips, bottom composer, `history` state (last 4 messages), and **Lưu lịch trình** button wired to `ItineraryService.save` with `requireAuth`.
- **FR-003**: Backend MUST expose JWT-protected endpoints: `GET /api/v1/itineraries/me`, `GET /api/v1/itineraries/:id`, `POST /api/v1/itineraries`, and `DELETE /api/v1/itineraries/:id`.
- **FR-004**: Repository queries MUST filter strictly by `userId` derived from JWT (never trusting client-supplied `userId`).
- **FR-005**: Profile screen `/profile/itineraries` MUST support listing, expanding slot timelines, and soft-deleting with a confirmation modal.

### Key Entities

- **Itinerary** (existing Prisma model): `id`, `userId`, `title`, `description`, `region`, `durationDays`, `estimatedBudget`, `scheduleData` (JSON), `deletedAt`, `createdAt`.
- **ChatHistoryItemDto**: `role` (`'user' | 'assistant'`), `content` (max 1500 chars).

## Success Criteria

- **SC-001**: Refinement requests include up to 4 recent messages and update the itinerary card without losing context.
- **SC-002**: Authenticated users can save, view, expand, and delete itineraries end-to-end with zero duplicate saves.
- **SC-003**: Cross-user access attempts return `404`, and unauthenticated access returns `401`.
- **SC-004**: Backend Jest suite (`11/11` suites, `81/81` tests) and Mobile ESLint/typecheck pass with 0 errors.

## Assumptions

- Built on top of `AV-21` branches (`feat/api-ai-itinerary-chat` and `feat/mobile-ai-itinerary-chat`).
- Uses existing Prisma `itineraries` table (`softDeleteForUser`) rather than introducing unrequested schema migrations.
