# 19 — Guide My Prep PLATFORM ENGINEERING MEMORY & CHANGELOG

---

## 1. Project Identity & Architecture Baseline

- **Platform Name:** Guide My Prep
- **Primary Mission:** Comprehensive ICSE, CBSE & WBBSE Foundation & Senior Secondary Academic Institute in South Kolkata.
- **Frontend Stack:** Next.js 16 (Turbopack, App Router, SSR + Client Components), Vanilla CSS semantic tokens in `globals.css`.
- **Backend Stack:** Node.js (ES modules), Express REST API, MongoDB Atlas (`cluster0.med6eya.mongodb.net/guide_my_prep_db`), JWT auth with Role-Based Access Control (RBAC).
- **Universal Startup:** `npm run dev` launches both frontend (`:3000`) and backend (`:5000`) concurrently.

---

## 2. Engineering Milestones & Changelog

### Phase 1: Foundation Architecture & Decoupled Stack
- Initialized decoupled repository: Next.js 16 client (`next-client`) and Express REST API (`server`).
- Set up MongoDB Atlas connection pooling with automatic reconnection lifecycle hooks.
- Configured JWT Bearer token authentication with role-based access gates (`protect`, `adminOnly`, `requirePermission`).
- Established database seeding pipeline (`npm run seed`) with comprehensive academic fixtures.

### Phase 2: Dual-Theme Engine & UI Token Standard
- Developed runtime theme switching engine (`ThemeProvider.tsx`) between **Obsidian Dark** and **Clean Alabaster Light**.
- Eliminated hardcoded hex values across components, standardizing on CSS custom property tokens (`--bg-base`, `--text-primary`, `--border-subtle`).
- Preserved SSR hydration attributes (`suppressHydrationWarning`) in root layout to eliminate browser extension attribute mismatches.

### Phase 3: Strict 4-Portal Topology Mandate (Rule #8)
- Structured the entire application strictly into 4 surfaces: Public (`/`), Admin (`/admin`), Faculty (`/faculty`), and Student/Parent (`/portal`).
- Unified the parent and student experience into `/portal`, eliminating fragmented parent logins while offering full transparency into fee vouchers, attendance calendars, and OMR diagnostics.
- Standardized the 7px button radius design system (`.btn-sq`, `.btn-circle-expand`).

### Phase 4: Canonical Card Suite & Navigation Hubs
- Designed and deployed the canonical card suite: `ProfileCard` (compact ~340px height with 3.5px left accent rail) and `OpCard` (image-free operational cards with micro-stat grid and symmetrical baseline buttons).
- Built the role-aware floating speed dial widget (`MainAppFloatingWidget.tsx`) with decreasing circular capsule geometry (48px $\to$ 32px) and saffron close button.
- Integrated right-edge sticky social bar (`SocialStickyBar.tsx`) with 6 expandable channels.

### Phase 5: Cloud Storage & Media Pipelines (Rules #7.1, #7.2, #7.3)
- Implemented Cloudflare R2 Virtual File System (VFS) across 325 academic tiers with zero egress fees and 300-second presigned download URLs.
- Bound `ILOVEAPI_SECRET_KEY` strictly to PDF compression only.
- Configured Cloudinary asset storage (`boy73zrl`) paired with client-side canvas-based lossless WebP compression (`compressImageLossless`).

### Phase 6: Admissions CRM & 1-Click Conversion Engine
- Built 9-stage visual drag-and-drop Kanban pipeline in Admin Console (`LeadsTab.tsx`).
- Created atomic 1-Click Lead-to-Student conversion endpoint (`POST /api/leads/:id/convert`) generating sequential ID `GuideMyPrep-STUDENT-xxx` and active user portal credentials.
- Launched public candidate status tracker (`/admissions/status`) with self-service diagnostic test scheduling.

### Phase 7: Timetable Matrix & Conflict Prevention
- Developed 3-classroom scheduling matrix synchronized with South Kolkata school bell schedules.
- Added real-time double-booking collision detection across classrooms and faculty schedules.
- Built public slot matcher allowing prospective students to discover compatible batches.

### Phase 8: Assessment Engine & Psychometrics
- Standardized 20, 50, and 100-question OMR sheet templates with corner registration markers.
- Built client-side OpenCV.js WebAssembly scanner in `OmrScannerModal.tsx` ensuring zero-egress student data privacy.
- Implemented batch mark entry engine (`POST /api/tests/batch-entry`) with automated ranking and percentile formulas.
- Created Classical Test Theory psychometrics lab (`itemAnalysis.js`, `ItemAnalysisLab.tsx`) measuring item difficulty ($p_i$), discrimination ($D_i$), point-biserial correlation ($r_{pbis}$), and Cronbach's Alpha ($\alpha$).

### Phase 9: Plan 2.0 Algorithmic Suite
- **Backtracking CSP Timetable Solver:** Constraint Satisfaction solver with Minimum Remaining Values (MRV) heuristic auto-generating collision-free timetables across Classrooms 1–3.
- **Smart Faculty Substitution:** Dynamic compatibility scoring:
  $$\text{Score} = 0.40 \cdot \text{QualMatch} + 0.35 \cdot \text{Avail} + 0.25 \cdot \text{LoadEquity}$$
