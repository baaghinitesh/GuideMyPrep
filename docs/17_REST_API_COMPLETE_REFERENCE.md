# 17 — Guide My Prep PLATFORM COMPLETE REST API REFERENCE

**Base URL:** `http://localhost:5000/api`  
**Authentication Scheme:** Bearer Token (`Authorization: Bearer <jwt_token>`)  
**Data Format:** JSON (`Content-Type: application/json`)  
**Standard Error Envelope:** `{ "success": false, "message": "Detailed error message" }`

---

## 1. Authentication & Identity (`/api/auth`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/login` | Public | Authenticate user (Admin, Faculty, Student, Staff) via Email/Phone/ID + Password or Date of Birth (DOB). Returns signed JWT. |
| `GET` | `/api/auth/me` | Authenticated | Fetch active user's profile, role, and permission scopes. |
| `POST` | `/api/auth/student-register` | Public | Self-registration for enrolled students with sequential ID generation (`GuideMyPrep-STUDENT-xxx`). |
| `PATCH` | `/api/auth/change-password` | Authenticated | Authenticated user changes current password; updates `passwordChangedAt` and invalidates old tokens. |
| `POST` | `/api/auth/forgot-password` | Public | Multi-channel password recovery: verifies Student via Academic DOB (`mode: 'dob'`) or dispatches SHA-256 token and 6-digit OTP (`mode: 'token'`). |
| `POST` | `/api/auth/verify-reset-token` | Public | Validates whether a password reset token is active and unexpired. |
| `POST` | `/api/auth/reset-password` | Public | Resets user password using valid token, updates `passwordChangedAt`, clears tokens, and returns active session JWT. |
| `DELETE` | `/api/auth/delete-account` | Authenticated | Student self-account deletion with password confirmation. |

---

## 2. Institutional Metrics & Dashboard (`/api/admin` & `/api/metrics`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/admin/metrics` | Admin / Counselor | Institutional KPIs: active students vs 166-target, monthly revenue vs ₹2.5L target, burn rate, and lead counts. |
| `GET` | `/api/admin/audit-log` | Master Admin | Paginated security audit trail of administrative mutations. |
| `GET` | `/api/admin/faculty-payout` | Admin | Monthly faculty compensation summary, teaching hours, and burn rate. |
| `GET` | `/api/metrics` | Admin (`revenue:read`) | High-level metrics endpoint for financial and operational dashboards. |

---

## 3. Executive, Academic & Operational Analytics (`/api/analytics`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/analytics/executive` | Authenticated | Executive dashboard: revenue run-rate, active enrollment, capacity occupancy, and risk breakdown. |
| `GET` | `/api/analytics/enrollment` | Authenticated | Multi-channel lead acquisition funnel, conversion velocities, and grade-wise distribution. |
| `GET` | `/api/analytics/financial` | Admin (`revenue:read`) | Cash flow, gross collections, outstanding receivables, and faculty payroll burn. |
| `GET` | `/api/analytics/academic` | Faculty / Admin (`tests:read`) | Test score trends, subject difficulty curves, topper milestones, and batch percentiles. |
| `GET` | `/api/analytics/retention` | Authenticated | Longitudinal cohort retention metrics, student risk flags, and attendance correlations. |

---

## 4. Admissions CRM & Kanban Pipeline (`/api/leads`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/leads` | Counselor / Admin | Fetch leads list/Kanban cards with optional stage, source, grade, or board filter. |
| `POST` | `/api/leads` | Public / Auth | Submit inbound admission inquiry with sequential `INQ-YYYY-XXXX` ID. |
| `GET` | `/api/leads/:id` | Counselor / Admin | Get lead details including communication log and counselor notes. |
| `PATCH` | `/api/leads/:id` | Counselor / Admin | Update lead stage, appointment date, or counselor notes. |
| `POST` | `/api/leads/:id/convert` | Counselor / Admin | **1-Click Conversion:** Converts lead to enrolled student, creates user credentials, and links batch. |
| `DELETE` | `/api/leads/:id` | Admin | Remove inquiry record from CRM. |

---

