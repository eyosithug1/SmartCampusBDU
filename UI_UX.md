# SmartCampus BDU — UI/UX Design Specification

> **Source:** Extracted and specified from the 35 design mockups saved in [`docs/ui-ux/`](docs/ui-ux/) (desktop artboards at `2560px` wide / `@2x` of `1280px` viewport; mobile artboards at `780px` wide / `@2x` of `390px` viewport).

---

## 1. Product Overview & Design Philosophy

**SmartCampus BDU** (*Bahir Dar University · Institute of Technology / Poly Campus*) is a unified, role-based campus services portal covering four student-facing services and six staff/administrative portals:

1. **Graduation Clearance** — Sequential multi-office online clearance ending in a QR-verified PDF certificate.
2. **Non-Cafe Stipend** — Semester registration with document verification, manual office entry helpers, CSV export, and missing-payment reporting.
3. **Dorm Repair** — Photo-backed issue reporting with a live elapsed timer, technician assignment, call-student workflow, and student confirmation/rating.
4. **Campus Map & BDU Assistant** — Interactive campus map with category filters and walking directions, paired with a document-grounded RAG assistant (*BDU Student Handbook*, *Academic calendar*, *Dormitory rules*).

### Core UX Principles Visible Across Screens
- **Role-scoped visibility:** Every user signs in through a single portal; their role determines which navigation items and pages exist (*"Your role decides which pages you see."*).
- **Operational clarity over visual noise:** High-contrast light surfaces (`#F4F6F9` canvas, `#FFFFFF` cards) for daily work, paired with a deep BDU navy sidebar (`#0B2A4A`) for staff/admin focus.
- **Zero-ambiguity status communication:** Every request, document, office step, and system service uses standardized dot-prefixed pill badges and vertical steppers.
- **Field & low-connectivity readiness:** Mobile-first layouts for students and technicians (`Phone *.png`), direct `Call` buttons with phone numbers, and an explicit offline read-only banner.
- **Human-in-the-loop safeguards:** Explicit notices where automation stops (e.g., *"No bank connection. The system never sends money. The office checks the file before using it."*) and tamper-evident hash-chained audit logs.

---

## 2. Design System & Visual Tokens

### 2.1 Color Palette (Sampled from Design Assets)

| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--bg-canvas` | `#F4F6F9` | Main application background across student & admin workspaces |
| `--bg-surface` | `#FFFFFF` | Cards, tables, top header bar, modals, detail panels |
| `--bg-subtle` | `#F8FAFC` / `#F0F2F6` | Secondary surfaces, readonly inputs, photo placeholders, table hover |
| `--bg-row-selected` | `#F0F7FE` | Selected table/list row highlight in split-view queues |
| `--brand-primary` | `#12508A` | Primary CTA buttons, progress rings, chart strokes, active user bubbles |
| `--brand-sidebar` | `#0B2A4A` | Staff & admin left navigation sidebar background |
| `--brand-sidebar-active` | `#19436A` | Active navigation item pill in the dark sidebar |
| `--brand-hero-gradient` | `#12508A` → `#0D3760` | Sign-in left panel deep BDU blue gradient |
| `--accent-gold` | `#D99B00` *(approx. BDU gold)* | Active top-nav bottom border indicator & certificate inner frame |
| `--text-primary` | `#14253A` | Headings, primary labels, table titles |
| `--text-secondary` | `#41536A` / `#5B6B7F` | Subtitles, metadata, timestamps, muted descriptions |
| `--border-default` | `#E2E8F0` / `#E5E9F0` | Card outlines, input borders, table dividers |
| `--status-success-bg` | `#E4F5EC` | Cleared, Approved, Entered, Resolved, Active, Operational, Indexed, Open (map) |
| `--status-success-fg` | `#14704A` | Success pill text & leading dot |
| `--status-info-bg` | `#E3F1FC` | In progress, Under review, Assigned, Role pills |
| `--status-info-fg` | `#12508A` | Info pill text & leading dot |
| `--status-warning-bg` | `#FFF1CC` | Pending, To enter, Processing, No permission badge, 2 actions badge |
| `--status-warning-fg` | `#8A5A00` | Warning pill text & leading dot |
| `--status-banner-warn` | `#FFF8E1` | Offline alert banner & Non-cafe re-upload alert banner |
| `--status-danger-bg` | `#FDE8E6` | Rejected, Re-upload, Upload again, Disabled, No answer, Error, 3 new |
| `--status-danger-fg` | `#B42318` | Danger pill text, critical alert text, overdue timer highlight (`2d 02h`, `1d 06h`) |
| `--avatar-green` | `#2E9E6B` | Initials avatar (e.g., `HT`, `AM`, `DM`) |