- **ABC Predictive Risk Model:** Continuous student risk scoring ($R_i = 0.40 A_i + 0.25 B_i + 0.35 C_i$) driving the Early Warning System (EWS) banner on the Admin Dashboard.
- **Multi-Scale Grade Standardization:** Standardized weighted composite gradebook converting between CBSE 9-point scale, ICSE, and State Board scales.

### Phase 10: Multi-Screen Responsive UI & Z-Index Standardization
- Standardized z-index layering hierarchy: Sticky Headers (40–80), Speed Dial (850), Mobile Backdrops (1050), Fixed Sidebar (1100), Modals (9999).
- Added responsive mobile header height (`--nav-height: 56px` on $\le 768\text{px}$) and eliminated relative anchor offsets in favor of native CSS `scroll-margin-top`.
- Clamped mega-dropdown width (`min(940px, calc(100vw - 32px))`) to eliminate horizontal scrollbars on laptop screens.
- Added touch-scrolling containers to slot matrices, CSP modals, and psychometric labs.

### Phase 11: Security Audit, Git Cleanliness & Documentation Restructuring
- Reinforced `.gitignore` to strictly omit internal tooling, local caches, and private configuration files.
- Verified password security (`password: { select: false }`, `bcrypt.hash(password, 12)`), Master Admin immunity, and JWT invalidation on password change.
- Reorganized documentation into a sequentially numbered taxonomy (`00_` to `26_`).

### Phase 12: Dynamic Academic Taxonomy Engine
- Eliminated hardcoded academic enums across the codebase in favor of a self-referential graph model in `server/models/AcademicTaxonomy.js`.
- Seeded 66 foundational nodes spanning boards (CBSE, ICSE, WBBSE), competitive exams (JEE Main, NEET, WBJEE), grades, subjects, chapters, and topics.
- Built reusable client hook `useTaxonomy.ts` and Admin visual tree console `TaxonomyManager.tsx`.

### Phase 13: Cloudflare D1 & Serverless Edge Search
- Provisioned and indexed Cloudflare D1 databases (`guide-my-prep-d1-questions`, `guide-my-prep-d1-curriculum`) with full FTS5 BM25 search.
- Deployed serverless edge search worker (`cloudflare-search-worker`) executing edge sub-millisecond full-text queries with CORS and latency $< 1\text{ ms}$.

### Phase 14: App Router Catch-All pSEO Hubs & KaTeX Engine
- Deployed universal catch-all App Router hubs (`/learn/[...segments]` and `/tests/[...segments]`).
- Modularized view components: `QuestionViewer.tsx`, `TheoremViewer.tsx`, `CurriculumHub.tsx`, `TestCatalog.tsx`, `TestPreExamView.tsx`, `TestPracticeView.tsx`.
- Integrated client-side LaTeX formula rendering via `MathRenderer.tsx` and dynamic breadcrumbs via `taxonomyBreadcrumbs.ts`.

### Phase 15: 40,000-URL Sitemap Sharding & Schema.org Rich Results
- Implemented dynamic 40k-URL sitemap partitioning in `app/sitemap.ts` (`generateSitemaps()`), XML streaming in `app/sitemaps/[id]/route.ts`, and crawler directives in `app/robots.ts`.
- Validated Google Rich Results structured data across 5 types (`QAPage`, `Article + MathSolver`, `Quiz + LearningResource`, `BreadcrumbList`, `Course`) via `server/scripts/validateSchemaOrg.js`.

### Phase 16: Anti-Cheat CBT Examination Engine & Neon Postgres Submissions
- Deployed 3-tier test publisher (`testPublisherService.js`) with public paper sanitization and encrypted master key isolation in Cloudflare R2.
- Created monotonic NTP clock handshake (`GET /api/tests/time`) using `performance.now() + offset` to defeat local OS clock tampering.
- Implemented offline-resilient local test runner in IndexedDB (`GUIDE_MY_PREP_CBT_EXAM_STORE`).
- Designed NTA-compliant CBT examination interface (`ExamRunnerModal.tsx` & `QuestionPalette.tsx`).
- Created in-memory scoring engine and relational submission logger (`POST /api/tests/:id/submit`) writing to Neon PostgreSQL `exam_submissions` table.

### Phase 17: Hydrate-on-Edit, OCC & Neon Automated Backups
- Built `QuestionDraft.js` and `hydrateOnEditService.js` to keep MongoDB Atlas M0 footprint $< 50\text{ MB}$ forever while managing 500k+ questions.
- Enforced Optimistic Concurrency Control (OCC) with version conflict detection (HTTP 409) and 30-day automated purge.
- Automated daily GZIP database streaming backups (`server/scripts/backupDatabase.js`) to Neon Object Storage with path-style S3 configuration in $\sim 2\text{ seconds}$, backed by GitHub Actions workflow (`daily-backup.yml`).