## 5. Candidate Self-Service Admissions (`/api/applicants`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/applicants/status/:identifier` | Public | Real-time candidate application lookup by mobile phone number or reference token (`APP-XXXXXX`). |
| `POST` | `/api/applicants/:id/schedule-test` | Public | Candidate self-service booking for baseline diagnostic aptitude test into available slots. |
| `POST` | `/api/applicants/:id/documents` | Public | Candidate self-service upload of verification documents to Cloudinary. |

---

## 6. Batches, Timetable & CSP Solver (`/api/batches`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/batches` | Public | List all active batches with dynamic room assignments, slots, faculty, fees, and enrolled student counts. |
| `GET` | `/api/batches/matrix` | Public | Complete classroom timetable matrix across all Admin-configured active rooms and time shifts. |
| `GET` | `/api/batches/rooms-config` | Public | List configured campus classrooms, names, capacities, floors, and available operating days (`?includeInactive=true` for Admin). |
| `PUT` | `/api/batches/rooms-config` | Admin (`batches:write`) | Add, rename, resize capacities, toggle maintenance/active status, or configure operating days for classrooms. |
| `GET` | `/api/batches/slots-config` | Public | List configured institutional shift slots, timings, tags, and operating days. |
| `PUT` | `/api/batches/slots-config` | Admin (`batches:write`) | Add, edit, or customize shift labels, start/end times, notes, and operating days. |
| `GET` | `/api/batches/slot-matcher` | Public | Student slot matcher to find non-conflicting batches for specific school hours. |
| `GET` | `/api/batches/:id` | Public | Detailed batch syllabus, scheduled sessions, and enrolled roster. |
| `POST` | `/api/batches` | Admin (`batches:write`) | Create batch with real-time room availability, capacity, room collision, and faculty double-booking validation. |
| `POST` | `/api/batches/generate-timetable` | Admin (`batches:write`) | **Backtracking CSP Timetable Solver:** Constraint Satisfaction solver dynamically using live `rooms_config` and `timetable_slots`. |
| `GET` | `/api/batches/substitutes` | Authenticated | Query intelligent faculty substitute recommendations based on subject match and workload balance. |
| `POST` | `/api/batches/substitutes/assign` | Admin (`batches:write`) | Dispatch emergency faculty substitution to an active batch session. |
| `PUT` | `/api/batches/:id` | Admin (`batches:write`) | Update batch parameters, assigned faculty, room, or syllabus milestones. |
| `DELETE` | `/api/batches/:id` | Admin (`batches:delete`) | Deactivate or archive batch. |

---

## 7. Course Programs & Academic Tracks (`/api/courses`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/courses` | Public | Browse course catalog with filters for board (ICSE, CBSE, WBBSE), stream, and grade. |
| `GET` | `/api/courses/:id` | Public | Course syllabus, module progression, prerequisites, and installment plans. |
| `POST` | `/api/courses/check-prerequisites` | Authenticated | Validate candidate eligibility against academic prerequisites. |
| `POST` | `/api/courses` | Admin (`batches:write`) | Create new course program offering. |
| `PUT` | `/api/courses/:id` | Admin (`batches:write`) | Edit course program curriculum, pricing tiers, or prerequisites. |
| `DELETE` | `/api/courses/:id` | Admin (`batches:delete`) | Archive or remove course program. |

---

## 8. Students, 360° Profile & Risk Engine (`/api/students`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/students` | Admin / Staff (`students:read`) | Student directory with search, batch, board, grade, and risk tier filters. |
| `GET` | `/api/students/at-risk` | Admin / Staff (`students:read`) | **ABC Predictive Risk Model:** Lists Tier 2 and Tier 3 at-risk students ($R_i \ge 0.35$). |
| `GET` | `/api/students/:id/360` | Admin / Staff (`students:read`) | **Unified 360° Student Profile:** Comprehensive dossier uniting academic trajectory, attendance compliance, fees, and doubt history. |
| `GET` | `/api/students/:id/portal` | Student / Parent | Unified student/parent portal payload: profile, OMR scores, DPPs, attendance, and fee vouchers. |
| `GET` | `/api/students/:id` | Admin / Staff (`students:read`) | Standard student record and contact details. |
| `POST` | `/api/students` | Admin (`students:write`) | Enroll new student with atomic sequential ID generation (`GuideMyPrep-STUDENT-xxx`). |
| `PATCH` | `/api/students/:id/verify-doc` | Admin (`students:write`) | Verify or reject student admission documents with audit notes. |
| `PUT` | `/api/students/:id` | Admin (`students:write`) | Update student profile, academic board, assigned batch, or concession fee plan. |
| `DELETE` | `/api/students/:id` | Admin (`students:delete`) | Delete student record and cascade credential deactivation. |

