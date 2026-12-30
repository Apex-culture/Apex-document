# Feature Specification: AV-21 — AI Itinerary Planner (Form & Initial Generation)

**Feature Branch**: `feat/api-ai-itinerary-chat` / `feat/mobile-ai-itinerary-chat`  
**Created**: 2026-12-30  
**Status**: Implemented (Committed locally, pushed to origin, unmerged)  
**Source PRD**: [`PRD-AV5-001`](../../Business%20Documents/04%20Epics%20-%20PRD/AI%20Trip%20Planner%20PRDs/PRD-AV5-001%20-%20AI%20Itinerary%20Chat.md)  
**Input**: User selects craft village destination, duration, estimated budget, and experience interests to generate a realistic, DB-grounded Morning/Noon/Afternoon itinerary (initial generation only; no follow-up editing or saving).

## User Scenarios & Testing

### User Story 1 - Open AI Planner & Choose Preferences (Priority: P1)

As a traveler viewing a craft village detail page (`AV-14`) or opening the AI Trip Planner directly, I want to pick my target village, trip duration, estimated budget, and experience interests (with both quick chips and custom text inputs) so that I can generate a tailored itinerary without writing complex prompts.

**Why this priority**: Core entry point and MVP experience for `AV-21`.

**Independent Test**: Navigate to `/ai-planner` directly or from `/villages/[slug]`, select preferences or type custom values, and tap **Lên lịch trình với AI**.

**Acceptance Scenarios**:

1. **Given** a user opens `/ai-planner` from a craft village detail page, **When** the form renders, **Then** the destination field is prefilled with that village's ID, name, slug, and hero image.
2. **Given** a user fills duration, budget, and experience interests (chips or custom text inputs), **When** tapping **Lên lịch trình với AI**, **Then** the screen transitions to the result view showing a loading state and calls `POST /api/v1/ai-trip-planner/chat`.

---

### User Story 2 - Receive DB-Grounded Itinerary (Priority: P1)

As a user, I want the AI to generate a Morning/Noon/Afternoon itinerary grounded strictly in active craft villages from PostgreSQL so that addresses, opening hours, experiences, and reference costs are accurate and non-commercial.

**Why this priority**: Prevents hallucinated heritage data and fulfills the ethical/product guardrails.

**Independent Test**: Send `POST /api/v1/ai-trip-planner/chat` with `content` and optional `villageId`; verify HTTP `200`, `itinerary` with 3 time slots (`morning`, `noon`, `afternoon`), and `villages` matching DB rows.

**Acceptance Scenarios**:

1. **Given** an active village exists in PostgreSQL, **When** the user submits a valid preference prompt, **Then** the backend returns `matched: true`, `reply`, `itinerary` (3 slots), and `villages` containing real DB attributes (`slug`, `address`, `openingHours`, `estimatedCost`).
2. **Given** `GEMINI_API_KEY` is missing, rate-limited, or times out, **When** calling the endpoint, **Then** the backend falls back cleanly to a DB-grounded mock generator (`mode: 'mock'`) without failing the request.

---

### User Story 3 - Navigate to Village Links & Handle Unknown Villages (Priority: P2)

As a user, I want direct links from each itinerary slot to the corresponding craft village detail page, and a polite fallback with real suggestions when I ask about a village that does not exist in the database.

**Why this priority**: Closes the discovery loop and prevents dead-end errors.

**Independent Test**: Query a missing village name (e.g., `"Làng gốm Bầu Trúc"`); verify `matched: false`, empty `itinerary`, and 2–4 `suggestedVillages` from the DB.

**Acceptance Scenarios**:

1. **Given** an itinerary slot includes `villageSlug`, **When** the user taps **Xem làng nghề →**, **Then** the app navigates to `/villages/[slug]`.
2. **Given** the prompt asks for a village missing from the DB, **When** the backend searches active villages, **Then** it replies politely with `suggestedVillages` from PostgreSQL.

---

### Edge Cases

- Empty/whitespace-only or >500-character `content` is rejected with HTTP `400` validation error.
- Prompt explicitly names a village/region different from preloaded `villageId`: explicit prompt match takes priority.
- Budget parser regex avoids false positives on time strings (e.g., `"11h30 đến"` must not parse `"30 đ"`).
- Empty active `craft_villages` table returns `matched: false` with a friendly message and no crash.
- Network/server failure on mobile renders an error card with a **Thử lại** button.

## Requirements

### Functional Requirements

- **FR-001**: System MUST provide a 2-step mobile UI (`form` → `result`) in `apps/mobile/app/(public)/ai-planner.tsx`.
- **FR-002**: Form MUST support selecting destination village, duration (chips + custom input), estimated budget (chips + custom input), and experience interests (multi-select chips + custom input).
- **FR-003**: System MUST expose `POST /api/v1/ai-trip-planner/chat` (`@Public()`, rate-limited 15 req/min) accepting `{ content, villageId?, sessionId? }` **only** (no follow-up `history` field in `AV-21`).
- **FR-004**: Backend MUST ground AI prompts and mock fallbacks exclusively in active `craft_villages` records from PostgreSQL.
- **FR-005**: Result view MUST display summary stats, vertical timeline with `Xem làng nghề →` links, reference cost bar, and actions (**Xem bản đồ**, **Tạo lại**, **Chia sẻ**).
- **FR-006**: Result view in `AV-21` MUST NOT include follow-up refinement chat/chips or itinerary saving (strictly scoped to `AV-22`).
- **FR-007**: Content MUST remain 100% non-commercial (informational costs only; no cart, booking, or checkout).

### Key Entities

- **CraftVillage** (read-only context from DB): `id`, `slug`, `name`, `province`, `region`, `address`, `openingHours`, `visitDurationMinutes`, `estimatedCost`, `experiences`.
- **ItinerarySlot** (response value object): `period`, `label`, `timeRange`, `activity`, `villageSlug?`.

## Success Criteria

- **SC-001**: Users can go from tapping **Lên lịch trình với AI** on a village detail page to viewing a 3-slot itinerary in under 30 seconds.
- **SC-002**: Zero fabricated village names, addresses, or opening hours appear in mock or Gemini outputs.
- **SC-003**: Missing-village prompts return HTTP `200` with `matched: false` and 2–4 real suggestions from the DB.
- **SC-004**: Backend unit tests and mobile lint/typecheck pass with 0 errors.

## Assumptions

- Guest users can generate itineraries without logging in (`@Public()` endpoint with throttling).
- Follow-up itinerary edits and saving to profile are strictly deferred to `AV-22`.
