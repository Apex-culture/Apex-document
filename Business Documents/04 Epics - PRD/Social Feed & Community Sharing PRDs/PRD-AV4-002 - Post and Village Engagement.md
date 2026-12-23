# PRD-AV4-002 — Post and Village Engagement (Like, Bookmark & Share)

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV4-002` |
| **Epic** | `AV-4` — Social Feed & Community Sharing |
| **Requirement / Jira** | `REQ_12` / `AV-19` — *"Là 1 người dùng, tôi muốn thả tim, lưu lại các bài viết/làng nghề yêu thích để xem sau và chia sẻ liên kết cho bạn bè cùng đi trải nghiệm."* |
| **Priority / Sprint** | **Should** — Sprint 1 |
| **Owner** | NT |
| **Status** | Ready for Development |
| **Version** | v2.0 (2026-12-23 — Updated to 20-REQ / 3-Role Target User Scope) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

Users exploring **Apex Culture (Mạng xã hội Làng nghề Truyền thống & AI Trip Planner)** browse travel stories on the Social Feed (`REQ_08`) and inspect craft village profiles on the Interactive Map & Detail pages (`REQ_06`, `REQ_07`). To turn passive browsing into active trip preparation and community growth, users need 3 seamless engagement actions:
1. **Thích (Like):** Express appreciation for helpful experience posts and artisan stories, surfacing high-quality content (`REQ_08` supports sorting by most popular/featured).
2. **Lưu (Bookmark):** Save favorite **Posts** and **Craft Villages (`craft_villages`)** into the **`'Đã lưu'`** (*Saved*) tab of their Personal Profile (`REQ_03`) for trip planning alongside AI Trip Planner itineraries (`REQ_14`–`REQ_15`).
3. **Chia sẻ (Share):** Copy clean public links with a single click (`'Đã sao chép liên kết'` / `"Link copied"` toast) to invite friends to visit traditional craft villages together.

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_12` / `AV-19`)
- **Post Action Bar (Social Feed Card `REQ_08` & Post Detail Page):** Always renders 3 action buttons: **Thích (Like)**, **Lưu (Bookmark)**, and **Chia sẻ (Share)**.
- **Craft Village Detail Page (`REQ_07`):** Connects the **`'Lưu làng nghề'`** (*Save Village*) button and **Share** button to the exact same Bookmark & Share services.
- **Like Toggle (Posts):** Logged-in users (`Member`, `Artisan`, `Admin`) toggle Like on any `PUBLISHED` post; UI updates optimistically and PostgreSQL updates `post_likes` + `posts.likes_count` atomically.
- **Bookmark Toggle (Posts & Craft Villages):** Logged-in users toggle Bookmark on any `PUBLISHED` post or active `craft_village`; saved items appear immediately in the **`'Đã lưu'`** (*Saved*) tab of the user's Profile (`REQ_03`), organized into **`Bài viết`** (*Posts*) and **`Làng nghề`** (*Craft Villages*).
- **Share Link (Posts & Craft Villages):** Available to **both Guests and logged-in users**; copies the canonical public link to the device clipboard and displays the **`'Đã sao chép liên kết'`** (*"Link copied"*) toast notification.
- **Guest Login Guard:** Guests clicking **Like** or **Bookmark** are prompted to log in (`REQ_02`) with a `returnUrl` back to the current screen.

### 2.2. Out-of-Scope (Post-MVP / Future Iterations)
- Multiple reaction emojis (Love, Haha, Wow) — MVP uses single boolean Like (`Thích`).
- Custom bookmark folders / named collections.
- Viewing the list of individual users who liked a post.
- Liking Craft Villages directly (Craft Villages use **Bookmark `'Lưu làng nghề'`** and **Share**; **Like** applies to community Posts).

---

## 3. Target Users & Permissions Matrix