### 2.2 Typography & Hierarchy
- **Font Family:** Clean geometric/humanist sans-serif (e.g., *Inter* / system sans) with Ethiopic fallback (`አማርኛ` toggle on Sign-in and Profile).
- **Monospace:** Used for tamper-evident audit log entry hashes (e.g., `a91f3c`, `7be204`).
- **Tabular Figures:** Applied to live timers (`1d 06h 12m`), KPIs (`12,480`, `4.3 / 5`), student/staff IDs (`BDU1401234`, `BDU-S-0021`), and bank account numbers (`1000 3412 7788 5`).
- **Type Scale:**
  - Page Title: `24–28px` Bold (`#14253A`) with `13–14px` muted subtitle underneath.
  - Hero Headline (Landing / Sign-in): `40–48px` Bold.
  - KPI Metric: `28–36px` Bold (live timer on mobile hero banner scales larger for glanceability).
  - Section / Card Title: `16–18px` SemiBold.
  - Table Header: `11–12px` Uppercase SemiBold, wide letter-spacing, `#5B6B7F`.
  - Body / Form Labels: `13–14px` Regular/Medium.

### 2.3 Elevation, Radius & Spacing
- **Card Radius:** `12–16px` (`rounded-xl`), `1px solid #E5E9F0` border, subtle soft shadow (`0 1px 3px rgba(20, 37, 58, 0.04)`).
- **Buttons & Inputs:** `8–10px` radius, generous vertical touch targets (`40–48px` height).
- **Status Pills:** Full pill (`9999px` radius), compact padding, `6px` leading status dot + label.
- **Grid Spacing:** `16–24px` gutters between cards and split panels; `24–32px` page padding on desktop, `16px` on mobile.

---

## 3. Application Shells & Navigation Patterns

### Shell 1: Public & Authentication
- **Public Landing (`Landing page (public).png`):** Top white bar with BDU crest + `SmartCampus BDU / Bahir Dar University`, links (`Services`, `Campus map`, `Ask BDU`), and primary `Sign in` button.
- **Sign In (`Sign in.png`):** 50/50 split screen on desktop — left BDU navy/blue hero panel, right clean white form card with `English · አማርኛ` switcher top-right.

### Shell 2: Student Portal (Desktop Top-Nav + Mobile Bottom-Tab)
- **Desktop Top Bar (`64–72px`):**
  - Left: BDU crest + `SmartCampus BDU` / `Bahir Dar University`.
  - Center Horizontal Tabs (active tab has bottom gold indicator bar):
    1. `Home`
    2. `Campus map`
    3. `Assistant`
    4. `Clearance`
    5. `Non-cafe`
    6. `Dorm repair`
  - Right: Notification bell with unread red badge (`3`), green initials avatar (`HT`), user name (`Hana Tesfaye`) + role subtitle (`Student`).
- **Mobile Shell (`780px` / `390px` viewport):**
  - Top Header: BDU crest + screen title (`SmartCampus BDU`, `Campus map`, `BDU Assistant`, `Clearance`, `Report a problem`) + notification bell on right.
  - Sticky Bottom Tab Bar (4 tabs): `Home`, `Map`, `Assistant`, `Me` (Clearance, Non-cafe, Dorm repair, and Profile are reached via Home quick-action cards or `Me`).

### Shell 3: Staff, Technician & Admin Workspace
- **Fixed Left Sidebar (`~240px`, `#0B2A4A`):**
  - Top Brand Block: BDU crest + `SmartCampus BDU` + Role subtitle (e.g., `Technician`, `Maintenance admin`, `Library officer`, `Clearance admin`, `Non-cafe office`, `Map and assistant admin`, `Super admin`).
  - Role-specific navigation links with outline icons (active link in `#19436A` rounded pill).
  - Bottom User Footer: Initials avatar + Full name + Role title.
- **Main Content Area:**
  - Page Header: Title + concise subtitle on left; secondary action button (e.g., `Export`, `Export log`) on right.
  - Technician Mobile Exception (`Phone technician job.png`): Uses the mobile single-column shell with top bar (`Job #1042` + bell) and fixed bottom action bar (`Call student`, `Start work`, `Mark as fixed`).

