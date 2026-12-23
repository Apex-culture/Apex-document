# US-UAM-001-002 — Artisan Account Registration with Verification

- **Epic:** User and Account Management (`UAM`)
- **Parent PRD:** `PRD-UAM-001` (`REQ_01`) — Account Registration
- **Priority:** Must | **Target Sprint:** Sprint 1
- **Actor / Role:** Artisan / Craft Village Representative

## User Story
> **As a** Artisan / Craft Village Representative,  
> **I want to** register with my email, phone number, full name, password, craft village type, and upload my business household registration image,  
> **So that** I can be verified by Admin and publish craft village stories, reflections, and heritage posts.

## Acceptance Criteria (Given – When – Then)
1. **Happy Path — Artisan Verification Submission**: Given I check 'Tôi là đại diện Làng nghề / Nghệ nhân', when I fill Full Name, Email, Phone Number, Craft Type, matching Passwords, upload a valid business household registration image, and tap 'Đăng ký', then the system stores the hashed password, creates the user with default role `Member` and a `pending_artisan_verification` flag for Admin review, and redirects to Login.
2. **Edge Case — Missing Verification Document (400)**: Given the Artisan option is selected without uploading the registration image or missing Craft Type/Phone, when I tap 'Đăng ký', then the system prevents submission and prompts for the required verification fields.
3. **Edge Case — Invalid File Type or Size (400/413)**: Given an unsupported file format or oversized image upload, when attaching the document, then the UI shows a clear format/size error without crashing.

## Non-Functional & Guardrail Notes
- **Non-Commercial Compliance:** No e-commerce, cart, checkout, or pricing/promo UI elements.
- **Data Privacy & Attribution:** Respect `consent_verified` and `attribution_name` for artisan/village content; follow WCAG >= 4.5:1 contrast.