| Capability | Target Entity | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| View `likes_count` | `PUBLISHED` Post | ✅ | ✅ | ✅ | ✅ |
| Toggle **Thích (Like)** | `PUBLISHED` Post | ❌ *(Prompt to Log in)* | ✅ | ✅ | ✅ |
| Toggle **Lưu (Bookmark)** | `PUBLISHED` Post | ❌ *(Prompt to Log in)* | ✅ | ✅ | ✅ |
| Toggle **Lưu làng nghề (Bookmark)** | Active `craft_village` | ❌ *(Prompt to Log in)* | ✅ | ✅ | ✅ |
| View Profile **`'Đã lưu'`** Tab (`REQ_03`) | Own Saved Posts & Villages | ❌ *(Protected Profile)* | ✅ | ✅ | ✅ |
| Click **Chia sẻ (Share / Copy Link)** | `PUBLISHED` Post or `craft_village` | ✅ *(Open — no login needed)* | ✅ | ✅ | ✅ |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User views Post Card (REQ_08), Post Detail, or Craft Village Detail (REQ_07)"] --> B{"Which Action Button?"}

    B -- "Thích / Like (Post)" --> L1{"Is User Logged In?"}
    L1 -- "No (Guest)" --> AUTH["Show Login Prompt Modal<br/>('Đăng nhập để tiếp tục') -> Login (REQ_02) with returnUrl"]
    L1 -- "Yes" --> L2["Optimistic UI Flip<br/>Heart outline <-> filled & +/-1 likes_count"]
    L2 --> L3["POST /api/v1/posts/:postId/like"]
    L3 --> L4{"API Success?"}
    L4 -- "Yes" --> L5["Sync authoritative { is_liked, likes_count }<br/>across Feed & Post Detail"]
    L4 -- "No" --> L6["Rollback UI + Show Error Toast"]

    B -- "Lưu / Bookmark (Post or Craft Village)" --> M1{"Is User Logged In?"}
    M1 -- "No (Guest)" --> AUTH
    M1 -- "Yes" --> M2["Optimistic UI Flip<br/>Bookmark outline <-> filled"]
    M2 --> M3["POST /api/v1/bookmarks/toggle"]
    M3 --> M4{"API Success?"}
    M4 -- "Yes" --> M5["Sync Profile 'Đã lưu' tab (REQ_03)<br/>Show brief Saved/Removed toast"]
    M4 -- "No" --> M6["Rollback UI + Show Error Toast"]

    B -- "Chia sẻ / Share (Post or Craft Village)" --> S1["Build canonical public URL<br/>(Open for Guest & Logged-in)"]
    S1 --> S2["Copy URL to clipboard"]
    S2 --> S3{"Copy Succeeded?"}
    S3 -- "Yes" --> S4["Show 'Đã sao chép liên kết' ('Link copied') toast"]
    S3 -- "No (Permission Fallback)" --> S5["Show Copy Link Fallback Modal with selectable URL"]
```

---

## 5. Data Model Specification (PostgreSQL + Prisma)

> **Table Naming Alignment:** Directly aligns with `REQ_07`, `REQ_14`, `REQ_17` (`craft_villages`), `REQ_08`–`REQ_10` (`posts`), and `REQ_01`–`REQ_03` (`users`).

### 5.1. Prisma Models

```prisma
enum BookmarkTargetType {
  POST
  CRAFT_VILLAGE
}

model PostLike {
  id         String   @id @default(cuid())
  user_id    String
  post_id    String
  created_at DateTime @default(now())

  user User @relation(fields: [user_id], references: [id], onDelete: Cascade)
  post Post @relation(fields: [post_id], references: [id], onDelete: Cascade)

  @@unique([user_id, post_id])
  @@index([post_id])
  @@index([user_id])
  @@map("post_likes")
}

