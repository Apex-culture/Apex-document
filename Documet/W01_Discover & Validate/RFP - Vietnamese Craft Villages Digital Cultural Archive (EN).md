# REQUEST FOR PROPOSAL (RFP)
## Vietnamese Craft Villages – Discovery, Experience & AI Trip Planning Platform

### Document Information

| Document Attribute | Details |
| :--- | :--- |
| **Version** | v2.1 – December 24, 2026 (Synced with 2-Sprint Plan, Jira `AV`, 20-REQ Backlog, User Story Map & Updated Personas) |
| **Project Sponsor** | Apex (Group 3 – 6 Members) |
| **Product Name** | Vietnamese Craft Villages (Jira Project Key: `AV`) |
| **Project Type** | Internal Development – Traditional Craft Village Discovery & Experience Planning Platform (2-Sprint MVP) |
| **Document Status** | In Progress – Sprint 1 (Dec 22, 2026 – Dec 29, 2026) |

---

## 1. Introduction

### 1.1 Purpose

| Item | Details |
| :--- | :--- |
| **Request** | Apex is designing, architecting, and developing a Minimum Viable Product (MVP) for **Vietnamese Craft Villages**—a discovery and trip-planning platform for traditional Vietnamese craft villages (similar to TripAdvisor or Riviu, specialized for craft villages), integrating a North–Central–South Interactive Map, an AI Trip Planner Chatbot, and a Verified Community Sharing layer. |
| **Business Objective** | Solve the problem of fragmented, impractical craft village information for experiential travelers, while providing artisans and workshop representatives with an official, trustworthy channel to share their craft stories with young people (aged 18–30). The product is **neither a pure social network** (no friending/messaging focus) **nor an e-commerce marketplace**; it focuses on guiding users from map discovery to real-life experiential visits. |
| **Users and Scope** | • **Group 1 – Young Explorers & Travelers (`Member`):** Search and filter craft villages by region (North – Central – South), view practical details (address, opening hours, activities, costs), generate itineraries with AI, and engage with the community.<br>• **Group 2 – Artisans & Workshop Representatives (`Artisan`):** Register for verification (uploading business household registration certificates / workshop proof) to earn a Verified Badge and share authentic craft stories.<br>• **Group 3 – Content Contributors (`Member – Active Contributor`):** Visit villages in person, publish experience reviews with photos/videos and proof sources, helping older, less tech-savvy artisans spread their heritage.<br>• **Administrators (`Admin`):** Manage core craft village data via CMS, approve Artisan accounts, assign "Verified" badges, and handle violation reports (post-moderation).<br>• **MVP Scope:** 20 core requirements (`REQ_01` – `REQ_20`) across 5 Epics, delivered in **2 Sprints (2 weeks of coding)**, piloted with 5–10 representative craft villages (seeded in Sprint 1). |

---

## 2. Business Background

