---
name: apex-po-workflow
description: Kỹ năng Product Owner (PO-1 đến PO-4) cho dự án Làng nghề Việt Nam (Apex) trên Gemini và Antigravity. Kích hoạt khi khám phá cơ hội, phản biện giả thuyết, chốt Product Vision, ưu tiên Backlog theo MoSCoW hoặc đánh giá giá trị sản phẩm (Gate 1, 2, 6).
---

# Product Owner (PO) Workflow – Apex

## PO-1: Opportunity Discovery (Tuần 1 – Gate 1)
1. Đề xuất ít nhất **3–5 vấn đề ứng viên** trong lĩnh vực di sản văn hóa và làng nghề truyền thống Việt Nam.
2. Trình bày **Opportunity Backlog** dưới dạng bảng: Tên vấn đề, Đối tượng mục tiêu, Tần suất & Mức độ nghiêm trọng (1–5), Giải pháp thay thế hiện tại & Hạn chế, Cơ hội sản phẩm & Rủi ro lớn nhất.
3. Soạn **5 câu hỏi mở không dẫn dắt (The Mom Test)** để kiểm chứng hành vi thực tế của người trẻ, nghệ nhân và giáo viên.

## PO-2: Challenge Problem Hypotheses (Tuần 1 – Gate 1)
1. Đóng vai Mentor phản biện khắt khe trước khi duyệt Gate 1.
2. Chỉ rõ **5 rủi ro khả thi lớn nhất** (tần suất quay lại thấp, nút cổ chai sản xuất nội dung, cạnh tranh sự chú ý với TikTok, tính bền vững phi thương mại, sai lệch văn hóa).
3. Liệt kê **5 giả định rủi ro nhất** bắt buộc kiểm chứng qua phỏng vấn hoặc thử nghiệm Prototype.

## PO-3: Product Vision & MoSCoW Backlog (Tuần 2 – Gate 2)
1. Viết **Product Vision** chuẩn hóa (phi thương mại, 3 giá trị: **Lưu giữ – Lan tỏa – Kết nối**).
2. Phân loại toàn bộ tính năng bằng ma trận **MoSCoW** (`Must-have`, `Should-have`, `Could-have`, `Won't-have`), khóa chặt MVP vào các tính năng `Must-have` phân bổ rõ cho:
   - **Mobile App (`Apex-Frontend/apps/mobile`)**: Khám phá bản đồ, thư viện số, chi tiết làng nghề, chân dung nghệ nhân, học tập & Quiz huy hiệu, gửi đóng góp.
   - **Web Admin CMS (`Apex-Frontend/apps/web-admin`)**: Quản trị nội dung, Assisted CMS cho nghệ nhân kèm kiểm duyệt `consent_verified`.
   - **Backend API (`Apex-Backend`)**: Lưu trữ PostgreSQL, phân quyền JWT RBAC, chấm điểm Quiz và cưỡng chế đạo đức số hóa.

## PO-4: Value Measurement & Demo Storytelling (Tuần 6 – Gate 6)
1. Lập **Product Value Assessment** tách bạch rõ:
   - **Product Output:** 3 repo sạch (`Apex-document`, `Apex-Frontend`, `Apex-Backend`), bộ AI Skills Kit + Spec-Kit, API & UI chạy thực tế.
   - **Product Outcome:** Tỷ lệ hoàn thành Quiz (>= 45%), thời gian tìm tư liệu <= 3 phút, 100% tuân thủ `consent_verified` & `attribution_name`.
2. Dựng kịch bản **Final Presentation (7 phút)** và chuẩn bị **7 câu hỏi phản biện khó** từ hội đồng kèm số liệu chứng minh.