---

## 4. Role & Permission Matrix

Observed directly from `Super admin users and roles.png` (*"What each role can do"*):

| Feature | Student | Technician | Maint. Admin | Clearance | Non-Cafe | Super Admin |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Use map and assistant** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Report dorm problems** | ✓ | — | — | — | — | — |
| **Assign and fix reports** | — | Fix | Assign | — | — | ✓ |
| **Approve clearance** | — | — | — | ✓ | — | ✓ |
| **Enter stipend data** | — | — | — | — | ✓ | ✓ |
| **Manage users, view audit log** | — | — | — | — | — | ✓ |

*(Note: `Map and assistant admin` is an additional specialized staff role shown in `Map and assistant admin.png` managing campus places, knowledge documents, and assistant analytics.)*

---

## 5. Screen-by-Screen UI/UX Specifications (All 35 Screens)

### A. Public & Authentication (2 Screens)

1. **Public Landing Page — [Landing page (public).png](docs/ui-ux/Landing%20page%20(public).png)**
   - **Hero Left:** Pill badge (`Bahir Dar University · Institute of Technology`), headline *"Everything you need at BDU, in one place"*, subtitle, inline search/ask bar (`Ask: where is the registrar office?` + `Ask BDU` button), and 3 quick-prompt chips (`Where is the library?`, `How does clearance work?`, `Report a dorm problem`).
   - **Hero Right:** Live preview card of the Poly Campus map showing building blocks (`Block 4`, `Block 7`, `IT Faculty`, `Library`, `Cafeteria`, `Registrar`, `Admin`, `Finance`, `Clinic`, `Workshops`) and a dotted walking path from Cafeteria to Library.
   - **4 Service Cards:** `Graduation clearance`, `Non-cafe stipend`, `Dorm repair`, `Campus map` — each with icon badge, 2-line plain-language summary, and `Sign in to use` link.
   - **Bottom 3-Step Strip:** `1. Sign in` → `2. Choose a service` → `3. Follow every step`.

2. **Sign In — [Sign in.png](docs/ui-ux/Sign%20in.png)**
   - **Left Panel:** BDU crest + motto (*"Wisdom at the source of the Blue Nile"*), headline *"One portal for clearance, stipend, dorm repair and campus life"*, 3 feature bullets with icons, footer *"SmartCampus BDU · Institute of Technology"*.
   - **Right Panel:** Language toggle (`English · አማርኛ`), *"Welcome back"* heading, note that staff and technicians use the same page, `University ID` input (`BDU1401234`), `Password` input with show/hide eye icon, `Keep me signed in` toggle switch, `Forgot password?` link, full-width `Sign in` button, and ICT office help callout box.

---

### B. Student Portal — Desktop & Mobile (17 Screens)

3. **Student Home (Desktop) — [Student home.png](docs/ui-ux/Student%20home.png)**
   - **Header:** Greeting (*"Good afternoon, Hana"*), date + program (`Monday, 30 November 2026 · Information Systems, Year 4`), `Ask the assistant` button.
   - **4 Summary KPI Cards:**
     - `Graduation clearance`: `50%` circular ring (`3 of 6 offices cleared`, pill `In progress`).
     - `Non-cafe stipend`: submission summary + `View registration` link (pill `Under review`).
     - `Dorm repair #1042`: live timer `1d 06h 12m`, `Leaking tap · Block 4, Room 212` (pill `In progress`).
     - `Notifications`: latest alert summary + `Open notifications` link (pill `3 new`).
   - **Main 2-Column Body:**
     - Left (`What to do next` · `2 actions` pill): Actionable list items with icon, title, reason, and right CTA (`Resubmit`, `Track report`, `View`).
     - Right: `Ask the BDU Assistant` quick input + topic chips (`Clearance steps`, `Find the library`, `Stipend help`), stacked above `Announcements` (`Clearance period is open`, `Dorm maintenance hours`).

