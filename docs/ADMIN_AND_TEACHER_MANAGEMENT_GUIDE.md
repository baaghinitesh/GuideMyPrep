# GUIDE MY PREP — COMPLETE ADMIN & TEACHER EDITORIAL GUIDE
**Enterprise Operations, Content Management System (CMS) & On-Page Live Editing Standards**

---

## 1. Executive Architecture & The Four-Portal Topology

The Guide My Prep digital platform operates strictly on **Four Dedicated Sides / Portals**:

| Portal | URL Route | Target Audience | Primary Functionality |
| :--- | :--- | :--- | :--- |
| **1. Public Side** | `/` | Prospective parents, students, visitors | Marketing, course explorer, campus amenities, results hall of fame, and admissions lead capture. |
| **2. Admin Console** | `/admin` | Principal, Academic Directors, Head of Ops | Complete operations: Admissions CRM, batches, timetables, CMS, audit logs, fee tracking, faculty payroll. |
| **3. Faculty Console** | `/teacher` or `/faculty` | Teachers, Mentors, Evaluators | Daily class schedules, roll call attendance, DPP worksheets, test marks entry, student doubt desk. |
| **4. Student Portal** | `/portal` | Students & Parents (Unified) | Batch timetables, attendance calendar dots, fee receipts, OMR rank diagnostics, downloadable DPPs, doubt desk. |

---

## 2. Master Section Directory: Which Section to Edit & From Where

This table maps every single user-facing section of the website directly to its corresponding Admin or Teacher location.

| # | Website Section Name | Live Page Location | Where to Edit in Admin (`/admin`) | Allowed Roles |
| :---: | :--- | :--- | :--- | :--- |
| **0** | **Top Admissions Bulletin** | Top header strip above navbar | `Admin → Announcements Tab` | Admin |
| **1** | **Hero Banners Carousel (SS2)** | Homepage top fold (1920×1080 slider) | `Admin → CMS Tab → Hero Banners Carousel (SS2)` | Admin |
| **2** | **Main Hero & Mentorship Dialogue** | Homepage Fold 2 (Orbital dialogue) | `Admin → CMS Tab → Hero Fold & Title` | Admin |
| **3** | **Quick Category Bar** | Below Hero fold | `Admin → Batches Tab` | Admin |
| **4** | **Exam Categories & Tracks (SS4)** | Homepage Section 4 & `/courses/[slug]` | `Admin → CMS Tab → Academic Programs (SS4)` | Admin |
| **5** | **Behala Chowrasta Campus** | Homepage Section 5 & `/campus` | `Admin → CMS Tab → Behala Campus` | Admin |
| **6** | **Institutional Trust Numbers (4 Cards)** | Homepage Section 6 (25 Seats Default, etc.) | `Admin → CMS Tab → Homepage Stats` | Admin |
| **7** | **Toppers Hall of Fame (SS3)** | Homepage Section 7 & `/results` Archive | `Admin → CMS Tab → Toppers (SS3)` OR `/results` Quick Edit | Admin & Faculty |
| **8** | **Official Notices & Circulars** | Homepage Section 8 | `Admin → Announcements Tab` | Admin |
| **9** | **Digital Student App Showcase** | Homepage Section 9 | `Admin → CMS Tab → App Showcase` | Admin |
| **10** | **Free Study Resources & DPP Library** | Homepage Section 10 & `/learn` | `Faculty Console → DPPs Tab` & `Admin → CMS` | Faculty & Admin |
| **11** | **Core Academic Pillars** | Homepage Section 11 | `Admin → CMS Tab → Academic Pillars (Cards)` | Admin |
| **12** | **Doubt Desk & Mentorship System** | Homepage Section 12 | `Faculty Console → Doubts Tab` & `Admin → CMS` | Faculty & Admin |
| **13** | **Consultation CTA Banner** | Homepage Bottom before footer | `Admin → CMS Tab → Bottom CTA Banner` | Admin |
| **14** | **Helplines, WhatsApp & Footer** | Header & Global Footer | `Admin → CMS Tab → Numbers & Helplines` | Admin |
| **15** | **Navbar Academic Spotlight (SS1)** | Mega-Menu Right Card | `Admin → CMS Tab → Academic Spotlight (SS1)` | Admin |

---

## 3. Live On-Page "Quick Edit" Overlays (Edit Directly from the Website)

### 3.1 How Live On-Page Editing Works
When logged in as an **Admin** or authorized **Faculty member**, every manageable section on the website automatically displays a discrete floating administrative toolbar in its upper-right corner:

```
[ ● Live / ○ Hidden ] [ ⚡ Quick Edit ] [ ⚙️ Full Admin ]
```

- **Section Status Indicator:** Shows whether the section is currently active (`● Live` in green) or hidden from public visitors (`○ Hidden` in red).
- **1-Click Visibility Toggle:** Click the status button to immediately show or hide the section on the live website. If hidden, public guests will not see the section, but logged-in administrators see a dashed preview banner allowing instant re-activation.
- **⚡ Quick Edit Button:** Opens an in-place slide-over dialog directly over the live page to update text, upload images, add/edit/delete cards, and save without leaving the page.
- **⚙️ Full Admin Button:** Opens the complete administrative tab in `/admin` in a new tab.