model Bookmark {
  id          String             @id @default(cuid())
  user_id     String
  target_type BookmarkTargetType
  post_id     String?
  village_id  String?
  created_at  DateTime           @default(now())

  user    User          @relation(fields: [user_id], references: [id], onDelete: Cascade)
  post    Post?         @relation(fields: [post_id], references: [id], onDelete: Cascade)
  village CraftVillage? @relation(fields: [village_id], references: [id], onDelete: Cascade)

  @@unique([user_id, post_id])
  @@unique([user_id, village_id])
  @@index([user_id, target_type, created_at(sort: Desc)])
  @@map("bookmarks")
}
```

### 5.2. Required Fields & Integrity Constraints
1. **On `posts` Table (`REQ_08`–`REQ_10`):** `likes_count Int @default(0)`, `status` (`DRAFT` | `PENDING` | `PUBLISHED` | `REJECTED` | `HIDDEN`).
2. **On `craft_villages` Table (`REQ_06`, `REQ_07`, `REQ_17`):** `status` (`PUBLISHED` / `HIDDEN` soft-deleted per `REQ_17` AC #4), `slug String @unique`, `name`, `region`, `province`, `craft_type`, `avatar_url`/`cover_image`, `opening_hours`, `estimated_cost`, `is_verified`.
3. **Mutually Exclusive Check Constraint on `bookmarks`:**
   - When `target_type = 'POST'`: `post_id IS NOT NULL AND village_id IS NULL`.
   - When `target_type = 'CRAFT_VILLAGE'`: `village_id IS NOT NULL AND post_id IS NULL`.
   - PostgreSQL treats `NULL` values as distinct in unique indexes, so `@@unique([user_id, post_id])` and `@@unique([user_id, village_id])` enforce strict uniqueness per target without collisions.

---

## 6. RESTful API Contract Summary (`/api/v1`)

| Method | Endpoint | Auth Middleware | Description | Success Status |
| :--- | :--- | :--- | :--- | :---: |
| `POST` | `/api/v1/posts/:postId/like` | `requireAuth` | Toggle Like on a `PUBLISHED` post (atomic `post_likes` + `posts.likes_count`). Returns `{ post_id, is_liked, likes_count }`. | `200 OK` |
| `POST` | `/api/v1/bookmarks/toggle` | `requireAuth` | Toggle Bookmark for a `PUBLISHED` Post or active Craft Village (`{ target_type: "POST" \| "CRAFT_VILLAGE", target_id }`). Returns `{ target_type, target_id, is_bookmarked }`. | `200 OK` |
| `GET` | `/api/v1/bookmarks` | `requireAuth` | Fetch authenticated user's saved items for Profile **`'Đã lưu'`** tab (`?type=POST\|CRAFT_VILLAGE&page=1&limit=20`), returning only publicly active (`PUBLISHED`) items + tab counts. | `200 OK` |

### Integration Contract with Read Endpoints (`REQ_07` & `REQ_08`)
- `GET /api/v1/posts` & `GET /api/v1/posts/:postId` (`optionalAuth`) MUST return `{ likes_count, comments_count, is_liked, is_bookmarked }` (`is_liked: false, is_bookmarked: false` for Guests).
- `GET /api/v1/craft-villages/:idOrSlug` (`optionalAuth`) MUST return `is_bookmarked: boolean` (`false` for Guests) so the `'Lưu làng nghề'` button renders accurately on initial load.

### Standard Error Codes
| HTTP Status | `error.code` | When Triggered |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Invalid `target_type` or missing/malformed `target_id`. |
| `401` | `UNAUTHORIZED` / `INVALID_TOKEN` | Guest or expired token calling Like or Bookmark mutation endpoints. |
| `403` | `ACCOUNT_LOCKED` | Authenticated user account has been locked by Admin (`REQ_16`). |
| `404` | `NOT_FOUND` | Post or Craft Village does not exist or is not `PUBLISHED` (e.g., `DRAFT`, `PENDING`, `HIDDEN`). |

---

## 7. Frontend & UI/UX Requirements

1. **Reusable `PostActionBar` Component:**
   - Used consistently on Social Feed cards (`REQ_08`) and Post Detail page (`REQ_08` / `REQ_11`).
   - 3 evenly spaced `>= 44×44px` controls using `@apex/shared` tokens & `ApexIcon`:
     - **Thích (Like):** `heart` (`outline #5C6660` vs `filled #C0392B`) + formatted `likes_count`.
     - **Lưu (Bookmark):** `bookmark` (`outline #5C6660` vs `filled #17634B`).
     - **Chia sẻ (Share):** `share` (`outline #5C6660`) + label `'Chia sẻ'`.
2. **Profile `'Đã lưu'` Tab (`REQ_03`):**
   - Located inside Personal Profile alongside `'Bài viết của tôi'` (and `'Lịch trình của tôi'` in Sprint 3 `REQ_15`).
   - Sub-tabs **`Bài viết (N)`** and **`Làng nghề (M)`**, quick-unbookmark button on each card, and full 4 UI states (`Loading`, `Loaded`, `Empty`, `Error`).
3. **Clipboard & Toast:**
   - Copies clean canonical URL and shows **`'Đã sao chép liên kết'`** (*"Link copied"*) toast for `2.5–3s` without blocking user navigation.
4. **Optimistic UI & State Sync:**
   - Immediate visual feedback (`< 50ms`), per-item in-flight lock against rapid double-taps, full state synchronization between Feed, Post Detail, Village Detail, and Profile `'Đã lưu'`, and automatic rollback + error toast on `HttpService` failure.

---

## 8. Linked User Stories

| Story ID | Title | Priority | Link |
| :--- | :--- | :---: | :--- |
| `US-AV4-002-001` | Toggle Like on Posts | P1 (Should) | [Open Story](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement/US-AV4-002-001%20-%20Toggle%20Like%20on%20Posts.md) |
| `US-AV4-002-002` | Bookmark Favorite Posts and Craft Villages | P1 (Should) | [Open Story](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement/US-AV4-002-002%20-%20Bookmark%20Favorite%20Posts%20and%20Craft%20Villages.md) |
| `US-AV4-002-003` | Share Post and Craft Village Links | P1 (Should) | [Open Story](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-002%20-%20Post%20and%20Village%20Engagement/US-AV4-002-003%20-%20Share%20Post%20and%20Craft%20Village%20Links.md) |