### Phase 18: Real-Time Interactive Educational Seeding & User Interface Standards
- Seeded interactive quizzes with rich LaTeX math formulas and real-time student submissions (`server/seed/seedInteractiveAssessments.js`).
- Seeded relational CBT submissions in Neon PostgreSQL (`server/seed/seedNeonSubmissions.js`).
- Standardized student & faculty doubt desk rendering, upgraded navigation icons in `StudentSidebar.tsx`, and enforced the `.btn-sq` button design system across practice test catalogs.

### Phase 19: Multi-Cloud Terminal Verification, DB Hygiene & Public Side UI Modernization
- **Multi-Cloud Startup Terminal Verification Banner:** Implemented active latency testing in `server/config/checkAllServices.js` and `server/server.js`, printing a real-time status frame verifying MongoDB Atlas, Neon PostgreSQL, Neon S3, Cloudflare D1, and Cloudflare R2 on server startup and at `GET /api/health`.
- **MongoDB Data Hygiene Audit:** Inspected Atlas database collections and verified clean data schemas across users, students, batches, quizzes, doubts, blogs, and taxonomies.
- **Public Side UI Overhaul:**
  - `/campus`: Created dedicated Flagship Campus showcase with 6 facilities, high-res photography, multi-center map, and visit booking form with Web Audio API chime.
  - `/batches`: Created Live Micro-Batch & Seat Vacancy Tracker with animated capacity meters and 1-click enroll.
  - `/about`: Decomposed from 909-line monolith to 43 lines with modular subcomponents (`AboutHero`, `AboutPillars`, `AboutPedagogy`, `AboutTimeline`, `AboutFaculty`, `AboutCta`).
  - `/results`: Built `ToppersGallery.tsx` with dynamic board filters, search, and interactive "View Marksheet Dossier" modal detailing subject-wise marks.
  - `/contact`: Redesigned with South Kolkata landmark instructions (Thakurpukur 3A Bus Stand, Behala Chowrasta, Joka Metro), Web Audio chime on submission, and direct WhatsApp counseling integration.
  - `/announcements`: Decomposed from 435 lines to 282 lines with extracted `AnnouncementCard.tsx`, category filter chips, and priority badges.
  - `/admissions` & `/admissions/status`: Extracted `AdmissionsSidebar.tsx` and standardized `.btn-sq` button design system with docked icon container and 7px radii.
  - `Navbar.tsx` & `Footer.tsx`: Updated navigation links to directly feature `/courses`, `/batches`, `/campus`, `/results`, `/about`, `/blog`, and `/contact`.

### Phase 20: Academic Vault (`/learn`) Dynamic 5-Tier Redesign & KaTeX Engine
- **KaTeX Delimiter Parsing & Syntax Sanitization (`MathRenderer.tsx`):**
  - Added `cleanMathString()` to strip outer delimiter wrappers (`$$`, `$`, `\[`, `\]`, `\(`, `\)`) prior to calling `katex.renderToString()`.
  - Eliminated red parser exception fallback displays with raw `$$$` and `\frac` tokens in algebraic derivation traces.
- **Embedded Compact Breadcrumbs:**
  - Removed bulky standalone breadcrumb bars that occupied 60–80px of vertical space and wrapped awkwardly on mobile devices.
  - Embedded sleek, compact breadcrumb paths directly inside the Hero Header banners across all 5 tier views (`BoardHubView`, `GradeHubView`, `SubjectHubView`, `ChapterHubView`, `TopicMasteryView`), shifting primary page content up (`pt-1 pb-12`).
- **Dynamic 5-Tier Hierarchy Implementation:**
  - `BoardHubView.tsx`: CISCE/CBSE council aligned, prescribed books (Selina/ML Aggarwal), grouped grades, specimen papers.
  - `GradeHubView.tsx`: Thematic subject cards (Gold, Sapphire, Emerald, Rose) and formula handbooks.
  - `SubjectHubView.tsx`: Dynamic chapters synchronized with `/api/taxonomy?type=chapter` via `serverFetch`.
  - `ChapterHubView.tsx`: Topics grid synchronized with `/api/taxonomy?type=topic`, core formula snapshots, downloadable DPPs, and chapter diagnostic tests.
  - `TopicMasteryView.tsx`: Axiomatic KaTeX derivations (`TopicDerivationsList.tsx`), live interactive equation solver (`TopicInteractiveSolver.tsx`) with $\text{LHS} = \text{RHS}$ verification, and practice questions (`TopicPracticeDeck.tsx`) merged with `/api/questions`.
- **Class Cards & Search Bar Contrast Fix (`EduClassCards.tsx`):**
  - Resolved white text on white container in Light mode by decoupling tab toggle buttons from `.btn-sq` (which forced `color: #FFFFFF !important`).
  - Redesigned search bar with frosted container, integrated search icon, and hover card elevation.
- **Dynamic Live Synchronization (`academicDataResolver.ts`):**
  - Subject Hub (Depth 3) and Chapter Hub (Depth 4) dynamically merge newly authored chapters and topics from `/api/taxonomy`.
  - Topic Mastery (Depth 5) fetches and prepends teacher-drafted questions from `/api/questions`.
  - Resilient offline fallback maintains deterministic page rendering without layout breakage.