| Context Aspect | Current State & Real-World Evidence |
| :--- | :--- |
| **Current Process** | Information about traditional Vietnamese craft villages is scattered across local news articles, outdated blogs, and unverified short clips. When young people want to plan a weekend visit, they must piece together details from Google Maps, TikTok, and travel groups just to guess opening hours, costs, or hands-on activities. Meanwhile, older artisans face technology barriers and struggle to promote their authentic craft online. |
| **Business Impact** | Vietnam has over 5,400 traditional craft villages nationwide (Nhan Dan / Vietnam Craft Villages Association, 12/2025), including 1,975 recognized craft villages employing over 2.1 million workers (VnEconomy, 09/2025). However, due to the lack of practical info and convenient planning tools, young travelers often give up or choose mainstream tourist spots, widening the generational gap with traditional heritage. |
| **Reason for Acting Now** | 1. **Aging Artisans & Succession Crisis:** Renowned villages like Ha Thai lacquerware and Dao Thuc water puppetry face severe shortages of young workers (People's Army Newspaper, 08/2026); Quat Dong hand embroidery village has only 1–2 households left keeping the craft alive (Nhan Dan, 07/2026).<br>2. **Gen Z Local Experiential Travel Trend:** 63% of craft village survey respondents in Hue are aged 18–30 (HUIT Journal of Science), and 76% of Vietnamese Gen Z travelers actively seek lesser-known local destinations (Industry and Trade Magazine, 11/2026). The Thanh Ha Pottery digital exhibition in Da Nang (12/2025) attracted nearly 2,000 young attendees.<br>3. **Need for Verified Info & Practical AI:** There is a strong need for a platform that honors artisans, prevents fake reviews/cultural misinformation (VietnamPlus, 11/2026), and leverages AI with structured data to turn village info into actionable trip itineraries. |

---

## 3. Business Challenges

These challenges are streamlined to align directly with the 3 MVP pillars (Single-Source-of-Truth Map, AI Trip Planner, Post-Moderated Verified Community) while excluding out-of-scope academic/quiz features.

### Challenge 1: Fragmented Information & Lack of Practical Details for Visits
| Analysis Criteria | Details |
| :--- | :--- |
| **Current Process** | Young travelers search across scattered websites, old articles, or TikTok clips without knowing exact workshop addresses, opening hours, costs, or hands-on activities. |
| **Specific Problem** | Lack of a centralized, standardized craft village experience database mapped geographically across North – Central – South Vietnam. |
| **Impact & Evidence** | Directly affects Group 1 (Young Explorers) and Group 3 (Contributors), causing drop-off during weekend trip planning. |
| **Desired State** | A nationwide interactive map powered directly by the system's database (`craft_villages` table), paired with Search, Filters (Region & Craft Type), and Craft Village Detail pages (`REQ_04` – `REQ_07`). |
| **Priority** | **High (MVP Core – Sprint 1)** |

### Challenge 2: Time-Consuming Manual Trip Planning
| Analysis Criteria | Details |
| :--- | :--- |
| **Current Process** | Users manually open Google Maps to estimate travel times, read multiple reviews, and take scattered notes to build a day trip. |
| **Specific Problem** | No smart tool exists to automatically convert craft village data into a realistic, time-blocked itinerary based on budget and duration. |
| **Impact & Evidence** | Reduces the conversion rate of young people going from "just browsing" to "actually visiting" craft villages. |
| **Desired State** | An AI Trip Planner Chatbot that queries the `craft_villages` table directly (opening hours, activities, costs) and uses an AI API / Mock API to generate Morning/Noon/Afternoon itineraries, supporting follow-up edits and saving (`REQ_14`, `REQ_15`). |
| **Priority** | **High (MVP Highlight – Sprint 2)** |

### Challenge 3: Tech Barriers for Older Artisans & Lack of Verified Channels
| Analysis Criteria | Details |
| :--- | :--- |
| **Current Process** | Nearly 70% of craft village household owners lack formal technical/management training (Lang Nghe Viet, 01/2026); older artisans cannot manage complex social accounts and risk impersonation or cultural misrepresentation. |
| **Specific Problem** | Lack of a clear verification workflow for artisans/workshop representatives and a community-supported storytelling mechanism. |
| **Impact & Evidence** | Directly impacts Group 2 (Artisans & Representatives) and undermines traveler trust in cultural accuracy. |
| **Desired State** | Allow artisans or workshop representatives to register with business household registration certificates to receive a **"Verified Artisan"** badge (`REQ_01`, `REQ_16`), alongside Admin-assigned **"Verified"** badges for accurate community posts (`REQ_18`). |
| **Priority** | **High (MVP Core – Sprint 1 & 2)** |

### Challenge 4: Buried Reviews & Moderation Bottlenecks
| Analysis Criteria | Details |
| :--- | :--- |
| **Current Process** | Quality reviews get buried quickly on mainstream social media; conversely, strict pre-moderation for every post edit creates severe bottlenecks for Admins. |
| **Specific Problem** | Need a location-anchored community layer that maintains cultural reliability while scaling smoothly as user activity grows. |
| **Impact & Evidence** | Affects user experience for Members/Artisans and operational workload for Admins. |
| **Desired State** | A village-linked community layer (Social Feed, Proof-based Posting, Post-Moderation Editing, Comments, Like/Bookmark/Share — `REQ_08` – `REQ_12`) combined with Violation Reporting & Admin Resolution (`REQ_13`, `REQ_19`). |
| **Priority** | **Medium – High (MVP – Sprint 1 & 2)** |

---

## 4. Product Vision

| Vision Component | Strategic Direction & Implementation |
| :--- | :--- |
| **Vision Statement** | **Vietnamese Craft Villages** is a discovery and experience-planning platform for traditional Vietnamese craft villages tailored to young explorers, seamlessly connecting a North–Central–South Interactive Map with an AI Trip Planner Chatbot and an Artisan-Verified Community so every real-life visit is effortless, authentic, and culturally enriching. |
| **Target Users** | • **`Member` (Young Explorers & Contributors):** Discover villages on the map, generate AI itineraries, publish real-life reviews with proof, comment, like/bookmark/share, and report violations.<br>• **`Artisan` (Verified Artisans / Workshop Representatives):** Register with business registration proof, display a Verified Badge, share authentic craft stories, and keep workshop info up to date.<br>• **`Admin` (Administrators):** Manage core village data via CMS, approve Artisan accounts, assign "Verified" badges, resolve violation reports, and monitor the Dashboard. |
| **Desired Experience** | • **Young Explorer Journey:** Open app $\rightarrow$ Search or filter the North–Central–South Craft Village Map $\rightarrow$ View Village Detail Page (opening hours, activities, costs, community reviews) $\rightarrow$ Click *"Plan Trip with AI"* for a time-blocked itinerary $\rightarrow$ Refine in chat, save the plan, and return to share a review after visiting.<br>• **Artisan / Representative Journey:** Register with a business household registration certificate $\rightarrow$ Get approved by Admin for the *"Verified Artisan"* badge $\rightarrow$ Share workshop stories, answer traveler comments, and edit posts directly via post-moderation. |
| **Initial Scope (MVP)** | • **Phase 1 (MVP – 2 Sprints, 20 REQs):** Deliver 5 complete Epics: (1) User & Account Management, (2) Craft Village Map & Discovery, (3) Social Feed & Community Sharing, (4) AI Trip Planner (Database-backed Chatbot), and (5) Content Management (CMS), piloted with 5–10 representative villages.<br>• **Excluded from MVP (for 2-Sprint feasibility):** Language learning, Quizzes/Lessons, Audio/TTS, Offline PWA, Donations/Payments, complex Vector DB/RAG, and school teaching materials.<br>• **Phase 2+:** Nationwide expansion, multi-language support (English for international tourists), direct workshop booking, and 3D/AR artifact previews. |

---

## 5. Success Criteria

| Objective & KPI | Baseline | Target & Timeline | Measurement Method |
| :--- | :--- | :--- | :--- |
| **Standardized Craft Village Map Database** | 0 villages | Seed $\ge$ 5–10 villages with full coordinates, hours, activities, and costs in Sprint 1; $\ge$ 25 villages after 90 days | Count of `Active` records in the `craft_villages` table (CMS Dashboard – `REQ_20`). |
| **Faster Discovery & Trip Planning** | ~25–30 minutes (manual search across scattered sources) | $\le$ 3 minutes to locate a village on the map and generate an AI itinerary (within 30 days of launch) | Usability Testing ($n \ge 15$ young users) & AI interaction logs. |
| **AI Trip Planner Adoption & Save Rate** | 0% | $\ge$ 40% of logged-in users use the AI Trip Planner and save at least 1 itinerary in the first 90 days | $(\text{Users saving} \ge 1 \text{ itinerary} / \text{Total active users}) \times 100\%$ from `ai_trips` table. |
| **Community Quality & Trust (Verification & Post-Moderation)** | No platform | 100% of Artisan accounts verified with valid business/workshop proof before badge grant; 100% of reports resolved within $\le$ 48 hours | CMS User Management (`REQ_16`) & Report Management (`REQ_19`) logs. |
| **User & Artisan Satisfaction** | N/A | Average rating $\ge 4.2 / 5.0$ from young users and $\ge 4.5 / 5.0$ from artisans/workshop representatives | Post-MVP feedback surveys and validation interviews. |

---

## 6. Expected Solution Capabilities

All 20 MVP requirements (`REQ_01` – `REQ_20`) are mapped directly to Group Apex's **2-Sprint Jira (`AV`)** execution plan.

| Capability Group (Epic) | REQ IDs & Core Features | Expected Outcome | Sprint Plan |
| :--- | :--- | :--- | :--- |
| **0. Project Setup & Infra** | `AV-29` (Setup Source Code BE & Docker Infra), `AV-30` (Setup Database & Seed 5–10 sample craft villages). | Docker environment, BE/FE codebase, and relational DB with seed data ready for parallel development. | **Sprint 1** (Dec 22 – Dec 29) |
| **1. User & Account Management** | `REQ_01` – `REQ_03` (`AV-7`, `AV-8`, `AV-9`, `AV-10`): Member & Artisan Registration (business certificate upload), Login/Logout, Personal Profile. | Secure 3-role RBAC (`Member`, `Artisan`, `Admin`) with hashed passwords and session/JWT auth. | **Sprint 1** (Dec 22 – Dec 29) |
| **2. Craft Village Map & Discovery** | `REQ_04` – `REQ_07` (`AV-11`, `AV-12`, `AV-13`, `AV-14`): Synced Search (List & Map), Region (North–Central–South) & Craft Type Filters, Interactive Map, Village Detail Page. | Users visually explore markers sourced from `craft_villages` on the Vietnam map and view full visit info. | **Sprint 1** (Dec 22 – Dec 29) |
| **3. Social Feed & Community Sharing** | **Sprint 1** (`REQ_08` – `REQ_12` / `AV-15` – `AV-19`): Social Feed, Proof-based Posting, Post-Moderation Management (direct edit/delete), Comments, Like/Bookmark/Share.<br>**Sprint 2** (`REQ_13`): Report inaccurate/inappropriate content. | Engaging village-anchored community running smoothly via post-moderation and community reporting. | **Sprint 1 & Sprint 2** |
| **4. AI Trip Planner (Chatbot)** | `REQ_14` – `REQ_15`: Chat with AI to generate itineraries from real Database data (AI API / Mock API), follow-up refinements, and save itineraries to profile. | Realistic Morning/Noon/Afternoon itineraries (preventing hallucinated places) saved for real-life use. | **Sprint 2** (Dec 30 – Jan 05) |
| **5. Content Management (CMS)** | `REQ_16` – `REQ_20`: User Management & Artisan Verification, Craft Village Data Management (coordinates, hours, costs), Post Moderation & "Verified" Badge, Report Handling, Overview Dashboard. | Admins manage the Single Source of Truth for the Map and AI while maintaining platform credibility. | **Sprint 2** (Dec 30 – Jan 05) |

### Technical Dependencies & Constraints

| Consideration | Details |
| :--- | :--- |
| **Single-Source-of-Truth Map Architecture** | Base map tiles use **Leaflet + OpenStreetMap** (free) or Mapbox; 100% of markers and popup data are fetched from the system's `craft_villages` database table (seeded in Sprint 1, dynamically managed via CMS in Sprint 2). |
| **Balanced Moderation (Post-Moderation)** | Manual approval applies to core data (Artisan verification, official village records), while community post edits use post-moderation (immediate update with *"Edited"* label, policed via Violation Reports) to avoid bottlenecks. |
| **AI Accuracy Control** | The AI Chatbot must query the `craft_villages` table first before calling the AI Model API / Mock API; if a village is not in the DB, it politely declines and suggests available villages. |
| **Practical Artisan Verification** | Artisan accounts require uploading a business household registration certificate or workshop proof, supporting younger family members/representatives operating on behalf of older artisans. |
| **Non-Commercial & Mobile-First** | No shopping cart or payment gateway in MVP; responsive web UI optimized for mobile devices. |

---

## 7. Architecture & 2-Sprint Delivery Plan

| Delivery Item | Details |
| :--- | :--- |
| **Architecture & Tech Stack** | Responsive Web App (decoupled Frontend & Backend RESTful API), Relational Database (MySQL/PostgreSQL), Docker Compose containerization, media storage for post images/videos, and interactive map integration (Leaflet / OpenStreetMap). |
| **AI Trip Planner Architecture** | Lightweight, 1-week-feasible integration for Sprint 2: Backend extracts keywords (village name, region, duration), queries `craft_villages` directly, and passes the structured context to an AI Model API (or Mock API) to generate the itinerary. No complex Vector DB/RAG required for MVP. |
| **2-Sprint Roadmap (Jira: `AV`)** | • **Sprint 1 (Dec 22 – Dec 29 \| 15 work items – End User & Community Core):** Setup BE/Docker (`AV-29`) & DB + Seed Data (`AV-30`); Member/Artisan Auth & Profile (`AV-7` – `AV-10`); Search, North–Central–South Filter, Interactive Map, Village Details (`AV-11` – `AV-14`); Social Feed, Proof-based Posting, Post-Moderation Management, Comments, Like/Bookmark/Share (`AV-15` – `AV-19`).<br>*Sprint 1 Risk Mitigation:* Complete BE/DB setup + Seed Data first to unblock the team; FE builds UI in parallel with mock data; prioritize Must-haves first, keeping Should-haves (`AV-10`, `AV-19`) flexible if time is tight.<br>• **Sprint 2 (Dec 30 – Jan 05 \| 8 work items – AI & Admin CMS):** AI Trip Planner & Save Itinerary (`REQ_14`, `REQ_15`); Violation Reporting (`REQ_13`); CMS User & Artisan Approval (`REQ_16`), Village Data Management (`REQ_17`), Post Verification (`REQ_18`), Report Resolution (`REQ_19`), Overview Dashboard (`REQ_20`); End-to-end Integration Testing. |
| **Security & RBAC** | Password hashing, Session/JWT authentication, strict 3-role authorization (`Member`, `Artisan`, `Admin`), resource ownership checks for editing/deleting posts and viewing personal itineraries, aligned with Vietnam's Personal Data Protection Decree (Decree 13/2023/ND-CP). |
| **Delivery Team & Agile Workflow** | 6-member team running Scrum/Agile on Jira (Project Key: `AV`), GitHub feature-branch workflow linked to Jira keys (e.g., `feature/AV-11-search`), and full verification against Acceptance Criteria. |

---

## 8. Long-Term Vision

| Growth Pillar | Long-Term Strategic Direction |
| :--- | :--- |
| **Long-Term Role** | Become Vietnam's leading digital map and experiential guide for traditional craft villages, sustainably connecting young travelers, content creators, and artisan workshops across all three regions. |
| **Growth Opportunities** | • Scale from 5–10 pilot villages to hundreds of recognized craft villages nationwide.<br>• Integrate direct workshop/visit booking with Verified Artisans.<br>• Add multi-language support (English, Japanese, Korean) for international cultural tourists.<br>• Upgrade the AI Trip Planner to support multi-village inter-provincial routes optimized for travel time and weather. |
| **Conditions for Expansion** | • Deliver a stable MVP after 2 Sprints and achieve strong adoption ($\ge 40\%$ AI itinerary save rate; $\ge 4.2/5.0$ user satisfaction).<br>• Prove that Artisan verification and post-moderation maintain high content quality as the user base grows.<br>• Establish a network of local contributors and cultural tourism partners to keep village data continuously updated. |