4. **Student Home (Mobile) — [Phone home.png](docs/ui-ux/Phone%20home.png)**
   - Greeting + date, inline `Ask the BDU Assistant` search bar.
   - 2×2 quick-tile grid (`Dorm repair · 1 active report`, `Clearance · 3 of 6 cleared`, `Non-cafe · Under review`, `Campus map · Find a place`).
   - Highlighted dark-blue active timer card (`Dorm report #1042`, `1d 06h 12m`, `Technician is working on it`).
   - Tappable coral/red alert banner (`Dormitory rejected your clearance. Tap to fix.`).

5. **Campus Map (Desktop) — [Campus map.png](docs/ui-ux/Campus%20map.png)**
   - Subtitle: `Poly campus · Find a block, office or dorm`.
   - **Left Sidebar (`~340px`):** `Search the campus` input, filter chips (`All`, `Dorms`, `Library`, `Cafe`, `Offices`), scrollable place cards with category icon, name, type, walking time (`Main Library · Library · 6 min walk`), and direction arrow icon.
   - **Right Interactive Map Canvas:** Clean vector/tile map of Poly campus blocks + green areas + Blue Nile/water edge at bottom, highlighted selected pin (gold marker on Library, blue dot on user location at Cafeteria), and floating bottom-left place card (`Main Library`, `Open` badge, `Library · open 8:00 to 17:00 · 6 min walk`, `Get directions` CTA).

6. **Campus Map (Mobile) — [Phone map.png](docs/ui-ux/Phone%20map.png)**
   - Full-width search bar (`Search a building or office`), horizontal filter chips (`All`, `Dorms`, `Library`, `Cafe`), interactive map canvas, and docked bottom sheet card with `Open` badge, walking estimate (`6 min walk · 390 m`), and full-width `Start directions` button.

7. **Campus Map Directions (Desktop) — [Student map directions.png](docs/ui-ux/Student%20map%20directions.png)**
   - Header: `Directions to Main Library` + `Walking · based on campus paths` + `Share route` button.
   - **Left Panel:** Origin (`Your location`) & Destination (`Main Library`) inputs, blue-tinted total summary (`6 min · 390 m`), and step-by-step turn list with distances (`Head north from your location · 120 m`, `Turn right at the cafeteria · 180 m`, `Continue past the registrar office · 90 m`, `Arrive at Main Library`).
   - **Right Panel:** Map showing dotted navy walking path between origin and destination.

8. **BDU Assistant (Desktop) — [BDU Assistant.png](docs/ui-ux/BDU%20Assistant.png)**
   - **Left History Panel:** `History` header + `+ New` button, conversation threads with relative dates (`How do I start clearance? · Today`, `Stipend payment missing · Yesterday`, `Where is the library? · 24 Nov`).
   - **Right Chat Panel:** `BDU Assistant · Answers from official BDU documents` header, right-aligned dark-blue student bubbles, left-aligned white assistant cards featuring:
     - Source citation pill (e.g., `Source: BDU Student Handbook, p. 42`) + thumbs/check-cross feedback (`Was this helpful? ✓ ×`).
     - Actionable deep-link buttons inside answers (e.g., `Open directions`).
   - Bottom prompt suggestion chips (`Registrar deadlines`, `Stipend help`, `Report a dorm problem`) + `Ask anything about BDU` input + `Send` button.

9. **BDU Assistant (Mobile) — [Phone assistant.png](docs/ui-ux/Phone%20assistant.png)**
   - Single-column chat feed preserving source citations, inline `Open directions` action button, horizontal suggestion chips, and bottom message composer above the mobile tab bar.

10. **Graduation Clearance (Desktop) — [Clearance (student).png](docs/ui-ux/Clearance%20(student).png)**
    - Page header + `Academic year 2026/27 · Information Systems · Year 4` + top-right `In progress` pill.
    - **Left Sequential Office List (6 Steps):**
      1. `Department` — Officer + date, `Cleared` (green check)
      2. `Library` — Officer + date, `Cleared` (green check)
      3. `Dormitory` — Officer + date, `Rejected` (red X) + inline `Resubmit` button + tinted red reason box (`Reason: Room key not returned. Return it to the dormitory office.`)
      4. `Cafeteria` — Officer + `Pending since 7 Nov`, `Pending` (amber clock)
      5. `Finance` — Officer + `Not started`, `Waiting` (lock icon)
      6. `Registrar` — `Registrar office · Opens after the others clear`, `Locked`
    - **Right Sidebar:** `50%` progress ring (`3 of 6 offices cleared`), `Clearance certificate` card (locked state with disabled `Download certificate` button until all offices clear), and assistant prompt card (`Not sure what an office needs? Ask the assistant.`).