### Phase 21: Three-Portal Dashboard Sidebar & Topbar Color System Upgrade
- **Distinctive Role-Specific Color Architecture (`dashboard.css`):**
  - **Faculty Console (`/faculty` & `/teacher`):**
    - Sidebar (`FacultySidebar.tsx`): Refined dual-theme surface gradient, section title with glowing emerald dot, 32px icon squircles (`.sidebar-tab-icon-box`), active state with Emerald left rail (`border-left: 3.5px solid #10B981`), glowing icon squircle, bold emerald label (`#047857` light / `#34D399` dark), and pulse dot.
    - Top Bar (`FacultyPortalPage`): Inset 3px emerald accent rail (`.dashboard-header-bar--emerald`), frosted glass backdrop blur, emerald breadcrumb pill (`.dashboard-breadcrumb-pill--emerald`), active faculty ID badge with live indicator dot, and academic shift status pill.
  - **Admin Console (`/admin`):**
    - Sidebar (`AdminSidebar.tsx`): Saffron/Gold left accent rail (`border-left: 3.5px solid #E36414`), 32px glowing icon squircles, section headers with saffron dots, high-contrast badges, and chevron indicators.
    - Top Bar (`AdminHeader.tsx`): Inset 3px saffron accent rail (`.dashboard-header-bar--saffron`), saffron breadcrumb pill, live system status pill, and executive overview menu.
  - **Student & Parent Portal (`/portal`):**
    - Sidebar (`StudentSidebar.tsx`): Royal Sapphire left accent rail (`border-left: 3.5px solid #2563EB`), 32px sapphire icon squircles, section headers with sapphire dots, active indicator dot, and student avatar ring.
    - Top Bar (`StudentPortalPage`): Inset 3px sapphire accent rail (`.dashboard-header-bar--sapphire`), sapphire breadcrumb pill, and student ID badge with pulse dot.
- **Dual-Theme Engine Compliance:**
  - Added light-mode sidebar surface gradient (`linear-gradient(180deg, #FFFFFF 0%, #FBFCFE 50%, #F8FAFC 100%)`) with clean border and subtle ambient shadow.
  - Verified across Obsidian Dark and Clean Alabaster Light modes with zero hardcoded theme-breaking values.

---

### Phase 23: React Native CLI Mobile Application (`com.launchyourconcept.guidemyprep`)
- **Initialization & Architecture (`/mobile-cli`):**
  - Initialized with React Native CLI 0.88.1 and React 19.3.0 under package `com.launchyourconcept.guidemyprep`.
  - Adapted the UI layout, routing patterns, and UX structures from `OMDLeads`.
  - Deleted consultancy/trading specific screens and features (lead marketplace, unlocks, wallet, consultancies).
  - Implemented Guide My Prep theme tokens in `mobile-cli/src/theme/colors.ts` (Navy `#0F224A`, Saffron `#E36414`, Gold `#D4AF37`, Emerald `#10B981`, Sapphire `#2563EB`).
  - Integrated Guide My Prep crest, logos, and high-resolution academic photography.
- **Authentication & RBAC:**
  - `PreLoginRoleSelectionScreen.tsx` with role cards for Student & Parent, Faculty, and Admin & Counselors.
  - `LoginScreen.tsx` connecting directly to `POST /api/auth/login` supporting Email, Phone, or Custom ID (`GuideMyPrep-STUDENT-001`, `GuideMyPrep-FACULTY-001`, `GuideMyPrep-ADMIN-001`) with password/DOB and 1-tap demo credentials.
  - Redux Toolkit + `redux-persist` + `AsyncStorage` for session rehydration and auto-logout on 401.
- **Four-Portal Unified Navigation:**
  - `StudentNavigator.tsx` (Dashboard countdown, Class Timetable, DPP worksheets, OMR diagnostics, Profile).
  - `FacultyNavigator.tsx` (Schedule & rooms, Digital Roll-Call with 1-click lock, Class Teaching Log, DPP Manager, Profile).
  - `AdminNavigator.tsx` (Executive Pulse, Admissions CRM Kanban, Micro-Batch capacity limiter, Directory, Profile).
  - `RootNavigator.tsx` with runtime role switching and external navigation reference.
- **Quality & Verification:**
  - `npx tsc --noEmit` verified with 0 errors.
  - Every source file strictly `< 1,000 lines` (max 529 lines).

---

### Phase 24: Mobile CLI Android Native Build Stabilization & Network Cleartext
- **Clang++ C++ Compilation OOM Crash Resolution (`mobile-cli/android/`):**
  - **Root Cause:** React Native 0.88 with C++20, Hermes, and Folly uses heavy templates. During `:app:buildCMakeDebug[armeabi-v7a]` on Windows, Ninja launched parallel Clang++ processes matching CPU cores (consuming 1.5–2.5 GB RAM each), exhausting memory (`LLVM ERROR: out of memory / Allocation failed`).
  - **Fixes Applied:**
    1. In `android/gradle.properties`: Set `reactNativeArchitectures=arm64-v8a,x86_64` (focusing on modern 64-bit devices and emulators; omitted deprecated 32-bit `armeabi-v7a`).
    2. In `android/gradle.properties`: Increased JVM memory to `org.gradle.jvmargs=-Xmx4096m -XX:MaxMetaspaceSize=1024m` and capped `org.gradle.workers.max=2`.
    3. In `android/app/build.gradle`: Passed `arguments "-DCMAKE_BUILD_PARALLEL_LEVEL=2"` into `defaultConfig.externalNativeBuild.cmake` to limit Clang compilation concurrency.
    4. Cleaned stale native build cache in `android/app/.cxx`.
