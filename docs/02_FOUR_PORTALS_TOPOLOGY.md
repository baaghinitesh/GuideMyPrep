# 02 — Guide My Prep PLATFORM FOUR-PORTAL TOPOLOGY SPECIFICATION

---

## 1. The Strict 4-Portal Mandate (Rule #8)

To eliminate architectural sprawl, fragmented logins, and duplicate codebases, the Guide My Prep platform is partitioned strictly into **4 distinct surfaces**:

```text
                                  ┌──────────────────────────────┐
                                  │      Guide My Prep PLATFORM SUITE     │
                                  └──────────────┬───────────────┘
                                                 │
          ┌───────────────────────┬──────────────┴───────────────┬───────────────────────┐
          ▼                       ▼                              ▼                       ▼
┌───────────────────┐   ┌───────────────────┐          ┌───────────────────┐   ┌───────────────────┐
│ 1. PUBLIC SIDE    │   │ 2. ADMIN SIDE     │          │ 3. FACULTY SIDE   │   │ 4. STUDENT &      │
│ (No Auth Needed)  │   │ (/admin)          │          │ (/faculty)        │   │ PARENT (/portal)  │
├───────────────────┤   ├───────────────────┤          ├───────────────────┤   ├───────────────────┤
│ • Hero & Legacy   │   │ • Admissions CRM  │          │ • Daily Schedule  │   │ • Unified Parent  │
│ • Course Explorer │   │ • Timetable & CSP │          │ • Roll-Call Lock  │   │   & Student View  │
│ • Flagship Campus │   │ • Student 360     │          │ • DPP Assignment  │   │ • Fee Ledger      │
│ • Toppers Showcase│   │ • Fee Ledger      │          │ • Batch Marks     │   │ • OMR Diagnostics │
│ • Inbound Leads   │   │ • Faculty HR      │          │ • Doubt Desk      │   │ • Attendance Dots │
│ • Slot Matcher    │   │ • Audit Trail     │          │ • Class Log Work  │   │ • DPP Submissions │
└───────────────────┘   └───────────────────┘          └───────────────────┘   └───────────────────┘
```

---

## 2. Portal Surface Breakdown

### Surface 1: Public Marketing & Inbound Capture (`/`)
- **Access Level:** Public / Anonymous. No authentication required.
- **Key Modules:**
  - **Dynamic Hero Section:** Video & banner carousel with institutional value proposition.
  - **Course & Micro-Batch Explorer (`/courses`, `/courses/junior-foundation`, `/courses/senior-chemistry`):** Filtering by Board (ICSE, CBSE, WBBSE, ISC, WBCHSE) and class (Classes 8–10 all core subjects + Classes 11–12 ONLY Chemistry by The Legendary Sarat Bhandary Sir).
  - **Faculty & Local Entity Hubs (`/mentors`, `/sarat-sir`, `/nitesh-jha`, `/coaching-in`):** Dedicated mentor schedules, Behala Chowrasta & National Gems proximity hubs, and Homepage **Meet The Team** interactive showcase.
  - **Announcements, Notices & Global Lightbox (`/announcements`):** Exam booster flyers, multi-portal notification bell (`PublicNotificationsBell`), dynamic popup modals, and pan/zoom image lightbox (`GlobalImageLightbox`).
  - **Admissions Lead Capture:** Instant inquiry submission syncing directly into the Admissions CRM.
  - **Results & Toppers Showcase (`/results`):** Verified Board high achievers with roll numbers, percentiles, and testimonials.
  - **Timetable Matrix & Slot Matcher:** Prospective students search compatible batch timings against their school hours.
  - **Applicant Self-Service Tracker (`/admissions/status`):** Real-time candidate tracking using application reference token (`APP-XXXXXX`).

