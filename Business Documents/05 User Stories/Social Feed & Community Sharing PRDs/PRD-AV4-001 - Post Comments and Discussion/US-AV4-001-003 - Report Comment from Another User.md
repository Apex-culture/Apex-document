# US-AV4-001-003 — Report Comment from Another User

| Field | Value |
| :--- | :--- |
| **User Story ID** | `US-AV4-001-003` |
| **Parent PRD** | [PRD-AV4-001 - Post Comments and Discussion](../../../04%20Epics%20-%20PRD/Social%20Feed%20%26%20Community%20Sharing%20PRDs/PRD-AV4-001%20-%20Post%20Comments%20and%20Discussion.md) |
| **REQ / Jira** | `REQ_11` / `AV-18` (Aligned with `REQ_13` Report Flow & `REQ_19` Admin Report Moderation in Sprint 3) |
| **Priority** | P2 (**Must** in `REQ_11` AC #4 / **Should** full moderation queue in `REQ_13`) |
| **Target Roles** | `Member`, `Artisan` *(Admins moderate directly via `REQ_19`; Guests cannot submit reports)* |
| **Owner** | NT |
| **Dependencies** | `US-AV4-001-001` (Comments List), `REQ_02` / `AV-9` (User Login), `REQ_13` & `REQ_19` (Community Reporting & CMS Moderation) |

---

## 1. User Story

> **As a** logged-in `Member` or `Artisan`,  
> **I want to** report comments written by other users that contain inaccurate craft village information, spam/advertising, inappropriate language, or copyright violations,  
> **So that** Admins can review and handle violations (`REQ_19`) to keep the community accurate, respectful, and trustworthy.

---

## 2. Preconditions & Entry Points

- User is logged in with an active `Member` or `Artisan` account.
- User is viewing the Comments section of a `PUBLISHED` Post Detail page and sees an active comment authored by **another user**.

---

## 3. Business Rules

| Rule ID | Category | Rule Description |
| :--- | :--- | :--- |
| **BR-01** | Button Visibility | Display the **`'Báo cáo vi phạm'`** (*Report*) button ONLY on comments written by other users for logged-in `Member` and `Artisan` accounts. It MUST NEVER appear on the user's own comments. |
| **BR-02** | Guest Restriction | Guests cannot submit violation reports (the Report action is hidden for Guests or prompts `'Đăng nhập để báo cáo vi phạm'`). |
| **BR-03** | Self-Report Prohibition | Users are strictly prohibited from reporting their own comments. |
| **BR-04** | Four Official Report Reasons (`REQ_13`) | When reporting a comment, the user MUST select 1 of the 4 official violation reasons and may optionally add an explanatory note (up to `300` characters):<br>1. **`'Thông tin làng nghề chưa chính xác'`** (*Inaccurate craft village information*)<br>2. **`'Spam / Quảng cáo'`** (*Spam / Commercial advertising*)<br>3. **`'Ngôn từ không phù hợp'`** (*Inappropriate or offensive language*)<br>4. **`'Vi phạm bản quyền'`** (*Copyright violation*) |
| **BR-05** | Duplicate Report Prevention (`REQ_13`) | A user can submit at most **1 report** for the same comment. Attempting to report the same comment again is blocked. |
| **BR-06** | Human-in-the-Loop Moderation (`REQ_19`) | Submitted reports are recorded with **`Pending`** status for Admin review in the CMS (`REQ_19`). Reporting does NOT automatically delete the comment immediately; Admins review and decide to either hide/remove the violating comment (`Resolved`) or dismiss the report (`Dismissed`). |
| **BR-07** | Post-Report Confirmation | After submitting a report, the popup closes, the user receives confirmation `"Đã ghi nhận báo cáo vi phạm. Quản trị viên sẽ xem xét."`, and the comment's button changes to a disabled **`'Đã báo cáo'`** (*Reported*) state. |

---

## 4. User Flows

### 4.1. Happy Path — Report Another User's Comment
1. Logged-in `Member` or `Artisan` spots another user's comment containing spam or inaccurate craft village details.
2. User clicks **`'Báo cáo vi phạm'`** (*Report*) on that comment.
3. The **Report Popup** opens showing the 4 official reason options (`REQ_13`) and an optional note box (`Ghi chú thêm`, up to 300 characters).
4. User selects `'Thông tin làng nghề chưa chính xác'` and optionally enters `"Giờ mở cửa thực tế của làng nghề là 8h - 17h."`.
5. User clicks **`'Gửi báo cáo'`** (*Submit Report*).
6. The system records the report in `Pending` status for Admin CMS review, closes the popup, displays confirmation `"Đã ghi nhận báo cáo vi phạm. Quản trị viên sẽ xem xét."`, and updates the comment's button to disabled `'Đã báo cáo'`.

### 4.2. Alternate Flow — Previously Reported Comment
1. User revisits or reloads a Post Detail page containing a comment they already reported.
2. That comment displays **`'Đã báo cáo'`** in a disabled muted state so the user clearly knows their report has already been recorded.

### 4.3. Error & Edge Flows
- **No Reason Selected / Note Over 300 Chars:** `'Gửi báo cáo'` stays disabled with clear validation guidance.
- **Duplicate Report Attempt:** Popup closes, marks the comment as `'Đã báo cáo'`, and displays `"Bạn đã báo cáo bình luận này trước đó."`.
- **Comment Deleted Before Submission:** Popup closes, removes the deleted comment from the list, and notifies `"Bình luận này đã bị xóa."`.
- **Connection / System Error:** Popup stays open keeping the user's selected reason and note intact, and displays a retryable error message.

---

## 5. UI/UX Specification (`DESIGN.md` Aligned)

- **Trigger Control:** Flag icon + `'Báo cáo vi phạm'` (`#5C6660` default, `#C0392B` active). Once reported: muted `'Đã báo cáo'` with checkmark (non-clickable).
- **Report Popup:**
  - Elevated `#FFFDF5` card with `1px #E6DEC5` border.
  - Title: `"Báo cáo vi phạm"` (`#183F32`).
  - 4 radio reason options matching exact `REQ_13` labels; selected option highlighted with `#17634B` border.
  - Optional note textarea with live counter (`0/300`).
  - Footer buttons: `'Hủy'` (Secondary) and `'Gửi báo cáo'` (disabled until a reason is chosen and valid).

---

## 6. Acceptance Criteria (`Given – When – Then`)

1. **AC-01 (Report Button Visibility):**  
   **Given** a logged-in `Member` or `Artisan` viewing comments under a post,  
   **When** the comments list renders,  
   **Then** comments from other users display `'Báo cáo vi phạm'`, while the user's own comments display `'Chỉnh sửa'` and `'Xóa'` instead.

2. **AC-02 (Submit Report — Happy Path):**  
   **Given** a user clicks `'Báo cáo vi phạm'` on another user's comment,  
   **When** they select 1 of the 4 official reasons, optionally add a note (`<= 300` chars), and click `'Gửi báo cáo'`,  
   **Then** the report is saved in `Pending` status for Admin moderation (`REQ_19`), a confirmation toast displays, and the comment button changes to disabled `'Đã báo cáo'`.

3. **AC-03 (Reason Required & Note Limit):**  
   **Given** the Report popup is open,  
   **When** no reason is selected or the note exceeds 300 characters,  
   **Then** `'Gửi báo cáo'` remains disabled and submission is prevented.

4. **AC-04 (Prevent Self-Reporting):**  
   **Given** a user tries to report their own comment,  
   **When** evaluated by the system,  
   **Then** the system rejects the self-report.

5. **AC-05 (Prevent Duplicate Reporting):**  
   **Given** a user has already reported a specific comment,  
   **When** they revisit the post or try to report that comment again,  
   **Then** the UI shows `'Đã báo cáo'` and the system blocks duplicate report submissions.

6. **AC-06 (Guest Restriction):**  
   **Given** an unauthenticated `Guest` viewing comments,  
   **When** inspecting other users' comments,  
   **Then** the Guest cannot submit a report without logging in.

---

## 7. QA Test Scenarios Matrix

| Test ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| `TC-CMT-16` | `Member` reports another user's comment as `'Spam / Quảng cáo'` | Report recorded (`Pending`), confirmation toast shown, button updates to `'Đã báo cáo'` |
| `TC-CMT-17` | `Artisan` reports inaccurate comment with note (`<= 300` chars) | Report recorded and visible in Admin CMS report queue (`REQ_19`) |
| `TC-CMT-18` | User opens Report popup without selecting a reason | `'Gửi báo cáo'` stays disabled |
| `TC-CMT-19` | User attempts to report the same comment a second time | Blocked with duplicate-report notice; only 1 report exists |
| `TC-CMT-20` | User enters a 301-character note | Validation blocks submission with length guidance |
| `TC-CMT-21` | Reload Post Detail after reporting a comment | Comment continues showing disabled `'Đã báo cáo'` state |