- **`ImageBackground` Deprecation Resolution:**
  - Migrated `PreLoginRoleSelectionScreen.tsx` and `LoginScreen.tsx` from deprecated `ImageBackground` to `<View>` container with absolutely positioned `<Image style={StyleSheet.absoluteFillObject} resizeMode="cover" />`.
- **Android Cleartext & Smart Server Detection:**
  - Enabled `android:usesCleartextTraffic="true"` directly on `<application>` in `mobile-cli/android/app/src/main/AndroidManifest.xml`.
  - Built `src/services/serverDetection.ts` with lightweight 2-second timeout health checks against `10.0.2.2:5000` (standard Android emulator) and `localhost:5000` (adb reverse / USB).
  - Normalized URL endpoint paths in `src/services/api.ts` to guarantee `/api/` prefixing.
- **Verification:**
  - `npx --prefix mobile-cli tsc --noEmit` verified with 0 errors.

---

### Phase 25: Zero-Blink Navigation, Enterprise Crash Management, Collision Telemetry & Modern Modal Engine
- **Zero-Blink Reactive Client Navigation:**
  - Synchronous in-memory auth cache (`lib/authMemoryCache.ts`) eliminating 150ms full-screen loading spinner flash.
  - Reactive internal tab management with `window.history.pushState` and `popstate` listeners in `app/admin/page.tsx`, `app/faculty/page.tsx`, and `app/portal/page.tsx`. Outer shell and sidebar never unmount.
  - Multi-layer sidebar scroll retention hook (`lib/useSidebarScroll.ts`) with layout stabilization checks.
- **Enterprise Crash Management & Diagnostic Buffer:**
  - Tab-level granular `ErrorBoundary.tsx` with `resetKeys` auto-recovery.
  - Institutional crest root route error handler `app/error.tsx` and emergency layout fallback `app/global-error.tsx`.
  - In-memory crash telemetry ring buffer (`AppCrashReporter.tsx`) accessible via `window.__GUIDE_MY_PREP_DIAGNOSTICS__`.
- **Timetable Collision Diagnostics & CSP Solver:**
  - Pure algorithmic collision detector (`lib/timetableConflictResolver.ts`) scanning room overlap, faculty double-booking, and capacity.
  - 5th KPI tile ("COLLISION DIAGNOSTICS") in `TimetableMatrixView.tsx` and animated crimson cell collision alert badges.
  - Interactive conflict resolver banner (`ConflictResolverBanner.tsx`) with 1-click alternative pills.