11. **Graduation Clearance (Mobile) — [Phone clearance.png](docs/ui-ux/Phone%20clearance.png)**
    - Compact `50%` progress ring card at top, stacked office status rows (`Cleared`, `Rejected`, `Pending`, `Waiting`, `Locked`), prominent pink rejection resolution card with `Resubmit` button, and `Download certificate` button.

12. **Student Clearance Certificate — [Student clearance certificate.png](docs/ui-ux/Student%20clearance%20certificate.png)**
    - Header `Clearance certificate · All six offices have cleared you` with `Print` and `Download PDF` buttons.
    - Centered printable certificate framed with outer navy & inner gold border: BDU crest, `BAHIR DAR UNIVERSITY / Graduation Clearance Certificate`, student attestation statement (*"This certifies that Hana Tesfaye Mengistu (ID BDU1401234), Department of Information Systems, has been cleared by every office listed below."*), 6-row table of offices/officers/clearance dates, Certificate ID (`BDU-CLR-2026-004217`), issue date, and QR verification block.

13. **Non-Cafe Stipend (Student Overview & Missing Payment) — [Non-cafe (student).png](docs/ui-ux/Non-cafe%20(student).png)**
    - Header `Non-cafe stipend · Semester 1, 2026/27` + `Under review` pill.
    - **Left Column:**
      - `Your registration` card: Full name, Student ID, Department/Year, Bank and account (`Commercial Bank of Ethiopia · 1000 3412 7788 5`), and 3 document cards (`ID copy`, `Bank book`, `Semester slip`) each showing `Received` pill.
      - `Progress` stepper card: `Submitted` → `Under review by the non-cafe office` → `Entered in the office system`.
    - **Right Column:**
      - `Did not receive this month's payment?` form: `Month` dropdown (`November 2026`), `Note` textarea, `Send report` CTA.
      - `Your reports` history card: `October 2026` (`Resolved` pill) + office reply inline.

14. **Non-Cafe Document Re-Upload — [Student non-cafe re-upload.png](docs/ui-ux/Student%20non-cafe%20re-upload.png)**
    - Top yellow warning banner: *"One document needs to be uploaded again — The bank book photo is not readable. Please take a clear photo of the page with your account number. Message from Woro Selamawit, non-cafe office · 27 Nov"*.
    - Document checklist highlighting `Bank book` with `Upload again` red pill (while `ID copy` and `Semester slip` remain `Accepted`), dashed drag-and-drop file uploader (`JPG or PNG up to 5 MB`), and `Send to the office again` CTA. Right card displays `Your details` with `Edit details` button.

15. **Dorm Repair (Desktop) — [Dorm report.png](docs/ui-ux/Dorm%20report.png)**
    - Sub-tabs: `New report` | `My reports (3)`.
    - **Left Card (`Report a problem`):** `Student ID` (readonly), `Phone number`, `Dorm building` dropdown, `Room number`, `Problem type` dropdown (`Plumbing`), `How urgent is it?` dropdown (`Needs attention soon`), `Describe the problem` textarea, `Photos` thumbnails + `+ Add` dashed tile, phone note (*"The technician will call you on this number."*), and `Submit report` button.
    - **Right Card (`Your active report #1042`):** Live elapsed timer `1d 06h 12m` + note (*"The timer stops when the technician marks the problem fixed."*), 5-stage vertical timeline (`Submitted` → `Assigned to Girma Worku` → `Technician is working on it` → `Fixed` → `You confirm and rate`), and assigned technician footer card with `Call` button.

16. **Dorm Repair (Mobile) — [Dorm report (phone).png](docs/ui-ux/Dorm%20report%20(phone).png)**
    - Top solid navy active report timer banner (`Report #1042 · open for 1d 06h 12m · Assigned to Girma Worku`), followed by the vertical report form (`Student ID`, `Phone number`, `Building` + `Room` side-by-side, `Describe the problem`, photo tiles, `Submit report`).

17. **Student Notifications — [Student notifications.png](docs/ui-ux/Student%20notifications.png)**
    - Header `Notifications` + `Mark all as read` button.
    - Filter tabs: `All`, `Dorm repair`, `Clearance`, `Non-cafe`, `Assistant`.
    - Grouped feed (`TODAY`, `EARLIER`) with service-tinted icon squares, title, body, timestamp, and unread blue dot indicator.

