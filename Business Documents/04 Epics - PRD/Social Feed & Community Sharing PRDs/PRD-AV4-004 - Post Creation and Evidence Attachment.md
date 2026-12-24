# PRD-AV4-004 — Post Creation and Evidence Attachment

| Field | Value |
| :--- | :--- |
| **PRD ID** | `PRD-AV4-004` |
| **Epic** | `AV-4` — Social Feed & Community Sharing |
| **Requirement / Jira** | `REQ_09` / `AV-16` — *"Là 1 người đóng góp (Member) hoặc đại diện nghệ nhân (Artisan), tôi muốn đăng bài viết kèm ảnh/video về làng nghề và đính kèm nguồn minh chứng để đảm bảo độ chính xác khi kiểm duyệt."* |
| **Priority / Sprint** | **Must** — Sprint 1 |
| **Owner** | TT |
| **Status** | Ready for Development |
| **Version** | v1.0 (2026-12-24 — Aligned with 20-REQ / 3-Role Team Scope & `Apex-Backend/prisma/schema.prisma`) |
| **Target Repositories** | `Apex-Backend` (Express/Prisma/PostgreSQL), `Apex-Frontend` (Shared `HttpService` + UI) |

---

## 1. Business Objective & Problem Statement

In **Apex Culture (Mạng xã hội Làng nghề Truyền thống & AI Trip Planner)**, community trust depends on authentic, verifiable stories about Vietnamese traditional craft villages rather than unverified or commercial spam. Contributors (`Member`) and craft village representatives (`Artisan`) need a structured post creation flow that lets them share real-world visit experiences, photos/videos, and factual references—even when writing about a village not yet listed in the system.

**Goal:** Deliver a reliable **Post Creation & Evidence Attachment** flow (`posts`, `post_media`, `post_evidences`) where:
- Authenticated **Members** and **Artisans** can create a new post (`'Tạo bài viết mới'`) with title, craft village selection (or new village proposal with region), rich text content, and photo/video uploads.
- Authors can attach **Reference Sources / Real-World Evidence** (`'Nguồn tham khảo / Minh chứng thực tế'`: real photos, interviewed artisan name, or document links) to support Admin verification (`REQ_18`).
- Authors can choose **`'Lưu nháp'`** (`DRAFT`) or **`'Gửi duyệt'`** (`PENDING`), with verified Artisans (`ARTISAN` + `verification_status === 'APPROVED'`) flagged for prioritized moderation.
- Validated posts are persisted to PostgreSQL and immediately visible with status **`'Chờ duyệt'`** (or `'Nháp'`) in the author's Profile (`'Bài viết của tôi'`, `REQ_10`).

---

## 2. Scope Definition

### 2.1. In-Scope (Sprint 1 — `REQ_09` / `AV-16`)
- **`'Tạo bài viết mới'` Form** accessible to authenticated `MEMBER`, `ARTISAN`, and `ADMIN`:
  - `Tiêu đề` (`title`)
  - `Làng nghề liên quan`: select an existing `ACTIVE` village from `craft_villages` (`village_id`) **OR** propose a new craft village (`proposed_village_name`, `proposed_village_province`, `proposed_village_region` in `NORTH | CENTRAL | SOUTH`)
  - `Nội dung` (`content`)
  - `Tải ảnh/video` (`post_media`: images/videos with optional caption and display order)
- **`'Nguồn tham khảo / Minh chứng thực tế'`** section (`post_evidences`):
  - Supports attaching one or more evidence items: real-world photo URL/upload, interviewed artisan name/attribution (`title` / `description`), or external reference document link (`source_url`).
- **Submission Actions:**
  - **`'Lưu nháp'`** (`Save Draft`): saves with `status = 'DRAFT'` (relaxed validation on optional fields; not shown in moderation queue or public feed).
  - **`'Gửi duyệt'`** (`Submit for Review`): validates all required fields, saves with `status = 'PENDING'`, sets priority moderation indicator for Verified Artisans (`role === 'ARTISAN'` and `verification_status === 'APPROVED'`), and displays `'Chờ duyệt'` in Profile `'Bài viết của tôi'`.
- Client-side & server-side (Zod) validation with clear Vietnamese error messages.

### 2.2. Out-of-Scope
- Editing published posts, toggling `Private`, viewing violation removal reasons, or deleting posts (covered by `PRD-AV4-005` / `REQ_10` / `AV-17`).
- Admin moderation queue, approving/rejecting posts, and granting the `'Đã xác thực'` post badge (covered by `REQ_18`).
- E-commerce product listings, price tags, or promotional sales links (prohibited by platform non-commercial guidelines).

---

## 3. Target Users & Permissions Matrix