---

## 9. Fee Ledger & Financial Vouchers (`/api/fees`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/fees` | Admin / Accounts | List fee transactions with status filters (`paid`, `pending`, `overdue`), search, and defaulter metrics. |
| `GET` | `/api/fees/student/:studentId` | Student / Parent / Admin | Fetch student's billing ledger, payment receipts, total paid, and outstanding balance. |
| `POST` | `/api/fees` | Admin / Accounts | Record tuition payment, issue branded receipt (`RCP-YYYY-XXXX`), and update ledger. |

---

## 10. Exam Engine, Multi-Scale Scoring & Transcripts (`/api/tests`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/tests` | Faculty / Admin (`tests:read`) | Query test results with batch, student, grade, or subject filter. |
| `GET` | `/api/tests/:id` | Faculty / Admin (`tests:read`) | Single test result score breakdown. |
| `GET` | `/api/tests/student/:studentId/composite` | Authenticated | **Multi-Scale Conversion:** Normalized scores across CBSE 9-point scale, ICSE, and State Board scales. |
| `GET` | `/api/tests/student/:studentId/transcript` | Authenticated | **Cumulative Academic Transcript:** Generate official GPA transcript with class rank history and percentile diagnostics. |
| `POST` | `/api/tests` | Faculty / Admin (`tests:write`) | Record single test result score. |
| `POST` | `/api/tests/batch-entry` | Faculty / Admin (`tests:write`) | **Batch Mark Entry:** Submit marks for entire batch; auto-sorts scores, computes percentages, ranks, and percentiles. |
| `PATCH` | `/api/tests/:id/override` | Faculty / Admin (`tests:write`) | Administrative grade override with required pedagogical justification and audit logging. |
| `PUT` | `/api/tests/:id` | Faculty / Admin (`tests:write`) | Update marks or teacher remarks. |
| `DELETE` | `/api/tests/:id` | Admin (`tests:delete`) | Delete test record. |

---

## 11. OMR Vision Scanner & Psychometrics (`/api/omr`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/omr/templates` | Authenticated | Retrieve standardized OMR bubble sheet layouts (20, 50, 100 questions) with corner registration marker coordinates. |
| `GET` | `/api/omr/item-analysis/:testId` | Faculty / Admin (`tests:read`) | **Classical Test Theory Psychometrics:** Item Difficulty ($p_i$), Discrimination Index ($D_i$), Point-Biserial Correlation ($r_{pbis}$), Cronbach's Alpha ($\alpha$), and distractor analysis. |
| `POST` | `/api/omr/submit-sheet` | Faculty / Admin (`tests:write`) | Submit single student client-side digitized bubble sheet with automated scoring. |
| `POST` | `/api/omr/batch-submit` | Faculty / Admin (`tests:write`) | Batch ingest OMR grading results with automated ranking. |

---

## 12. Interactive Practice Quizzes (`/api/quizzes`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/quizzes/public` | Public | List active public practice quizzes & mock tests (powers `/tests` dynamically). |
| `GET` | `/api/quizzes` | Student / Faculty / Admin | List practice quizzes filtered by grade and board. |
| `GET` | `/api/quizzes/:id` | Student / Faculty / Admin | Fetch full timed practice quiz with questions and options. |
| `POST` | `/api/quizzes` | Faculty / Admin | Create new quiz with duration, options, correct keys, and explanations. |
| `POST` | `/api/quizzes/:id/submit` | Student | Submit quiz answers; automatically computes percentage and returns explanations. |

---

## 13. Academic Doubt Desk (`/api/doubts`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/doubts` | Student / Faculty / Admin | Query academic doubt tickets (filter by student, batch, subject, status `open`/`answered`). |
| `POST` | `/api/doubts` | Student | Submit 1-on-1 academic question with subject, chapter, problem statement, and optional photo. |
| `PUT` | `/api/doubts/:id/answer` | Faculty / Admin | Submit faculty explanation and mark doubt ticket as `answered`. |

---