---

## 4. Admin Management Walkthroughs

### 4.1 Managing Student Toppers & Board Results
1. Navigate to `Admin Console → CMS Tab → Toppers & Results (SS3)` OR click `[⚡ Quick Edit]` on the Homepage Toppers Section.
2. **To Add a New Achiever:**
   - Click `+ Add New Topper`.
   - Enter Student Full Name (e.g. `Rohit Singh`), Score (e.g. `98.4%`), Board (`ICSE`, `CBSE`, or `WBBSE`), School (`MP Birla Foundation H.S.`), and Rank (`#1`).
   - Select or upload an authentic student photo (aspect ratio `1:1` square, `600×600 px`). You can also click any of the 9 curated high-resolution Unsplash student portraits.
   - Click **Save Topper**. The student profile immediately renders in the live Hall of Fame.
3. **To Reorder or Delete:**
   - Use the `Move Up` / `Move Down` controls or click the `Trash` icon. Destructive actions are audited in the `AuditLog` collection.

### 4.2 Updating Hero Banner Posters
1. Navigate to `Admin Console → CMS Tab → Hero Banners Carousel (SS2)`.
2. Ensure image assets meet the **1920 × 1080 px (16:9 Landscape)** specification.
3. Use the integrated `ImageUploadField` which automatically runs browser-side lossless compression before transmission to Cloudinary.
4. Set Target Link (e.g. `/admissions`, `/batches`, or `/login?role=student`).
5. Click **Save Changes**.

### 4.3 Updating Helplines & WhatsApp Numbers
1. Navigate to `Admin Console → CMS Tab → Numbers & Helplines`.
2. Edit Admissions Hotline, Student WhatsApp Helpline, Faculty Emergency WhatsApp, or Behala Chowrasta Campus physical address.
3. Saving updates numbers synchronously across the Header Top Bar, Footer Directory, Floating Speed Dial, and `/contact` page.

---

### 4.4 Active Classes, Boards & Launching Future Tracks Without Code Changes
1. Navigate to **`Admin Console → Academic Taxonomy`** (`/admin/taxonomy`).
2. **Currently Active Scope:** `Classes 8, 9 & 10` across `ICSE`, `CBSE` (`Physics, Chemistry, Mathematics, Biology, Computer`) and `WBBSE` (`Mathematics, Physical Science, Life Science`), PLUS `Classes 11 & 12` across `ISC`, `CBSE` & `WBCHSE` for **ONLY Chemistry** by **The Legendary Sarat Bhandary Sir** (`₹1,000/mo` fixed · No Offers · Thu Eve & Sat AM).
3. **To open additional senior subjects or competitive exams (`JEE`, `NEET`, `Class 6–7`):**
   - Select `Grades & Classes`, find `Class 11` (pre-configured as inactive) and click **`Activate`**, OR click **`+ Add GRADE`** to create any new grade (`meta.numericGrade`).
   - Optionally activate or add Boards (`ISC`, `WBCHSE`), Competitive Exams (`JEE Main`, `NEET-UG`, `WBJEE`), and Subjects (`Commerce & Accounts`, etc.) with board-mapping checkboxes.
4. **Immediate Platform Sync:** Once active, the new Class, Board, and Subject automatically populate inside Batch creation (`/admin/batches`), Course Programs (`/admin/courses`), Student enrollment, Admissions Inquiry (`/admissions`), Faculty DPPs/Curriculum, Public Learning Vault (`/learn`), and Test Series (`/tests` via `/api/quizzes/public`).

---

## 5. Teacher / Faculty Operations Walkthrough

### 5.1 Taking Attendance Roll-Call
1. Log in to `/teacher` (or `/faculty`).
2. Click **Attendance** from the left sidebar or the top publishing guide.
3. Select today's batch slot (e.g. `Class 10 ICSE Board Benchmark`).
4. Mark students as `Present`, `Absent`, or `Late`.
5. Click **Lock & Submit Roll Call**. Absent records automatically update the Student Portal calendar with amber/red dots.

### 5.2 Uploading Daily Practice Problems (DPP)
1. In the Faculty Console, select the **DPPs** tab.
2. Select target batch code and subject.
3. Enter DPP Number (e.g. `DPP-14`), Chapter Title (e.g. `Quadratic Equations & Remainder Theorem`), and Due Date.
4. Upload the PDF worksheet. **Rule 7.1/7.3 Mandate:** All academic PDFs must be compressed using iLoveAPI before persistence to Cloudflare R2 storage.
5. Click **Publish Worksheet**. The DPP immediately appears in enrolled students' portal downloads.

### 5.3 Entering Test Marks & OMR Scores
1. In the Faculty Console, select the **Tests** tab.
2. Click `Record New Test Scores`.
3. Enter Max Marks (e.g. `50`), Test Title, and select the Batch.
4. Enter marks for each student. The system computes batch percentile ranks and highest scores automatically.
5. Click **Submit & Publish Marks**. Student report cards and performance graphs update instantly.

