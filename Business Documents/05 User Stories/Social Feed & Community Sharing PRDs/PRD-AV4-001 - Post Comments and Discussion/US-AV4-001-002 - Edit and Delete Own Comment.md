# US-AV4-001-002 — Edit and Delete Own Comment

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-001-002` |
| **Parent PRD** | [PRD-AV4-001 - Post Comments and Discussion](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) |
| **REQ / Jira** | `REQ_11` / `AV-18` (Epic `AV-4`: Social Feed & Community Sharing — Sprint 1) |
| **Priority** | P1 (**Must**) |
| **Target Roles** | `Member`, `Artisan`, `Admin` *(Own comments; `Admin` may also remove any comment for moderation `REQ_19`)* |
| **Owner** | NT |
| **Dependencies** | `US-AV4-001-001` (Comments List & Creation), `REQ_02` / `AV-9` (User Login) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan` who has commented on a post,  
> **I want to** edit or delete my own comments,  
> **So that** I can correct typos, update craft village visit details, or remove comments I no longer wish to display.

---

## 2. Preconditions & Entry Points

- User is logged in with an active account (`Member`, `Artisan`, or `Admin`).
- User is viewing the Comments section of a `PUBLISHED` Post Detail page containing at least one active comment authored by themselves.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Own Comment Controls | On every comment authored by the current user, display **`'Chỉnh sửa'`** (*Edit*) and **`'Xóa'`** (*Delete*) actions. Own comments MUST NEVER display `'Báo cáo vi phạm'` (*Report*). |
| **BR-02** | Strict Edit Ownership | ONLY the original comment author may edit their comment. No other user (including `Admin`) can rewrite another user's comment text, preserving authenticity of community voices. |
| **BR-03** | Delete Ownership & Moderation | A comment can be deleted by its original author OR removed by an `Admin` during violation moderation (`REQ_19`). Any other user is strictly forbidden from deleting it. |
| **BR-04** | Edit Validation | Edited comment content follows the same rules as creation: trimmed non-empty text, `1–500` characters. If the edited text is unchanged after trimming, `'Lưu'` (*Save*) is disabled or exits edit mode cleanly without modifying the comment. |
| **BR-05** | Edited Indicator | Once an edit is saved, the comment displays a subtle **`'Đã chỉnh sửa'`** (*Edited*) indicator next to its timestamp (consistent with `REQ_10`'s `'Đã chỉnh sửa'` label on edited posts). |
| **BR-06** | Delete Confirmation | Clicking `'Xóa'` MUST display a confirmation dialog before permanently removing the comment from the post to prevent accidental deletion. |
| **BR-07** | Immediate Removal & Count Sync | Upon confirmed deletion, the comment disappears immediately from the post, is excluded from all future loads, and the total comment count decreases by `1` (never dropping below `0`, and synced across Post Detail and Social Feed). Deleted comments are retained internally only for moderation audit history (`REQ_19`). |
| **BR-08** | Single Active Editor | Only one comment on the page may be in inline edit mode at a time to keep the reading experience clean. |

---

## 4. User Flows

### 4.1. Happy Path — Edit Own Comment
1. Logged-in user locates their own comment and clicks **`'Chỉnh sửa'`** (*Edit*).
2. The comment switches into inline edit mode pre-filled with the current text, a character counter (`N/500`), **`'Hủy'`** (*Cancel*), and **`'Lưu'`** (*Save*).
3. User updates the text (e.g., `"mở cửa 7h"` → `"mở cửa 8h sáng"`) and clicks `'Lưu'`.
4. `'Lưu'` enters a saving state; once saved, the comment exits edit mode, displays the updated content with **`'· Đã chỉnh sửa'`**, and shows a brief confirmation toast `"Đã cập nhật bình luận"`.

### 4.2. Alternate Flow — Cancel Edit
1. User clicks `'Chỉnh sửa'`, makes temporary changes, and then clicks **`'Hủy'`**.
2. Inline edit mode closes immediately and restores the original saved text without saving changes.

### 4.3. Happy Path — Delete Own Comment
1. Logged-in user clicks **`'Xóa'`** (*Delete*) on their own comment.
2. A confirmation dialog appears:
   - Title: `"Xóa bình luận?"`
   - Message: `"Bình luận này sẽ bị xóa khỏi bài viết và không thể khôi phục."`
   - Actions: `'Hủy'` (*Cancel*) and `'Xóa'` (*Confirm Delete*).
3. User clicks `'Xóa'`.
4. The dialog closes, the comment is immediately removed from the list, the section heading updates to `Bình luận (N-1)`, and a brief toast confirms `"Đã xóa bình luận"`. If `N - 1 = 0`, the section transitions to the Empty state.

### 4.4. Alternate Flow — Cancel Delete
1. Confirmation dialog is open; user clicks **`'Hủy'`**.
2. The dialog closes and the comment remains untouched.

### 4.5. Error & Edge Flows
- **Empty or Over-Limit Edit:** `'Lưu'` remains disabled with character limit feedback; invalid edits cannot be saved.
- **Unauthorized Action:** Attempts to edit or delete another user's comment are rejected with `"Bạn không có quyền thao tác trên bình luận này."`.
- **Comment Already Removed:** If the comment was already deleted (e.g., in another tab or by Admin moderation), the UI removes the stale comment and informs `"Bình luận không còn tồn tại."`.
- **Connection / System Error:** Unsaved edited text stays preserved in the inline editor (or the comment remains visible on failed delete) with a clear retryable error message.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Own Comment Controls:** Clear `'Chỉnh sửa'` (`#17634B`) and `'Xóa'` (`#C0392B`) triggers (inline or overflow menu `⋯`) with comfortable tap area.
- **Inline Edit Mode:** Input area with focus border (`#17634B`), live character counter (`N/500`), `'Hủy'` secondary button, and `'Lưu'` primary Jade Green button.
- **Edited Tag:** Subtle secondary text (`#5C6660`) placed next to timestamp: `"5 phút trước · Đã chỉnh sửa"`.
- **Delete Confirmation Dialog:** Clean elevated `#FFFDF5` modal with destructive `#C0392B` `'Xóa'` button and safe `'Hủy'` option.

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Edit Own Comment — Happy Path):**  
   **Given** a logged-in user viewing their own comment,  
   **When** they click `'Chỉnh sửa'`, enter valid updated text (`1–500` chars), and click `'Lưu'`,  
   **Then** the updated text is saved and displayed in place with the `'Đã chỉnh sửa'` label, persisting after page reload.