18. **Student Profile & Settings — [Student profile and settings.png](docs/ui-ux/Student%20profile%20and%20settings.png)**
    - Left sub-navigation (`Profile`, `Security`, `Notifications`, `Language`).
    - Right stacked cards:
      - **Profile:** Avatar + `Change photo`, readonly `Department` & `Year` with registrar note (*"Department and year come from university records. Contact the registrar to change them."*), editable `Phone number` & `Email (optional)`, `Save changes`.
      - **Password:** `Current password`, `New password`, `Confirm new password`, `Change password` button.
      - **Preferences:** `Language` dropdown (`English` / Amharic) and toggle switches (`Dorm repair updates`, `Clearance updates`, `Non-cafe updates`).

---

### C. Technician Portal (2 Screens)

19. **Technician Workspace (Desktop) — [Technician.png](docs/ui-ux/Technician.png)**
    - Sidebar: `My jobs`, `Completed`.
    - Header: `My jobs` · `Girma Worku · Plumber · 2 open`.
    - **Middle Job List:** Selectable job cards showing `#ID Title`, building/room/student, status pill (`In progress`, `Assigned`), and large tabular elapsed timer (`1d 06h 12m`, `0d 02h 40m`).
    - **Right Job Inspector:** Report title, location, `Open for` timer, student-uploaded photos side-by-side, problem description, student bar (`Hana Tesfaye · BDU1401234 · 0911 23 45 67` + `Call student` button), `Work note` textarea, and dual actions: primary `Mark as fixed` + secondary `Need parts`.

20. **Technician Job View (Mobile) — [Phone technician job.png](docs/ui-ux/Phone%20technician%20job.png)**
    - Top bar (`Job #1042` + bell), full-width navy elapsed timer hero (`Open for 1d 06h 12m`), full-width student photo preview, issue details card (`Block 4 · Room 212`, `Plumbing` pill, description, student ID & phone), and sticky bottom footer with `Call student` (full-width primary) and `Start work` / `Mark as fixed` side-by-side buttons.

---

### D. Maintenance Admin Portal (3 Screens + `Technicians` Route)

21. **Maintenance Overview — [Maintenance overview.png](docs/ui-ux/Maintenance%20overview.png)**
    - Sidebar: `Overview`, `Reports`, `Technicians`, `Ratings`. Header includes `Export` button.
    - **4 KPI Cards:** `Open reports` (`18 · 4 are new`), `Not yet assigned` (`2 · oldest waiting 2d`), `Average fix time` (`1d 04h · last 30 days`), `Average rating` (`4.3 / 5 · 97 reviews`).
    - **Middle Row:** `Reports per week` area line chart + `Open by building` horizontal progress bars (`Block 2: 4`, `Block 4: 8`, `Block 5: 2`, `Block 7: 4`).
    - **Bottom Row:** `Technician workload` list (`2 open`, `1 open`, `3 open`) + `Oldest open reports` table with red-highlighted aging timers (`2d 02h`, `1d 06h`).

22. **Maintenance Reports Queue — [Maintenance admin.png](docs/ui-ux/Maintenance%20admin.png)**
    - Header: `Dorm reports · 18 open · 2 not yet assigned` + `Export`.
    - Status tabs: `All (18)`, `New (4)`, `Assigned (5)`, `In progress (3)`, `Fixed (6)`.
    - Filters: `Search ID, student or room`, `All buildings`, `All types`.
    - **Split View:** Table on left (`REPORT`, `STUDENT`, `ISSUE`, `OPEN FOR`, `STATUS`, `TECHNICIAN`) + Right assignment inspector for selected report (`#1039`) showing photos, description, student contact + `Call`, selectable technician radio/card list with live open-job counts (`Girma Worku · Plumber · 2 open`, `Mulu Assefa · Electrician · 1 open`, `Tadesse Bekele · Carpenter · 3 open`), `Note for technician (optional)`, and `Assign <Technician>` CTA.

23. **Maintenance Ratings & Comments — [Maintenance ratings.png](docs/ui-ux/Maintenance%20ratings.png)**
    - **4 KPI Cards:** `Average rating` (`4.3 / 5`), `Confirmed fixed` (`128 this semester`), `Reopened` (`3 · students said it was not fixed`), `Average fix time` (`1d 04h`).
    - **Lower Split:** `Rating breakdown` (5★ to 1★ horizontal bar percentages) + review table (`REPORT`, `STUDENT`, `TECHNICIAN`, `RATING` 5-star icons, `COMMENT`, `DATE`).
    - *(Sidebar also links to `Technicians` management view.)*