- **Architectural Vector Line-Art Modal & Modern Form Engine:**
  - Campus skyline vector illustration (`FormModalGraphicHeader.tsx`) matching reference designs (spires, clock tower, classrooms, sun).
  - Dismiss & Clear action strips, floating badge inputs (`.form-floating-badge`), and category selection chips.
  - Decomposed `ProgramCategoriesTab.tsx` and `ProgramCategoryFormModal.tsx` strictly < 400 lines (Rule #1 compliance).
- **Hydration Invariance & Light Theme Calibration:**
  - Uniform `mounted = false` Frame 0 state across SSR and client hydration eliminating hydration mismatch errors.
  - Soft dim alabaster background token (`#EEF2F6`) and 0.20 canvas particle opacity eliminating monitor eyestrain.
- **Full Documentation Map Synchronization:**
  - Added documents 28, 29, 30, and 31 to `documentations/00_MASTER_INDEX.md` and `documentations/README.md`.

---

### Phase 26: Full-Screen Auth System, Authentic White Logo, Custom Dropdowns & Forgot Password Engine (November 2026)
- **Dedicated Full-Screen Edge-to-Edge Auth Environment (`AppShell.tsx`, `auth.css`):**
  - Completely removed top navbar, footer, sticky social bar, and floating speed dial from `/login`, `/signup`, `/forgot-password`, and `/reset-password`.
  - Desktop retains strict zero-scroll full viewport canvas (`100dvh`).
  - Mobile screens (`< 1024px`) dynamically unlock smooth vertical scrolling (`min-height: 100dvh; overflow-y: auto; -webkit-overflow-scrolling: touch;`) so submit buttons and bottom navigation links are reachable.
  - Transparent 3D editorial illustrations (`guide-my-prep-auth-login-transparent.png` and `guide-my-prep-auth-signup-transparent.png`) render with pure alpha transparency on both Obsidian Dark and Clean Alabaster Light themes.
  - Top-left Home navigation button + Brand Combo (Crest + Text Logo) separated with generous margins to prevent overlap.
- **Custom Space-Saving Dropdowns (`AuthSelectDropdown.tsx`):**
  - Permanently eliminated Windows Chrome native `<select>` bugs: repeating tiled chevrons (`v v v v v v v`) caused by CSS shorthand resets, and vertical text clipping (`Class 8` and `ICSE` cut in half).
  - Built custom component (< 105 lines) using flex centering (`display: flex; align-items: center; justify-content: space-between; height: 40px;`), smooth rotating Lucide chevron, and popover listbox (`.guide-my-prep-auth-dropdown-menu`) with active checkmark indicators and outside-click dismissal.
- **Universal Authentic White Text Logo Integration:**
  - Registered authentic high-resolution asset `/guide-my-prep-logo.png` (846×426, transparent PNG with white letters and vivid saffron flame).
  - Replaced brittle CSS filter inversions with native dual-image CSS display toggling (`--light` / `--dark`) across Navbar, Footer, Sidebars (Admin, Faculty, Student), Mobile Drawer, and Auth screens.
- **AudioContext Autoplay Compliance (`soundNotification.ts`):**
  - Removed unqualified `pointerdown` listeners and restricted audio unlock to genuine user gestures (`click`, `keydown`, `touchend`).
  - Context is instantiated on-demand only after valid user interaction, completely eliminating Chrome autoplay console warnings.
- **Mobile 1-Tap Login Pill (`Navbar.tsx`):**
  - Added `.pw-nav-mobile-login-pill` to mobile top navigation bar next to the hamburger toggle, as well as an entry inside the mobile slide-out drawer.
- **Forgot Password & Self-Service Password Reset Engine:**
  - **Academic Fast-Track for Students & Parents**: Verification using Student ID / Mobile + Date of Birth (`dob`) matching `user.matchesDob()`, allowing instant password reset without waiting for external email delivery.
  - **Cryptographic Token & OTP Dispatch for Staff & Admin**: Generates 64-character SHA-256 tokens (`resetPasswordToken`) and 6-digit numeric OTPs (`resetPasswordOtp`) with a 15-minute expiration window.
  - **Backend Endpoints**: `POST /api/auth/forgot-password`, `POST /api/auth/verify-reset-token`, and `POST /api/auth/reset-password`.
  - **Frontend Views**: Full-screen Next.js routes `/forgot-password` (`ForgotPasswordForm.tsx`) and `/reset-password` (`ResetPasswordForm.tsx`).
  - **Session Invalidation**: Setting a new password advances `passwordChangedAt = Date.now()`, instantly invalidating any previously issued JWTs.
  ---

### Phase 27: Master Formula Compendium (529 Formulas), Default Light Theme, Button Contrast Integrity & Scientific Graphing (November 2026)
- **Primary Default Theme (Clean Alabaster Light):**
  - Updated `next-client/app/globals.css` `:root, [data-theme="light"]` to establish Clean Alabaster Light as the foundational base design token layer (`--bg-base: #EEF2F6`, `--bg-surface: #FFFFFF`, `--text-primary: #1E293B`, `--text-heading: #0F224A`).
  - Swapped `[data-theme="dark"]` to be the scoped high-contrast night-mode override.
  - Initialized `<html lang="en" data-theme="light">` in `layout.tsx` and updated `ThemeProvider.tsx` to default to `'light'` for all fresh visits.
  - Updated Rule #2 in `AGENTS.md` and `documentations/12_THEME_SYSTEM_AND_DESIGN_TOKENS.md`.
- **Universal Button Contrast Integrity Across Themes:**
  - Resolved low-contrast and inverted button text bug on `.btn-sq` variants in Light Mode where text was inheriting `--text-primary: #1E293B` on dark navy or saturated button backgrounds (`+ Add Question to Bank`, `Formula Studio (313+)`).
  - Enforced `color: #FFFFFF !important;` and `.btn-text { color: inherit !important; }` across `.btn-sq--navy`, `.btn-sq--sapphire`, `.btn-sq--saffron`, `.btn-sq--emerald`, `.btn-sq--violet`, `.btn-sq--coral`, `.btn-sq--indigo`, and `.btn-sq--slate`.
  - For `.btn-sq--gold`, enforced rich burnished gold (`#D4AF37`) with obsidian dark text (`#070D1E !important; font-weight: 700;`) resting, smoothly transitioning to `#FFFFFF` on hover as the radial navy wipe expands.
  - Standardized modal Cancel and secondary buttons across all editor modals (`ScientificGraphPlotterModal`, `MathFormulaModal`).
- **Master Academic Formula Compendium (529+ Formulas across 19 Modular Files):**
  - Expanded the formula repository from 78 to **529 peer-reviewed formulas** covering Classes 7–12, ICSE, CBSE, WBBSE, WBCHSE, JEE Main, JEE Advanced, and NEET across Mathematics, Physics, Chemistry, Biology, and Computer Science.
  - Decomposed Part 6–14 expansions into modular files strictly under 1,000 lines (`advancedMathPart1.ts`, `advancedMathPart2.ts`, `advancedPhysicsPart1.ts`, `advancedPhysicsPart2.ts`, `advancedChemistryExpansion.ts`, `advancedBiologyExpansion.ts`, `advancedCsExpansion.ts`).
  - Seeded live into MongoDB Atlas `Formula` collection with compound text indexes across `title`, `latex`, `chapterName`, and `explanation`.
  - Built REST endpoints (`/api/formulas`, `/api/formulas/:slug`, `/api/formulas/export/pdf`) supporting fast pagination up to 2,000 records.
- **Scientific Coordinate Graph Plotter & Calculator Presets:**
  - `ScientificGraphPlotterModal.tsx`: Cartesian function curve generator ($y = f(x)$), kinematics graphs ($v-t$, $s-t$, $a-t$) with calculus shaded area under curves ($\int v \, dt$), harmonic waves, isotherms, and Gaussian bell curves.
  - Interactive Zoom In (`+`), Zoom Out (`-`), View Reset (`⟲`), coordinate grid toggle, and live cursor tracking displaying exact `(x, y)` coordinates and tangent slopes.
  - `AdvancedScientificFormulaCalculatorModal.tsx` decomposed to 556 lines by extracting presets to `scientificCalculatorPresets.ts` (385 lines).
- **Standalone Creation Studios & Duplicate Prevention:**
  - `CreateStandaloneQuestionModal.tsx`: Multi-pattern question authoring (Single Choice, Multi-Correct JEE Adv, Numerical with $\pm \delta$, Assertion-Reason, Column Match) with 6-stage solution studio and real-time duplicate warning drawer.
  - `FormulaBankStudioModal.tsx`: Formula revision cheat-sheet creator with similarity detection against existing database entries.
  - `ChapterSyllabusStudioModal.tsx`: Chapter syllabus authoring with interactive learning blocks attached to `AcademicTaxonomy`.
- **Sidebar Image Aspect Ratio Warning Fix:**
  - Set true natural dimensions `width={1007}` and `height={473}` for `/guide-my-prep-logo.png` across `FacultySidebar.tsx`, `AdminSidebar.tsx`, and `StudentSidebar.tsx`.
  - Updated `PortalSidebarSharedStyles.tsx` to set `width: auto !important; height: auto !important; max-height: 44px !important; object-fit: contain !important;`, permanently silencing Next.js aspect ratio warnings.
- **React Key Uniqueness (`NEET`):**
  - Eliminated duplicate `["NEET", "NEET"]` tags in `chemistryCompendiumData.ts` and `AcademicMathKeyboard.tsx`, setting composite keys `key={`${formula.id || formula.slug}-${tag}-${idx}`}`.

---

### Phase 28: Enterprise SEO, GEO (`llms.txt`), 25km Kolkata pSEO, Dual-Logo `/api/og`, PrepGuide Lite & Launch Your Concept (`/development-company`) (December 2026)
- **Studio & Dual-Brand Registry (`next-client/lib/seoConfig.ts`):** Recorded verified studio profile for **Launch Your Concept** (UDYAM `UDYAM-WB-18-0198064`, CEO Nitesh Jha, CCMO Isika Sukul, AI/ML Dev Hrithick Ghosh), **PrepGuide Lite** (`prepguide.launchyourconcept.com`), and 150+ page-mapped keywords (`PAGE_KEYWORDS`).
- **Programmatic Local SEO (`next-client/lib/kolkataLocalities.ts`, `/coaching-in/[locality]`):** Indexed 177 PIN codes within a 25km radius of Behala (`700034`) across Zones 1–4 with SSG/SSR pages, live `/batches` data, and structured JSON-LD.
- **GEO & Multi-Shard Sitemaps (`llms.txt`, `llms-full.txt`, `robots.ts`, `sitemapGenerator.ts`):** Added LLM specification endpoints, AI crawler permissions, and Shard 8 (`local-coaching`) sitemap generation.
- **Dedicated Pages, Footer Studio Attribution & `/api/og` (`app/development-company/page.tsx`, `app/prepguide/page.tsx`, `app/api/og/route.tsx`, `Footer.tsx`, `docsDataStudio.ts`):** Integrated transparent studio & product logos (`launch-your-concept-logo-original-backup.png`, `PrepGuide-detailedlogo-croped.png`), high-contrast footer badge, and `sharp`-sized Node.js OG image cards across all public routes.

---

### Phase 29: Classes 11 & 12 Senior Secondary Chemistry Launch — "The Legendary Sarat Bhandary Sir" (December 2026)
- **Academic Policy & Offer Separation:** Expanded the platform beyond Classes 8–10 to launch **Classes 11 & 12 (ISC, CBSE & WBCHSE)** exclusively for **Chemistry ONLY**, mentored by **The Legendary Sarat Bhandary Sir** (`GuideMyPrep-FACULTY-004`, `sarat.bhandary@guidemyprep.edu.in`) at a strict **fixed tuition of ₹1,000 / student / month (NO combo discount, NO early-bird discount, NO scholarship waiver)**. Classes 8–10 retain their multi-subject tracks & 20%/40% combo/early-bird offers.
- **Weekly Timetable Integration (`weeklyScheduleController.js`):** Converted the 7 Thursday Evening (`5:00–10:00 PM`) and Saturday Morning (`6:30 AM–1:30 PM`) reserve slots into live public Senior Chemistry batches (`Class 11`, `Class 12`, and joint `Class 11 & 12` clinics).
- **Brochure Posters & App Router Hubs (`next-client/public/services/`, `/isc`, `/wbchse`, `/cbse/class-11..12`, `/courses/senior-chemistry`):** Generated 8 senior Chemistry brochure posters (`1200×1500 px` JPGs) and launched full dynamic route hubs, admissions calculator guards, pricing studio cards, sitemap entries, `llms.txt`/`llms-full.txt`, and Admin/DB taxonomy synchronization. *(Print assets inside `banners/` intentionally untouched for future physical press iteration.)*

---

### Phase 30: Dynamic Exam Booster Notices, Popup Modals Studio & Global Lightbox (December 2026)
- **Dynamic Test Announcements & Multi-Portal Notifications:** Built `/announcements`, `/announcements/[slug]`, `/announcements/[slug]/[boardClass]`, `/announcements/category/[category]`, Sitemap Shard 9 (`announcements`), and `PublicNotificationsBell.tsx` across Public Navbar, Student Portal, and Faculty Console.
- **Admin Popup Modals Studio (`PopupModalsCmsEditor.tsx` & `DynamicAnnouncementPopupModal.tsx`):** Replaced legacy static welcome modal default with configurable multi-slide announcement popups and 1-click `"To Modal"` conversion from any announcement card.
- **Hydration & Global Lightbox (`GlobalImageLightbox.tsx`):** Resolved Next.js 16 `<Suspense>` hydration mismatch in `AppShell.tsx` and added `1×–4×` pan/zoom image lightbox across non-link content images, flyers, and modal previews.

---

### Phase 31: Print Suite Overhaul & A4/A5 Flyers with Sarat Sir Chemistry Strip (December 2026)
- **Editorial A4 Posters & Sunpacks (`banners/poster/`, `banners/sunpack/`):** Redesigned 8 editorial A4 posters, 1-color vector line-art logos, 1-color/multi-color square UV Sunpacks, and 12 diamond/kite Sunpack print layouts.
- **A4 & A5 Flyers (`banners/flyer/A4/`, `banners/flyer/A5/`):** Upgraded front admissions flyers and back Classes 8–12 formula reference sheet, adding the Classes 11 & 12 Chemistry strip by **The Legendary Sarat Bhandary Sir**.

---

### Phase 32: Faculty Studio Cutouts, Meet The Team Showcase & Live Class 11–12 DB Sync (December 2026)
- **Transparent RMBG-1.4 Faculty Cutouts & Dedicated `/mentors` Showcase:** Added `prof-sarat-bhandary-cutout.png`, `prof-nitesh-jha-cutout.png`, `prof-isika-sukul-cutout.png`, `/mentors`, `/mentors/[slug]`, `CourseTrackHeroShowcase.tsx` (`/courses/junior-foundation` & `/courses/senior-chemistry`), responsive desktop/mobile carousel banners (`banner_hero_sarat_chemistry_desktop/mobile.jpg`, `banner_hero_team_faculty_desktop/mobile.jpg`), and Homepage **MEET THE TEAM** 2-column showcase (`HomeFacultyBanner.tsx`, `team_section` CMS).
- **Idempotent DB Sync (`syncCoreAcademicRecords.js`):** Auto-activates `ISC`, `WBCHSE`, `Class 11`, `Class 12`, provisions `GuideMyPrep-FACULTY-004` (**The Legendary Sarat Bhandary Sir**), and seeds Senior Chemistry batches & Exam Booster announcement safely once.

---

### Phase 33: Hyper-Local Faculty Entity SEO (`/sarat-sir`, `/nitesh-jha`), Agentic Facts, Safe Math Evaluator & Dedicated Faculty OG Cards (December 2026)
- **Hyper-Local Faculty SEO & GEO (`facultyLocalSeo.ts`, `agent-facts.json`, `llms.txt`, `llms-full.txt`, `robots.ts`):** Launched `/sarat-sir`, `/sarat-sir/[slug]`, `/nitesh-jha`, `/nitesh-jha/[slug]`, structured JSON agent facts endpoint (`/agent-facts.json`), AI bot crawler permissions, and `Person`/`LocalBusiness` Schema.org graphs.
- **Safe Recursive-Descent Math Evaluator (`safeMathEvaluator.ts`):** Replaced dynamic expression evaluation in calculators with a zero-`eval()` recursive-descent parser and updated `UnitConverterStudio.tsx` & `InteractiveScientificKeypad.tsx`.
- **Dedicated Faculty & Team OG Cards (`public/og/sarat-sir.jpg`, `mentors.jpg`, `nitesh-jha.jpg`, `home.jpg` & `/api/og`):** Added Meet The Team screenshots (`gmp-meet-the-team.png`, `gmp-leadership-faculty-banner.jpg`), custom 1200×630 OG preview cards for Sarat Bhandary Sir, Mentor Nitesh Jha, and Mentors, and synchronized both `Guide-My-Prep` and `Guide-My-prep-gh-release` documentation & public SEO repositories.



