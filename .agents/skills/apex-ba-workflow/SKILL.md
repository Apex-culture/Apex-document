---
name: apex-ba-workflow
description: Kỹ năng Business Analyst (BA-1 đến BA-4) cho dự án Làng nghề Việt Nam (Apex). Kích hoạt khi phân tích 5 Whys, viết Problem Statement, xây dựng Persona/Empathy Map/Customer Journey Map, Product Opportunity Canvas, PRD hoặc User Stories kèm Acceptance Criteria (Gate 1, 2).
---

# Business Analyst (BA) Workflow – Apex

## BA-1: 5 Whys Root Cause & Problem Statement (Tuần 1 – Gate 1)
1. Thực hiện chuỗi **5 Whys** từ hiện tượng bề nổi xuống nguyên nhân gốc rễ cho cả hai phía: Người trẻ (18–30) và Nghệ nhân làng nghề.
2. Viết **Problem Statement** chuẩn và tách rõ **Business Goal** vs **Business Outcome**.

## BA-2: Persona, Empathy Map & Customer Journey Map (Tuần 1–2)
1. Luôn bám sát **3 Persona chuẩn của Apex** (đã lưu trong `Apex-document/Documet/W01_Discover & Validate/`):
   - Persona 1: Người trẻ (18–30 tuổi) – *Nguyễn Minh Anh (Sinh viên)*
   - Persona 2: Nghệ nhân & Hộ làm nghề – *Ông Trần Văn Bảy (>40 năm nghề)*
   - Persona 3: Giáo viên / Giảng viên – *Cô Lê Thu Hà (Giáo dục địa phương)*
2. Mỗi Empathy Map đủ 4 góc: `Nói (Says)`, `Nghĩ (Thinks)`, `Làm (Does)`, `Cảm thấy (Feels)`.
3. Mỗi Customer Journey Map đủ 5 hàng: `Actions`, `Thoughts`, `Emotions`, `Pain Points`, `Jobs-to-be-Done (JTBD)` đối chiếu 1-1.

## BA-3: Initial Product Opportunity Canvas (Tuần 1 – Gate 1)
- Hoàn thiện đủ 8 phần cô đọng: Problem, Target Customers, Existing Alternatives, Value Proposition, Solution Overview, Business Goal & Success Metrics, Key Risks & Assumptions, Validation Summary.

## BA-4: PRD, User Stories & Spec-Kit Handoff (Tuần 2 – Gate 2)
1. Viết **PRD** gồm: Mục tiêu & KPI, Phạm vi MVP (`In-Scope` vs `Out-of-Scope`), User Journey Map, Yêu cầu chức năng (F01–F10) và Yêu cầu phi chức năng (Nghị định 13/2023/NĐ-CP, Hiệu năng mobile < 3s, WCAG >= 4.5:1).
2. Phân rã từng tính năng In-Scope thành **User Stories** kèm **>= 3 Acceptance Criteria** (`Given – When – Then`), bao gồm Happy Path và Edge Cases (`400`, `401`, `403`, `422 ETHICAL_GUARDRAIL_BLOCKED`, UI `Empty/Error`).
3. Bàn giao User Stories làm đầu vào trực tiếp cho bước **Specify** của skill `apex-fullstack-speckit` để sinh đặc tả kỹ thuật đồng bộ cho cả `Apex-Frontend` và `Apex-Backend`.