---

### E. Clearance Officer & Admin Portal (2 Screens + `Student history` Route)

24. **Clearance Requests (Officer View) — [Clearance admin.png](docs/ui-ux/Clearance%20admin.png)**
    - Sidebar: `Requests`, `Student history`, `Offices and order`. Header shows officer name & pending count (`Ato Tadesse Alemu · 14 pending`) + `Export`.
    - Tabs: `Pending (14)`, `Approved (96)`, `Rejected (7)`.
    - **Split View:** Student requests table (`STUDENT`, `DEPARTMENT`, `REQUESTED`, `STATUS`) + Right decision drawer showing student info, office-specific pre-checks (`All borrowed books returned · Yes`, `No unpaid fines · Yes`), `Other offices` sequence timeline, `Reason if rejecting` dropdown, `Approve clearance` primary button, and `Reject with reason` secondary danger-outline button.

25. **Clearance Office Setup (Clearance Admin) — [Clearance office setup.png](docs/ui-ux/Clearance%20office%20setup.png)**
    - `Clearance offices` reorderable table (drag handle `::`, `#`, `OFFICE`, `OFFICER IN CHARGE`, `REQUIRED`, `REMIND AFTER` e.g. `3 days` / `5 days`) + `+ Add office` button.
    - **Bottom Split:**
      - `Rules` card with toggles: `Registrar clears last`, `Student can resubmit after a rejection`, `Send certificate by notification`.
      - `Rejection reasons` card with `+ Add` and per-reason `Edit` links (`Library book not returned`, `Unpaid fee`, `Room key not returned`, `Missing signature or document`).
    - Bottom-left `Save changes` CTA.

---

### F. Non-Cafe Office Portal (3 Screens)

26. **Stipend Registrations — [Non-cafe admin.png](docs/ui-ux/Non-cafe%20admin.png)**
    - Sidebar: `Registrations`, `Missing payments`, `Export and settings`. Header: `Stipend registrations · Semester 1, 2026/27 · 318 still to enter` + `Export`.
    - Filters: `Search name or ID`, `Department`, `Year`, `Status` (`To enter`, `Entered`, `Re-upload`).
    - **Split View ("Type into the computer" workflow):**
      - Left queue table (`STUDENT`, `DEPARTMENT`, `YEAR`, `SUBMITTED`, `STATUS`).
      - Right entry assistant panel (`1 of 24` counter): Stacked fields (`Full name`, `Student ID`, `Department · Year`, `Bank`, `Account number`) each paired with a dedicated `Copy` button; 3 quick document preview chips (`ID copy`, `Bank book`, `Slip`); primary `Mark as entered, next student` button; secondary `Ask student to re-upload` button.

27. **Missing Payment Reports — [Missing payment reports.png](docs/ui-ux/Missing%20payment%20reports.png)**
    - Tabs: `Open (2)` | `Resolved (31)`.
    - **Split View:** Left report table (`STUDENT`, `MONTH`, `REPORTED`, `STATUS`) + Right resolution panel showing student note, verified registration & CBE account badge (`Entered`), `Reply template` selector (`Payment sent, please check your account`), editable `Reply to student` textarea, and `Send reply and mark resolved` CTA.

28. **Export and Settings — [Non-cafe export and settings.png](docs/ui-ux/Non-cafe%20export%20and%20settings.png)**
    - **Top Split:**
      - `Registration window`: `Semester` selector, `Opens` / `Closes` dates, `Accept new registrations` toggle, `Save window`.
      - `Export CSV`: `Department`, `Year`, `Status` filters, column list preview (`name, student ID, department, year, bank, account number, status`), `Export CSV` CTA, and explicit safeguard alert: *"No bank connection. The system never sends money. The office checks the file before using it."*
    - **Bottom Card (`Past exports`):** Audit table (`DATE`, `EXPORTED BY`, `FILTER`, `ROWS`).

---

### G. Map & Assistant Admin Portal (3 Screens + `Knowledge documents` Route)