### Surface 2: Master Admin Operations Console (`/admin`)
- **Access Level:** Authenticated Master Admin & Counselor/Staff roles (`admin`, `counselor`, `center_manager`).
- **Key Modules:**
  - **Admissions CRM Pipeline:** 9-stage visual Kanban board with drag-and-drop, follow-up calendar, and 1-Click Lead-to-Student conversion.
  - **Timetable Conflict Matrix & CSP Solver:** Automated Constraint Satisfaction timetable generation across Room 1 (Main Smart Classroom, expandable by Admin), room double-booking prevention, and faculty emergency substitution.
  - **Student 360° Management:** Comprehensive longitudinal student dossier, Early Warning System (EWS) for at-risk alerts ($R_i \ge 0.35$), document verification, and parent linkage.
  - **Fee Ledger & Vouchers:** Defaulter tracking, payment registration, and branded receipt printing (`RCP-YYYY-XXXX`).
  - **Faculty HR & Payroll Timesheets:** Teaching workload verification, log approval, and monthly burn rate calculation.
  - **Enterprise Audit Trail:** Immutable log of all administrative updates, deletions, overrides, and role mutations.
  - **Content Management System (CMS) & Popup Modals Studio:** Real-time section text (`team_section`, `routine_section`), mobile/desktop hero banners (`mobileImageSrc`, `showTextOverlay`), 1-click announcement-to-modal (`PopupModalsCmsEditor`), floating widget, and social link editing.

### Surface 3: Faculty Academic Console (`/faculty` or `/teacher`)
- **Access Level:** Authenticated Instructors (`faculty`, `teacher`).
- **Key Modules:**
  - **Today's Class Schedule:** Real-time countdown to upcoming lecture slots with assigned room numbers.
  - **Digital Roll-Call Register:** Fast attendance marking with 1-click submit and lock (prevents retroactive tampering).
  - **DPP Builder & Evaluator:** Upload daily practice problem worksheets, set submission deadlines, and evaluate student work.
  - **Batch Mark Entry Engine:** High-speed mark recording for exams with automated percentile and rank computation.
  - **Teaching Workload Logger:** Submit class duration, topic covered, and textbook exercise completion for payroll approval.
  - **Academic Doubt Desk:** Answer student questions with step-by-step explanations and diagram attachments.

### Surface 4: Unified Student & Parent Portal (`/portal`)
- **Access Level:** Authenticated Students and their Parents.
- **Consolidated Parent Experience:**
  - Parents and students share a unified login via `/portal`. There is **no separate fragmented parent portal**.
  - Transparency is guaranteed: parents view fee ledgers, payment receipts, attendance percentage, and monthly report cards within the student's dashboard.
- **Key Modules:**
  - **Countdown & Lecture Timetable:** Active batch slots, room numbers, and faculty details.
  - **Interactive Attendance Calendar:** Day-by-day calendar with color-coded status dots (Green = Present, Red = Absent, Amber = Excused).
  - **Fee Billing Ledger:** Clear transaction history, outstanding balances, and 1-click printable receipt vouchers.
  - **Academic Progress & OMR Diagnostics:** Batch rank, percentile curves, and printable official report cards.
  - **Interactive Online DPP & Quiz Player:** Timed practice quiz engine with immediate result feedback.
  - **1-on-1 Doubt Submission:** Direct ticket submission to faculty for difficult concepts.

---

## 3. Universal Navigation & Deep-Link Auth Lifecycle

### Smart Redirect Capture
When an unauthenticated user attempts to access any protected surface (e.g., `/portal/tests` or `/faculty/schedule`), the system captures their target location and redirects:

```text
Unauthenticated Request: /portal/tests
       │
       ▼
Redirect to: /login?redirect=%2Fportal%2Ftests
       │
       ▼ (User authenticates)
Post-Login Routing: Redirects back to /portal/tests
```

### URL-Driven Tab Synchronization & Zero-Blink Client Engine
All dashboard portals synchronize active tabs with the URL path:
- `/admin/leads`, `/admin/batches`, `/admin/students`, `/admin/fees`
- `/faculty/schedule`, `/faculty/attendance`, `/faculty/tests`, `/faculty/dpps`
- `/portal/overview`, `/portal/attendance`, `/portal/tests`, `/portal/fees`