## 14. Daily Practice Problems — DPP (`/api/dpps`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/dpps` | Faculty / Student | List DPP worksheets by grade, board, or batch. |
| `POST` | `/api/dpps` | Faculty / Admin | Upload and assign new DPP worksheet with deadline. |
| `GET` | `/api/dpps/:id` | Faculty / Student | Get DPP worksheet download link and answer key. |
| `POST` | `/api/dpps/:id/submit` | Student | Submit completed DPP worksheet solution. |
| `GET` | `/api/dpps/:id/submissions` | Faculty | Review student submissions for a specific DPP. |
| `PUT` | `/api/dpps/submissions/:subId/evaluate` | Faculty | Grade student DPP submission with marks and teacher remarks. |
| `DELETE` | `/api/dpps/:id` | Faculty / Admin | Delete DPP worksheet. |

---

## 15. Attendance & Compliance Engine (`/api/attendance`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/attendance` | Faculty / Admin | Query batch attendance sessions by date and batch ID. |
| `GET` | `/api/attendance/compliance` | Faculty / Admin | **80% Compliance Engine:** Institutional attendance compliance analytics, chronic absentee list, and alerts. |
| `POST` | `/api/attendance` | Faculty / Admin | Record digital attendance roll call for a batch session. |
| `PATCH` | `/api/attendance/:id/lock` | Faculty / Admin | **1-Click Lock:** Finalize and lock attendance register to prevent retrospective edits. |
| `PATCH` | `/api/attendance/:id/unlock` | Admin (`students:write`) | Administrative emergency unlock with audit logging. |

---

## 16. Faculty Teaching Logs & Workload (`/api/faculty-logs`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/faculty-logs` | Faculty / Admin (`facultyLogs:read`) | List faculty teaching timesheet logs and syllabus coverage. |
| `GET` | `/api/faculty-logs/workload` | Faculty / Admin | Workload analytics: aggregate teaching hours, batch coverage, and monthly payroll burn rate. |
| `POST` | `/api/faculty-logs` | Faculty (`facultyLogs:write`) | Submit class teaching log (batch, syllabus topic, hours, DPP review). |
| `PATCH` | `/api/faculty-logs/:id/approve` | Admin (`facultyLogs:write`) | Administrative sign-off of instructor teaching log for payroll clearance. |
| `DELETE` | `/api/faculty-logs/:id` | Admin (`facultyLogs:delete`) | Delete invalid or rejected class log. |

---

## 17. Document Management System — R2 VFS (`/api/documents`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/documents` | Admin / Student | Query academic documents stored in Cloudflare R2 object store across 325 tiers. |
| `POST` | `/api/documents/upload` | Admin | Upload academic document (strictly compressed via iLoveAPI if PDF) to Cloudflare R2. |
| `DELETE` | `/api/documents/:id` | Admin | Delete document from R2 object store and metadata registry. |

---

## 18. Media Storage & Lossless Uploads (`/api/media`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/media/upload` | Admin / Faculty | Upload client-side lossless compressed WebP images to Cloudinary (`boy73zrl`). |
| `GET` | `/api/media` | Admin | List uploaded media assets and metadata. |

---