2. **AC-02 (Edit Validation):**  
   **Given** a user editing their comment,  
   **When** they clear all text or exceed 500 characters,  
   **Then** `'Lưu'` stays disabled and the system blocks saving invalid content.

3. **AC-03 (Edit Ownership Enforcement):**  
   **Given** User B attempts to edit a comment authored by User A,  
   **When** the action is evaluated by the system,  
   **Then** the action is rejected and User A's comment remains unchanged.

4. **AC-04 (Delete Own Comment with Confirmation):**  
   **Given** a logged-in user viewing their own comment,  
   **When** they click `'Xóa'` and confirm in the dialog,  
   **Then** the comment is removed immediately from the list, total comment count decreases by `1`, and the comment does not reappear on reload.

5. **AC-05 (Cancel Edit / Cancel Delete):**  
   **Given** a user is in inline edit mode or viewing the delete confirmation dialog,  
   **When** they click `'Hủy'`,  
   **Then** no changes are saved and the original comment remains displayed.

6. **AC-06 (Delete Permission Check):**  
   **Given** a non-admin User B attempts to delete User A's comment,  
   **When** evaluated by the system,  
   **Then** deletion is rejected. An `Admin` removing the same comment for moderation succeeds.

7. **AC-07 (Consistent Count Under Repeated Delete):**  
   **Given** a comment is deleted twice simultaneously (e.g., from two open tabs),  
   **When** processed by the system,  
   **Then** total comment count decreases only once and never becomes negative.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-CMT-09` | `Member` edits own comment with valid text | Updated text and `'Đã chỉnh sửa'` label appear immediately and persist on reload |
| `TC-CMT-10` | `Member` clicks `'Hủy'` while editing | Original text is restored with no saved changes |
| `TC-CMT-11` | `Member` clears all text or exceeds 500 chars in edit mode | `'Lưu'` is disabled; invalid content cannot be saved |
| `TC-CMT-12` | `Member B` attempts to edit `Member A`'s comment | Action is denied; `Member A`'s comment stays unchanged |
| `TC-CMT-13` | `Artisan` deletes own comment and confirms dialog | Comment disappears immediately, count decreases by `1`, does not return after reload |
| `TC-CMT-14` | `Artisan` cancels delete confirmation dialog | Dialog closes; comment remains visible |
| `TC-CMT-15` | `Member B` attempts to delete `Member A`'s comment | Action is denied; `Admin` moderation removal succeeds |
