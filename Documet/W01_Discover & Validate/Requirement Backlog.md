# REQUIREMENT BACKLOG

**Project:** Vietnamese Craft Villages – Discovery, Experience & AI Trip Planning Platform  
**Team:** Apex (Group 3)  
**Jira Project Key:** `AV`  
**Total Scope:** 5 Epics | 20 Core Requirements (`REQ_01` – `REQ_20`)  
**Delivery Plan:** 2-Sprint MVP

---

## 1. Overview & Summary Table

| REQ ID | Epic | Requirement Name | Target Role(s) | Priority | Sprint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REQ_01` | User & Account Management | Account Registration (Member & Artisan) | Member, Artisan | Must | Sprint 1 |
| `REQ_02` | User & Account Management | Login / Logout | Member, Artisan, Admin | Must | Sprint 1 |
| `REQ_03` | User & Account Management | Manage Personal Profile | Member, Artisan | Should | Sprint 1 |
| `REQ_04` | Craft Village Map & Discovery | Search Craft Villages & Posts | Guest, Member, Artisan | Must | Sprint 1 |
| `REQ_05` | Craft Village Map & Discovery | Filter by Region (North–Central–South) & Craft Type | Guest, Member, Artisan | Must | Sprint 1 |
| `REQ_06` | Craft Village Map & Discovery | View Interactive Cultural Craft Village Map | Guest, Member, Artisan | Must | Sprint 1 |
| `REQ_07` | Craft Village Map & Discovery | View Craft Village Detail Page (Experience Info) | Guest, Member, Artisan | Must | Sprint 1 |
| `REQ_08` | Social Feed & Community Sharing | View Craft Village Social Feed | Guest, Member, Artisan | Must | Sprint 1 |
| `REQ_09` | Social Feed & Community Sharing | Create Experience Post with Proof / Source | Member, Artisan | Must | Sprint 1 |
| `REQ_10` | Social Feed & Community Sharing | Manage Posts (Post-Moderation) | Member, Artisan | Must | Sprint 1 |
| `REQ_11` | Social Feed & Community Sharing | Comment on Posts / Craft Villages | Member, Artisan | Must | Sprint 1 |
| `REQ_12` | Social Feed & Community Sharing | Like, Bookmark & Share Posts | Member, Artisan | Should | Sprint 1 |
| `REQ_13` | Social Feed & Community Sharing | Report Inappropriate or Inaccurate Content / Comments | Member, Artisan | Should | Sprint 2 |
| `REQ_14` | AI Trip Planner (Chatbot) | Chat with AI to Generate Craft Village Experience Itinerary | Member, Artisan | Must | Sprint 2 |
| `REQ_15` | AI Trip Planner (Chatbot) | Continue Conversation & Save Experience Itinerary | Member, Artisan | Should | Sprint 2 |
| `REQ_16` | Content Management (CMS) | Manage User Accounts & Grant Verified Artisan Badge | Admin | Must | Sprint 2 |
| `REQ_17` | Content Management (CMS) | Manage Craft Village Data (Map Coordinates & Experience Info) | Admin | Must | Sprint 2 |
| `REQ_18` | Content Management (CMS) | Moderate Posts & Assign "Verified" Badge | Admin | Must | Sprint 2 |
| `REQ_19` | Content Management (CMS) | Handle Community Violation Reports | Admin | Should | Sprint 2 |
| `REQ_20` | Content Management (CMS) | View System Overview Dashboard | Admin | Should | Sprint 2 |

---

## 2. Detailed Requirements

### Epic 1: User & Account Management

#### `REQ_01` – Account Registration
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Member, Artisan
* **User Story:**
  * As a new user, I want to register an account using my email, full name, and password so that I can publish posts, comment, save craft villages, and create experience itineraries.
  * As an artisan, I want to register an account using my email, phone number, full name, password, craft village type, and upload an image of my business household registration certificate so that I can share posts, comment, and create articles (sharing thoughts, craft village stories, etc.).
* **Acceptance Criteria:**
  * **For Member:**
    1. User clicks the "Register" button on the navigation bar.
    2. System displays a form with Full Name, Email, Password, Confirm Password (with show/hide password toggle), and an option "I am a Craft Village Representative / Artisan" (if requesting verification).
    3. User enters valid information and clicks "Register".
    4. System checks for duplicate emails, hashes the password, and saves the record to the `users` table (default role: `Member`).
    5. System displays a registration success message and redirects to the login page.
  * **For Artisan:**
    1. User clicks the "Register" button on the navigation bar.
    2. System displays a form with Full Name, Email, Phone Number, Password, Confirm Password (with show/hide password toggle), Craft Village Type, the option "I am a Craft Village Representative / Artisan", and a file upload field for the business household registration certificate image.
    3. User enters valid information and clicks "Register".
    4. System checks for duplicate emails, hashes the password, and saves the record to the `users` table (default role: `Member`; flagged for Admin approval for Artisan verification).
    5. System displays a registration success message and redirects to the login page.

#### `REQ_02` – Login / Logout
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** All Users (Member, Artisan, Admin)
* **User Story:**
  * As a registered user, I want to log in with my email and password to access the system according to my permissions, and log out securely when finished.
* **Acceptance Criteria:**
  1. User clicks "Log in"; system displays the login form with Email and Password fields (with show/hide password toggle).
  2. User enters credentials and clicks "Log in".
  3. System validates the email, verifies the hashed password, and identifies the user's role in the `users` table.
  4. System redirects to the appropriate page (Homepage for Member/Artisan, Admin Dashboard for Admin); the top corner displays the username and a "Log out" button.
  5. Clicking "Log out" terminates the session/token and redirects to the homepage.

#### `REQ_03` – Manage Personal Profile
* **Priority:** Should | **Sprint:** Sprint 1 | **Role:** Member, Artisan
* **User Story:**
  * As a Member / Artisan, I want to view and update my avatar and bio, and review my published posts or saved craft villages.
* **Acceptance Criteria:**
  1. User accesses the "Personal Profile" page from the top-right corner.
  2. System displays basic info (Avatar, Name, Bio, "Verified Artisan" badge if applicable) along with 2 tabs: "My Posts" and "Saved".
  3. User can edit display name, avatar, and short bio, then click "Save Changes".
  4. System updates the database and displays a success message.

---

### Epic 2: Craft Village Map & Discovery

#### `REQ_04` – Search Craft Villages & Posts
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Guest, Member, Artisan
* **User Story:**
  * As a user, I want to search for craft villages and shared posts by keyword (village name, handicraft product, province/city) synchronized across both list and map views.
* **Acceptance Criteria:**
  1. User enters a keyword (e.g., "Thanh Ha Pottery", "Da Nang", "Conical Hat") into the search bar.
  2. System provides autocomplete suggestions for matching craft villages or posts.
  3. Upon submitting the search, system queries published data matching village name, province/city, or post title.
  4. Results synchronize across both List and Map views (keeping only matching markers); if no results are found, system suggests featured craft villages.

#### `REQ_05` – Filter Content by Region (North – Central – South) & Craft Type
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Guest, Member, Artisan
* **User Story:**
  * As a user, I want to filter craft villages and posts by Region (North, Central, South) and Craft Type (Pottery, Silk, Rattan & Bamboo, Woodwork, etc.) across both List and Map views.
* **Acceptance Criteria:**
  1. Display a filter bar containing Region (All / North / Central / South) and Craft Type.
  2. Users can combine multiple filter criteria simultaneously.
  3. When a Region is selected (e.g., Central), system filters both the post list and map markers simultaneously, and auto-pans/zooms the map to that region.
  4. Provide a "Clear Filters" button to restore the default full list.

#### `REQ_06` – View Interactive Cultural Craft Village Map
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Guest, Member, Artisan
* **User Story:**
  * As a user, I want to view an interactive map showing traditional craft villages nationwide and click on markers to preview details before navigating to the full detail page.
* **Acceptance Criteria:**
  1. Display a map of Vietnam with markers placed at the coordinates (Latitude, Longitude) of approved craft villages stored in the `craft_villages` table.
  2. Support smooth zooming and panning across the map.
  3. Clicking a marker opens a quick-info popup/drawer showing: Village Name, Region, Province/City, Thumbnail, Suggested Cost/Duration, and a "View Details" button.
  4. Clicking "View Details" navigates to the craft village's detail page.

#### `REQ_07` – View Craft Village Detail Page (Experience Info)
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Guest, Member, Artisan
* **User Story:**
  * As a user, I want to view complete details of a craft village (history, address, opening hours, hands-on activities, estimated cost, and community reviews) to prepare for my trip.
* **Acceptance Criteria:**
  1. Detail page displays: Cover Image, Village Name, "Verified" badge (if applicable), Address, Region, Opening Hours, Suggested Duration, Estimated Cost, and list of hands-on activities.
  2. Display quick-action buttons: "Plan Trip with AI" (opens AI Chatbot pre-loaded with this village's context) and "Save Village".
  3. Below the info, display community-shared posts and photos tagged with this village.
  4. Automatically increment the view count upon visit.

---

### Epic 3: Social Feed & Community Sharing

#### `REQ_08` – View Craft Village Social Feed
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Guest, Member, Artisan
* **User Story:**
  * As a user, I want to browse a social feed of articles, photos, and experience stories shared by the community and artisan representatives.
* **Acceptance Criteria:**
  1. Homepage displays a feed of published posts, sortable by Latest or Most Popular.
  2. Each post card shows: Author (with "Artisan" badge if applicable), Timestamp, Village & Region tags, Title, Photo/Video, Like count, and Comment count.
  3. Support smooth pagination or "Load more".
  4. Clicking a post opens its full content.

#### `REQ_09` – Create Experience Post with Proof / Source
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Member, Artisan
* **User Story:**
  * As a Member or Artisan, I want to create a post with photos/videos about a craft village and attach a reference/proof source to ensure accuracy during moderation.
* **Acceptance Criteria:**
  1. Logged-in user clicks "Create New Post" and fills in: Title, Related Craft Village (or propose a new village with Region), Content, and uploads Photos/Videos.
  2. Form includes a "Reference Source / Real-life Proof" field (on-site photos, interviewed artisan's name, or reference links) for Admin verification.
  3. Support "Save Draft" or "Publish / Submit".
  4. Validate inputs, save to the database, and display the post status in the user's profile.

#### `REQ_10` – Manage Posts (Post-Moderation)
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Member, Artisan
* **User Story:**
  * As a Member / Artisan, I want to view my list of posts (Draft, Published, Hidden) so that I can proactively edit or delete them when needed.
* **Acceptance Criteria:**
  1. In the "My Posts" section of the profile, display the user's posts with their status (`Draft` / `Published` / `Hidden - Removed for violation`).
  2. Allow users to edit the content and images of Draft or Published posts; saving edits to a Published post updates the feed directly (displaying an "Edited" label) without requiring Admin re-approval.
  3. If a post was hidden by an Admin due to a violation (from community reports), clearly display the reason to the author.
  4. Allow users to delete their own posts (with a confirmation modal before deletion).

#### `REQ_11` – Comment on Posts / Craft Villages
* **Priority:** Must | **Sprint:** Sprint 1 | **Role:** Member, Artisan
* **User Story:**
  * As a user, I want to write, edit, and delete comments under posts to ask for travel tips or contribute feedback.
* **Acceptance Criteria:**
  1. At the bottom of the post detail page, display the Comments section with total count, list of comments, and an input box.
  2. Logged-in users enter non-empty text (within character limit) and click "Send"; system saves to the `comments` table and displays it immediately.
  3. Guests can only read comments and see a "Log in to comment" prompt.
  4. Users can edit/delete their own comments; comments from other users display a "Report" button.

#### `REQ_12` – Like, Bookmark & Share Posts
* **Priority:** Should | **Sprint:** Sprint 1 | **Role:** Member, Artisan
* **User Story:**
  * As a user, I want to like, bookmark favorite posts/villages for later, and share links with friends.
* **Acceptance Criteria:**
  1. Each post displays 3 action buttons: Like, Bookmark, and Share.
  2. Toggling Like immediately updates the like count in the database; clicking Bookmark adds the post to the "Saved" tab in the user's profile.
  3. Clicking Share allows copying the link with a "Link copied" toast notification.
  4. Guests clicking Like/Bookmark are prompted to log in.

#### `REQ_13` – Report Inappropriate or Inaccurate Content / Comments
* **Priority:** Should | **Sprint:** Sprint 2 | **Role:** Member, Artisan
* **User Story:**
  * As a user, I want to report posts or comments containing inaccurate cultural information, spam, or inappropriate content for Admin review.
* **Acceptance Criteria:**
  1. Posts and comments from other users feature a "Report" button.
  2. Clicking it opens a modal with reasons: "Inaccurate craft village info", "Spam / Advertising", "Inappropriate language", "Copyright infringement", plus an optional note field.
  3. Clicking "Submit Report" saves the record to the `reports` table (`Pending` status) and shows a confirmation message.
  4. Prevent a single user from submitting duplicate reports for the same content.

---

### Epic 4: AI Trip Planner (Chatbot)

#### `REQ_14` – Chat with AI to Generate Craft Village Experience Itinerary
* **Priority:** Must | **Sprint:** Sprint 2 | **Role:** Member, Artisan
* **User Story:**
  * As a user, I want to enter my trip preferences (target village/region, duration, estimated budget) into the AI Chatbot to receive a realistic itinerary based on data in the Database.
* **Acceptance Criteria:**
  1. Display an "AI Trip Planner" chat widget on the main UI and a "Plan a trip here" button on each craft village detail page.
  2. Provide quick prompt templates (e.g., "Plan a 1-day trip to Thanh Ha Pottery Village", "Suggest 2 craft villages in Central Vietnam for the weekend").
  3. User submits a valid prompt (non-empty, within character limit); system displays a typing/loading indicator.
  4. Backend extracts keywords (village name/region/duration), queries the `craft_villages` table (address, opening hours, activities, cost), and sends the context to the AI Model API (or Mock AI API) to generate a time-blocked itinerary (Morning / Noon / Afternoon).
  5. Display the itinerary clearly with links to the village detail page; if the village is not in the database, respond politely and suggest available villages.

#### `REQ_15` – Continue Conversation & Save Experience Itinerary
* **Priority:** Should | **Sprint:** Sprint 2 | **Role:** Member, Artisan
* **User Story:**
  * As a user, I want to refine my itinerary by sending follow-up messages to the AI and save my favorite itineraries to my profile for real-world use.
* **Acceptance Criteria:**
  1. Save chat history by session in the database; for follow-up requests (e.g., "Change it to an afternoon-only trip"), send the last 3–5 messages to the AI API / Mock API to update the plan.
  2. Display a "Save this itinerary" button beneath each generated plan.
  3. Clicking save stores the itinerary under "My Itineraries" in the user's profile for viewing or deletion anytime.
  4. Ensure users can only access their own chat history and saved itineraries.

---

### Epic 5: Content Management (CMS)

#### `REQ_16` – Manage User Accounts & Grant Verified Artisan Badge
* **Priority:** Must | **Sprint:** Sprint 2 | **Role:** Admin
* **User Story:**
  * As an Admin, I want to manage user accounts, suspend violating accounts, and approve "Verified Artisan / Craft Village Representative" badges for valid applicants.
* **Acceptance Criteria:**
  1. The "User Management" page in CMS lists accounts with Email, Role (`Member` / `Artisan` / `Admin`), Status, and Created Date.
  2. Support searching by name/email and filtering by role.
  3. Admin can review uploaded business household registration certificates, approve upgrades to `Artisan (Verified)`, or lock/unlock violating accounts.
  4. Prevent Admins from locking or deleting their own accounts.

#### `REQ_17` – Manage Craft Village Data (Map Coordinates & Experience Info)
* **Priority:** Must | **Sprint:** Sprint 2 | **Role:** Admin
* **User Story:**
  * As an Admin, I want to add, edit, and hide craft village profiles (map coordinates, region, opening hours, activities, costs) to provide accurate data for the Map and AI Trip Planner.
* **Acceptance Criteria:**
  1. The "Craft Village Management" section in CMS allows adding/editing/hiding villages with fields: Name, Region (North/Central/South), Craft Type, Province/City, Coordinates (Lat/Long), Opening Hours, Estimated Cost, Activities, and Cover Image.
  2. Validate coordinates and required fields before saving.
  3. Saved data syncs immediately to the Interactive Map (`REQ_06`) and serves as the data source for the AI Chatbot (`REQ_14`).
  4. Support soft delete (hiding) instead of hard deletion if community posts are linked to the village.

#### `REQ_18` – Moderate Posts & Assign "Verified" Badge
* **Priority:** Must | **Sprint:** Sprint 2 | **Role:** Admin
* **User Story:**
  * As an Admin, I want to review community posts based on their proof sources, assign a "Verified" badge after cross-checking with artisans, or hide violating posts with a reason.
* **Acceptance Criteria:**
  1. The "Post Moderation" section lists posts along with the proof/reference sources provided by the authors.
  2. Admin reviews full content, images, and proof sources.
  3. Admin can toggle the "Verified Info" badge on accurate posts.
  4. When hiding/rejecting a post, Admin must enter a reason so the author can view it in "My Posts".

#### `REQ_19` – Handle Community Violation Reports
* **Priority:** Should | **Sprint:** Sprint 2 | **Role:** Admin
* **User Story:**
  * As an Admin, I want to review and resolve reports of inaccurate or violating posts/comments to maintain community quality.
* **Acceptance Criteria:**
  1. The "Report Management" section lists reports with Target Type (Post / Comment), Reason, Reporter, and Status (`Pending` / `Resolved` / `Dismissed`).
  2. Admin views the reported content directly and chooses to either Hide/Remove the content or Dismiss the report.
  3. System updates the report status immediately and hides violating content from the public UI.

#### `REQ_20` – View System Overview Dashboard
* **Priority:** Should | **Sprint:** Sprint 2 | **Role:** Admin
* **User Story:**
  * As an Admin, I want to view an overview dashboard of craft villages, posts, users, and pending reports to monitor platform operations.
* **Acceptance Criteria:**
  1. CMS Dashboard displays key metrics: Total Craft Villages (broken down by North – Central – South), Total Users, Total Posts (Published / Hidden), and Pending Reports.
  2. Display Top 5 most-viewed and most-shared craft villages.
  3. Metrics automatically refresh from the database on page load.