Browser back and forward navigation preserves user state without unexpected reloads or tab loss.

### Zero-Blink Navigation & Synchronous Auth Cache
In-portal tab switching leverages client-side reactive state combined with `window.history.pushState`:
1. **Zero DOM Teardown:** The outer layout, header, and sidebar remain continuously mounted during tab navigation, eliminating white screen flashes.
2. **Synchronous Auth Cache (`authMemoryCache.ts`):** Evaluates user tokens and profiles in-memory on Frame 0, avoiding 150ms loading spinner flickers.
3. **Sidebar Scroll Retention (`useSidebarScroll.ts`):** Dual-layer caching (in-memory + `sessionStorage`) maintains the exact sidebar scroll offset when switching tabs.
4. **Hydration Invariance:** Initial component state maintains uniform `mounted = false` across both server SSR and client Frame 0, transitioning to authenticated console views strictly post-hydration inside `useEffect`.
5. **Fault Containment:** Every portal tab is wrapped in an isolated `<ErrorBoundary resetKeys={[activeTab]}>`, ensuring a failure in one feature never crashes the sidebar or navigation shell.

---

## 4. Three-Portal Dashboard Sidebar & Topbar Color System

To eliminate stark, monochromatic white-on-white designs and establish instantaneous visual orientation, the platform implements a strict role-specific color architecture across the three authenticated dashboards (`dashboard.css`):

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        ROLE-SPECIFIC DASHBOARD COLOR IDENTITIES                        │
├───────────────────────┬───────────────────────────────┬────────────────────────────────┤
│ 1. FACULTY CONSOLE    │ 2. MASTER ADMIN CONSOLE       │ 3. STUDENT & PARENT PORTAL     │
│    (/faculty)         │    (/admin)                   │    (/portal)                   │
├───────────────────────┼───────────────────────────────┼────────────────────────────────┤
│ • Primary: Emerald    │ • Primary: Saffron & Gold     │ • Primary: Royal Sapphire      │
│   (#10B981 / #059669) │   (#E36414 / #D4AF37)         │   (#2563EB / #3B82F6)          │
│ • Sidebar Left Rail:  │ • Sidebar Left Rail:          │ • Sidebar Left Rail:           │
│   3.5px solid #10B981 │   3.5px solid #E36414         │   3.5px solid #2563EB          │
│ • Icon Squircles:     │ • Icon Squircles:             │ • Icon Squircles:              │
│   32px Emerald Tint   │   32px Saffron Tint           │   32px Sapphire Tint           │
│ • Top Bar Accent:     │ • Top Bar Accent:             │ • Top Bar Accent:              │
│   3px Emerald Inset   │   3px Saffron Inset           │   3px Sapphire Inset           │
│ • Live Status:        │ • Live Status:                │ • Live Status:                 │
│   Shift Active Pill   │   System Live Pulse           │   Enrolled Student ID Pill     │
└───────────────────────┴───────────────────────────────┴────────────────────────────────┘
```

### 4.1 Faculty Academic Console (`/faculty` & `/teacher`)
- **Sidebar (`FacultySidebar.tsx`):**
  - **32px Icon Squircles (`.sidebar-tab-icon-box`):** Every navigation item has a dedicated rounded container with a soft emerald background (`rgba(16, 185, 129, 0.08)`) and border.
  - **Active Tab State (`.sidebar-tab-link--emerald.is-active`):** Solid emerald gradient icon squircle with shadow glow, deep emerald left accent rail (`border-left: 3.5px solid #10B981`), high-contrast active text (`#047857` in Light Mode / `#34D399` in Dark Mode), and an active green status dot on the right.
  - **Section Heading:** Features an emerald indicator dot (`.sidebar-section-dot--emerald`) next to the uppercase `FACULTY CONTROLS` header.
- **Top Bar (`FacultyPortalPage`):**
  - **3px Top Accent Rail:** Styled with `.dashboard-header-bar--emerald` (`box-shadow: 0 1px 0 rgba(16, 185, 129, 0.12), inset 0 3px 0 0 #10B981`).
  - **Breadcrumbs:** Features a dedicated emerald pill (`.dashboard-breadcrumb-pill--emerald`).
  - **Faculty ID Badge:** Displays `GuideMyPrep-FACULTY-xxx` with an animated pulsing emerald dot.
  - **Shift Status:** Includes an `Academic Shift Active` indicator pill.

### 4.2 Master Admin Operations Console (`/admin`)
- **Sidebar (`AdminSidebar.tsx`):**
  - **32px Icon Squircles:** Saffron-tinted icon containers (`rgba(227, 100, 20, 0.08)`).
  - **Active Tab State (`.sidebar-tab-link--saffron.is-active`):** Dual-tone Saffron/Gold icon squircle with glow, solid saffron left accent rail (`border-left: 3.5px solid #E36414`), gold text (`#B45309` in Light Mode / `#E5C158` in Dark Mode), and saffron chevron indicator.
  - **Section Headings:** Structured category groups (OVERVIEW, ACADEMIC OPERATIONS, ADMISSIONS CRM, ADMINISTRATION) prefixed with saffron indicator dots.
- **Top Bar (`AdminHeader.tsx`):**
  - **3px Top Accent Rail:** Styled with `.dashboard-header-bar--saffron` (`inset 0 3px 0 0 #E36414`).
  - **Breadcrumbs:** Saffron breadcrumb root pill (`.dashboard-breadcrumb-pill--saffron`).
  - **System Live Indicator:** Glowing emerald pulse dot in an institutional pill.

### 4.3 Unified Student & Parent Portal (`/portal`)
- **Sidebar (`StudentSidebar.tsx`):**
  - **32px Icon Squircles:** Royal sapphire icon containers (`rgba(37, 99, 235, 0.08)`).
  - **Active Tab State (`.sidebar-tab-link--sapphire.is-active`):** Solid sapphire gradient squircle with drop glow, sapphire left accent rail (`border-left: 3.5px solid #2563EB`), high-contrast text (`#1D4ED8` in Light Mode / `#60A5FA` in Dark Mode), and sapphire active dot.
  - **Section Heading:** `ACADEMIC PORTAL` labeled with sapphire accent dot.
- **Top Bar (`StudentPortalPage`):**
  - **3px Top Accent Rail:** Styled with `.dashboard-header-bar--sapphire` (`inset 0 3px 0 0 #2563EB`).
  - **Breadcrumbs:** Sapphire-tinted root pill (`.dashboard-breadcrumb-pill--sapphire`).
  - **Student ID Badge:** Displays `Guide My Prep-xxxx-xxx` with a live sapphire indicator dot.

### 4.4 Dual-Theme Surface Gradient Engine
In Light Mode, dashboard sidebars utilize a clean vertical gradient (`linear-gradient(180deg, #FFFFFF 0%, #FBFCFE 50%, #F8FAFC 100%)`) with a subtle `1px solid #E2E8F0` border and light ambient shadow (`rgba(15, 34, 74, 0.03)`), eliminating washed-out white-on-white flat interfaces while preserving maximum legibility.

---

## 4. UI Consistency Standard: 7px Button Radius System

All interactive action buttons across all 4 portal surfaces strictly follow the square-rounded expanding color wheel design standard:
- Base class: `.btn-sq`, `.btn-circle-expand`
- Border radius: `border-radius: 7px;` (docked icon container: `border-radius: 5px;`)
- Hover behavior: Smooth radial expanding wipe (`::before`) transitioning from the docked icon outward.
- Standardized in `next-client/components/ui/Button.tsx`.