| Capability | Guest (Unauthenticated) | Member (`MEMBER`) | Artisan (`ARTISAN`) | Admin (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Click `'Tạo bài viết mới'` | ❌ *(Login Prompt)* | ✅ | ✅ | ✅ |
| Select existing village or propose new village + region | ❌ | ✅ | ✅ | ✅ |
| Upload post photos/videos (`post_media`) | ❌ | ✅ | ✅ | ✅ |
| Attach reference sources / real-world evidence (`post_evidences`) | ❌ | ✅ | ✅ | ✅ |
| Save Draft (`DRAFT`) / Submit for Review (`PENDING`) | ❌ | ✅ | ✅ | ✅ |
| Priority moderation queue flag (Verified Artisan) | ❌ | ❌ | ✅ *(If `APPROVED`)* | ✅ |

---

## 4. End-to-End Business Flow

```mermaid
flowchart TD
    A["User clicks 'Tạo bài viết mới'"] --> AUTH{"Authenticated & Active?"}
    AUTH -- "No (Guest)" --> LP["Redirect to Login (REQ_02) with returnUrl"]
    AUTH -- "Locked (403)" --> LCK["Show 'Tài khoản đang bị khóa'"]
    AUTH -- "Yes" --> FORM["Fill Post Form:<br/>Title, Village (or Propose New + Region),<br/>Content, Photos/Videos, Reference Evidence"]
    FORM --> ACT{"User Action"}
    ACT -- "'Lưu nháp'" --> DVAL{"Title present?"}
    DVAL -- "No" --> DERR["Show inline validation error"]
    DVAL -- "Yes" --> DPOST["POST /api/v1/posts (status: DRAFT)"]
    DPOST --> DOK["Toast 'Đã lưu bản nháp' -> Profile 'Bài viết của tôi' (Nháp)"]
    ACT -- "'Gửi duyệt'" --> SVAL{"All required fields valid?"}
    SVAL -- "No" --> SERR["Highlight invalid fields + scroll to first error"]
    SVAL -- "Yes" --> SPOST["POST /api/v1/posts (status: PENDING)<br/>Auto-flag priority if Verified Artisan"]
    SPOST --> SOK["Save posts + post_media + post_evidences in transaction<br/>Toast 'Đã gửi duyệt' -> Profile 'Bài viết của tôi' (Chờ duyệt)"]
```

---

## 5. Data Model Specification (`posts`, `post_media`, `post_evidences`)

> Directly aligned with `Apex-Backend/prisma/schema.prisma` (Group 3: Community Posts):

- **`posts` (`Post`):**
  - `id: UUID`
  - `author_id: UUID` (FK -> `users.id`)
  - `village_id: UUID?` (FK -> `craft_villages.id` — set when selecting an existing village)
  - `proposed_village_name: String?`, `proposed_village_province: String?`, `proposed_village_region: Region?` (`NORTH | CENTRAL | SOUTH` — set when proposing a new village)
  - `title: String` (min 5, max 200 chars on submit)
  - `content: Text` (min 20, max 10,000 chars on submit)
  - `status: PostStatus @default(DRAFT)` (`DRAFT | PENDING | PUBLISHED | REJECTED | HIDDEN`)
  - `is_verified: Boolean @default(false)`, `verified_label: String?`
  - `created_at`, `updated_at`, `deleted_at`
  - *Moderation priority:* Derived from `author.role === 'ARTISAN' && author.artisanProfile.verificationStatus === 'APPROVED'` (or stored as optional `is_priority_moderation: Boolean @default(false)` for fast CMS queue sorting in `REQ_18`).
- **`post_media` (`PostMedia`):**
  - `id: UUID`, `post_id: UUID`, `media_type: MediaType` (`IMAGE | VIDEO`), `url: String`, `caption: String?`, `sort_order: Int @default(0)`
- **`post_evidences` (`PostEvidence`):**
  - `id: UUID`, `post_id: UUID`, `title: String` *(e.g. artisan name, photo evidence label, or source title)*, `source_url: String?` *(document URL or uploaded evidence image URL)*, `description: Text?`

---

## 6. REST API Contract Summary (`/api/v1`)

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/villages?status=ACTIVE&search=` | `optionalAuth` | Search/list active craft villages for the village selector dropdown. |
| `POST` | `/api/v1/media/upload` | `requireAuth` | Upload image/video asset (for post media or evidence photo) and return CDN URL + `media_type`. |
| `POST` | `/api/v1/posts` | `requireAuth` | Create a new post (`DRAFT` or `PENDING`) with nested `media[]` and `evidences[]` atomically in `prisma.$transaction`. |

---

## 7. User Stories Registry

| Story ID | Title | Priority | Linked File |
| :--- | :--- | :---: | :--- |
| `US-AV4-004-001` | Compose Post with Village Selection or Proposal and Media Upload | Must | [US-AV4-004-001](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment/US-AV4-004-001%20-%20Compose%20Post%20with%20Village%20Selection%20or%20Proposal%20and%20Media%20Upload.md) |
| `US-AV4-004-002` | Attach Reference Sources and Real-World Evidence | Must | [US-AV4-004-002](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment/US-AV4-004-002%20-%20Attach%20Reference%20Sources%20and%20Real-World%20Evidence.md) |
| `US-AV4-004-003` | Save Draft or Submit Post for Moderation | Must | [US-AV4-004-003](../../05%20User%20Stories/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-004%20-%20Post%20Creation%20and%20Evidence%20Attachment/US-AV4-004-003%20-%20Save%20Draft%20or%20Submit%20Post%20for%20Moderation.md) |

---

## 8. Non-Functional Requirements & Open Questions

- **Upload Limits & Performance:** Image upload <= `10 MB` (`JPG`, `PNG`, `WEBP`), max `10` images/post; Video upload <= `50 MB` (`MP4`, `MOV`), max `1` video/post. Show per-file upload progress indicator.
- **Accessibility & Design (`Apex-Frontend/DESIGN.md`):** *Imperial Jade & Gold* palette; all form inputs have clear labels, helper text, inline error states (`#C0392B`), and 4 UI states (`Loading`, `Loaded`, `Empty`, `Error`).
- **Privacy (Decree 13/2023/ND-CP):** Evidence fields are visible to the author and Admin moderators (`REQ_18`); public post detail shows attribution/source summary without exposing private contact details.
- **Open Questions:**
  - [ ] Confirm whether attaching at least 1 item in `'Nguồn tham khảo / Minh chứng thực tế'` is **mandatory** for `'Gửi duyệt'` or **strongly recommended** (optional for casual travel stories, required for `'Đã xác thực'` badge).
  - [ ] Confirm whether Verified Artisans' posts are auto-published or stay `PENDING` with `priority = high` in Admin CMS (`REQ_18`). *(Current baseline: `PENDING` with priority moderation queue flag.)*