### 5.4 Logging Teaching Class Notes
1. In the Faculty Console, select the **Class Log** tab.
2. Select today's date, batch, and duration in minutes (e.g. `90 mins`).
3. Enter topics covered and whether DPP was distributed and checked.
4. Submit the log to maintain the official syllabus tracking and timesheet for faculty payroll.

### 5.5 Authoring Standalone Questions (Exam Repository)
1. In the Faculty Console, select the **Tests** tab (`/faculty?tab=tests`) or Admin Console (`/admin?tab=exams`).
2. Click **`+ Add Question to Bank`**.
3. Select Board (`ICSE`, `CBSE`, `WBBSE`, or any active Board from Admin Taxonomy), Grade (active classes `Class 8–10` or expanded grades), Subject (auto-filtered by Board), and Pattern:
   - **Single Choice MCQ**: 4 options with rich KaTeX math support in every choice.
   - **Multi-Correct MCQ**: JEE Advanced grading format (+4 full, +1 partial, -2 incorrect).
   - **Numerical / Integer**: Set exact numerical answer with acceptable delta tolerance ($\pm \delta$).
   - **Assertion & Reason**: Fill Assertion and Reason statements with automatic standard choices.
   - **Matrix Match**: Define Column I and Column II matching pairs.
4. **Avoid Duplicates**: Click `Check Existing (Avoid Duplicates)` to search if an identical or similar question already exists in the institutional repository. If a match is found, click `Load to Edit / Clone` instead of creating duplicates.
5. In the **Step-by-Step Solution Studio** tab, author the 6-stage solution (Given Data $\to$ Governing Law $\to$ Derivation $\to$ Substitution $\to$ Justification $\to$ Common Trap).
6. Click **Save & Publish Question**.

### 5.6 Creating Formula Revision Sheets & Standalone Formulas
1. Navigate to **Curriculum & Syllabi** (`/faculty?tab=curriculum`) or Admin Taxonomy (`/admin?tab=taxonomy`).
2. Click **`Formula Studio (313+)`**.
3. Type formula title, chapter, subject, and LaTeX code with real-time visual KaTeX preview.
4. Add variable breakdown rows (Symbol, Physical Meaning, SI Unit).
5. Click **Check Existing Formulas** to verify against the 529+ master formula database.
6. Click **Export PDF Cheat Sheet** to generate a high-resolution, printable formula cheat sheet for student exam revision.

### 5.7 Chapter Syllabus & Dynamic Learning Block Composer
1. In **Curriculum & Syllabi** (`/faculty?tab=curriculum`), click **`Chapter Syllabi`**.
2. Select target board, grade, and subject chapter.
3. Write chapter overviews, learning objectives, and board exam weightage (%).
4. Click **`Attach Dynamic Block`** to embed interactive components without coding:
   - **Formula Callouts** with derivation steps.
   - **Interactive Parameter Sliders** for live student experimentation.
   - **Scientific Coordinate Graphs** with live crosshair coordinates.
5. Click **Save Chapter Syllabus**.

### 5.8 Scientific Coordinate Graph Plotter
1. Inside any rich editor or question studio toolbar, click **`Graph`** or **`Curves`**.
2. Select curve preset (Uniform Acceleration, Projectile Parabola, Harmonic Wave, Isotherm, or Gaussian Bell Curve) or choose Custom Function ($y = f(x)$).
3. Adjust parameter sliders ($A$, $B$) and axis labels.
4. Check **Shade Area Under Curve** to visually depict calculus definite integration ($\int v \, dt$).
5. Use **Zoom In (`+`)**, **Zoom Out (`-`)**, and **View Reset (`⟲`)** to frame the plot.
6. Click **`Insert Graph`** to embed the high-resolution vector SVG graph directly into the problem statement or solution.

---

## 6. Media & Storage Best Practices (Rules 7.1 – 7.4)

1. **Strictly PDF Compression with iLoveAPI (Rule 7.1):**
   `ILOVEAPI_SECRET_KEY` is strictly reserved for academic PDFs (DPP worksheets, chapter banks, OMR reports). Never invoke iLoveAPI for images.
2. **Client-Side Lossless Image Compression (Rule 7.2):**
   Every image uploaded through `ImageUploadField` passes through browser-side canvas optimization before uploading to Cloudinary (`CLOUDINARY_CLOUD_NAME=boy73zrl`).
3. **Cloudflare R2 Object Store (Rule 7.3):**
   All academic PDF artifacts and mock papers reside in Cloudflare R2 zero-egress buckets.
4. **Mandatory Dimensions (Rule 7.4):**
   - Hero Banners: `1920 × 1080 px (16:9)`
   - Cohort Cards: `1200 × 800 px (3:2)`
   - Campus Amenities: `1200 × 800 px (3:2)`
   - Student Topper Portraits: `600 × 600 px (1:1 Square)`

---
*Maintained by Guide My Prep Directorate of Academic Systems.*