## 19. Announcements, CMS & Marketing Collections

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/announcements` | Public | List active official notices and circulars. |
| `POST` | `/api/announcements` | Admin / Counselor | Create and publish notice with optional hero banner. |
| `PUT` | `/api/announcements/:id` | Admin / Counselor | Edit notice content, priority, or pinning. |
| `DELETE` | `/api/announcements/:id` | Admin | Permanently delete notice. |
| `GET` | `/api/content` | Public | Fetch live website CMS sections (hero, campus, statistics, about page). |
| `PUT` | `/api/content/:section` | Admin | Update specific CMS section content with instant live synchronization. |
| `GET` | `/api/toppers` | Public | List board toppers and academic high achievers (filter by year and board). |
| `POST` | `/api/toppers` | Admin | Add student topper record with score, rank, and photo. |
| `PUT` | `/api/toppers/:id` | Admin | Update topper record. |
| `DELETE` | `/api/toppers/:id` | Admin | Remove topper record. |
| `GET` | `/api/testimonials` | Public | List student and parent reviews (filter by `featured=true`). |
| `POST` | `/api/testimonials` | Admin | Add testimonial with rating, quote, and author credentials. |
| `PUT` | `/api/testimonials/:id` | Admin | Update testimonial. |
| `DELETE` | `/api/testimonials/:id` | Admin | Delete testimonial. |
| `GET` | `/api/program-categories` | Public | List active curriculum categories (Foundation, Board Booster, Olympiad). |
| `POST` | `/api/program-categories` | Admin | Create program category. |
| `PUT` | `/api/program-categories/:id` | Admin | Update program category. |
| `DELETE` | `/api/program-categories/:id` | Admin | Remove program category. |

---

## 20. Roles & User Provisioning (`/api/roles` & `/api/users`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/roles` | Admin | List all system and custom roles with granular permission mappings. |
| `POST` | `/api/roles` | Master Admin | Create custom staff role. |
| `PUT` | `/api/roles/:id` | Master Admin | Update granular read/write/delete permissions for a role. |
| `GET` | `/api/users` | Admin | List all staff, faculty, and administrator accounts. |
| `POST` | `/api/users` | Master Admin | Provision new staff account. |
| `POST` | `/api/users/faculty` | Master Admin | Quick-provision faculty instructor account. |
| `PUT` | `/api/users/:id` | Master Admin | Edit staff profile or assign new role. |
| `PATCH` | `/api/users/:id/toggle` | Master Admin | Enable/suspend user account access. |
| `DELETE` | `/api/users/:id` | Master Admin | Permanently remove user account. |

---

## 21. Dynamic Academic Taxonomy (`/api/taxonomy`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/taxonomy/flat-catalog` | Public / Admin | Grouped active taxonomy arrays (`boards`, `grades`, `streams`, `exams`, `subjects`, `chapters`, `topics`). Pass `?includeInactive=true` for Admin management. |
| `GET` | `/api/taxonomy` | Public | List taxonomy nodes with optional filters (`parentId`, `type`, `isActive`). |
| `POST` | `/api/taxonomy` | Admin (`taxonomy:write`) | Create dynamic taxonomy node (board, exam, grade, subject, chapter, topic). |
| `PUT` | `/api/taxonomy/:id` | Admin (`taxonomy:write`) | Update taxonomy node attributes, display order, or active state. |
| `DELETE` | `/api/taxonomy/:id` | Admin (`taxonomy:delete`) | Remove taxonomy node with safe cascade validation. |

---

## 22. Anti-Cheat CBT Examination Engine & Submissions (`/api/tests`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/tests/time` | Public | High-precision server UTC timestamp for client monotonic clock handshake. |
| `POST` | `/api/tests/:id/token/verify` | Public / Auth | Cryptographic HMAC-SHA256 exam token validation for restricted live mocks. |
| `POST` | `/api/tests/:id/submit` | Public / Auth | Submit candidate answers, execute in-memory scoring, insert into Neon Postgres, and archive to R2. |

---

## 23. Edge Search & Auto-Suggest (`Cloudflare Worker`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `https://guide-my-prep-search.../search` | Public | Sub-millisecond FTS5 BM25 search querying Cloudflare D1 `guide-my-prep-d1-questions` and `guide-my-prep-d1-curriculum`. |

---

## 24. Master Formula Repository & Academic Compendium (`/api/formulas`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/formulas` | Public | Paginated and filtered retrieval of peer-reviewed academic formulas. Supports query params `q`, `subject`, `grade`, `board`, `page`, and `limit` (up to 2,000 for sitemaps/compendiums). |
| `GET` | `/api/formulas/:slug` | Public | Fetch complete formula record by unique slug, including LaTeX expression, variable breakdowns, derivation steps, conditions, and coordinate graph configuration. |
| `POST` | `/api/formulas` | Faculty / Admin (`tests:write`) | Create a new peer-reviewed formula in the master repository. Validates KaTeX syntax and checks for existing duplicates. |
| `PUT` | `/api/formulas/:id` | Faculty / Admin (`tests:write`) | Update formula metadata, LaTeX expressions, or coordinate graphing parameters with optimistic concurrency control. |
| `DELETE` | `/api/formulas/:id` | Admin (`tests:delete`) | Soft or permanent deletion of an academic formula record with audit logging. |
| `GET` | `/api/formulas/export/pdf` | Faculty / Admin (`tests:read`) | Generate a high-resolution, printable formula revision cheat sheet for chapter distribution. |