29. **Map Places List — [Map and assistant admin.png](docs/ui-ux/Map%20and%20assistant%20admin.png)**
    - Sidebar: `Places`, `Knowledge documents`, `Assistant analytics`.
    - Search + category filter + `+ Add place` CTA, followed by places table (`PLACE`, `CATEGORY` badge, `LOCATION`, `HOURS`, `UPDATED`, `Edit`).

30. **Edit Place — [Map admin edit place.png](docs/ui-ux/Map%20admin%20edit%20place.png)**
    - **Left Form:** `Name`, `Category` dropdown, `Block or building`, `Description`, `Opening hours`, dashed `Add a photo of the building` dropzone, `Save place` + `Delete` buttons.
    - **Right Map Picker:** Interactive campus map (`Click the map to move the pin, or type the coordinates`) + `Latitude` & `Longitude` inputs (`11.5964`, `37.3957`). Subtitle notes: *"Changes appear on the student map right away."*

31. **Assistant Analytics — [Assistant admin analytics.png](docs/ui-ux/Assistant%20admin%20analytics.png)**
    - **4 KPI Cards (`Last 7 days`):** `Questions` (`412 · +18% vs last week`), `Answered from documents` (`91% · 375 questions`), `Unanswered` (`37 · need an answer`), `Marked helpful` (`84% · of rated answers`).
    - **Middle Split:** `Top questions` table (`QUESTION`, `ASKED`, `RESULT` `Answered` / `No answer`) + `Needs an answer (37)` action list with per-question `Add answer` buttons.
    - **Bottom Card (`Knowledge health`):** `Re-index all` button + document index table (`DOCUMENT`, `CHUNKS`, `LAST INDEXED`, `STATUS` `Indexed` / `Processing`).

---

### H. Super Admin Portal (3 Screens)

32. **System Overview — [Super admin overview.png](docs/ui-ux/Super%20admin%20overview.png)**
    - Sidebar: `Overview`, `Users and roles`, `Audit log`.
    - **4 KPI Cards:** `Registered students` (`12,480`), `Open dorm reports` (`18`), `Pending clearances` (`96`), `Stipend to enter` (`318`).
    - **Middle Split:** `Activity per week` area line chart + `System health` status card (`Web application`, `PostgreSQL database`, `Vector index (assistant)`, `Last backup · Today 02:00` — all green `Operational`).
    - **Bottom Card (`Recent activity`):** Cross-module chronological feed with actor avatar initials, action description, and relative timestamp.

33. **Users and Roles — [Super admin users and roles.png](docs/ui-ux/Super%20admin%20users%20and%20roles.png)**
    - Search + role filter + `+ Add staff user` button.
    - Staff directory table (`USER` + dept, `STAFF ID`, `ROLE` badge, `STATUS` `Active` / `Disabled`, `LAST ACTIVE`).
    - `What each role can do` reference matrix below (see Section 4).

34. **Tamper-Evident Audit Log — [Super admin audit log.png](docs/ui-ux/Super%20admin%20audit%20log.png)**
    - Header `Audit log · Every important action, in order` + `Export log` button.
    - Top green verification banner: *"Chain verified — 12,480 entries checked. Each entry stores a hash of the one before it, so any change to history would be detected."*
    - Filters: `Search user or record`, `All modules`, `Last 7 days`.
    - Append-only table (`TIME`, `USER`, `ROLE`, `ACTION`, `RECORD`, `ENTRY HASH` monospace) + footer disclaimer: *"Entries are append-only and cannot be edited or deleted."*

---

### I. Global System States (1 Screen)

35. **System States — [System states.png](docs/ui-ux/System%20states.png)**
    Defines the 7 standard feedback and resilience patterns used across the application:
    1. **Empty:** Icon + *"No reports yet"* + helper text + primary action (`Report a problem`).
    2. **Loading:** `Loading` pill + circular/bar skeleton placeholders (`#E6EAF1` / `#EEF1F5`).
    3. **Error:** Red warning triangle + *"We could not load this page"* + `Try again` button.
    4. **Success:** Green check + *"Report submitted"* + next-step confirmation + `View my report`.
    5. **No Permission:** Amber lock + *"This page is for staff only"* + `Go to home`.
    6. **Not Found:** Magnifying glass + *"We could not find that page"* + `Go to home`.
    7. **Offline Banner:** Full-width `#FFF8E1` banner at bottom/top: *"You are offline. You can read pages you opened, but you cannot submit until you reconnect."*
