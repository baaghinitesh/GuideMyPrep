# 11 — Role-Based Access Control (RBAC) & Four-Portal Access Architecture

> **Public Architecture Reference** — Credentials, secrets, and private user records are strictly excluded from this public showcase repository and configured via secure environment variables on the production deployment.

---

## 1. Strict Four-Portal Surface Topology

Guide My Prep enforces strict separation of concerns across **4 dedicated portal surfaces**, ensuring parents, students, faculty, counselors, and administrators only access data authorized for their role:

| Surface | Route | Target Audience | Key Capabilities |
|---|---|---|---|
| **1. Public Marketing & Study Hub** | `/` · `/courses` · `/admissions` · `/mentors` · `/sarat-sir` · `/nitesh-jha` · `/announcements` · `/learn` · `/calculators` · `/tests` | Prospective Students, Parents & Search Crawlers | Course & fee estimator, Meet The Team & Sarat Sir hubs, live batch routine, 529+ formulas, STEM calculators, free diagnostic booking, 177-PIN Kolkata directory |
| **2. Master Admin Operations Console** | `/admin` | Center Directors, Admins & Academic Counselors | 9-stage Admissions CRM Kanban, 1-click Lead-to-Student conversion, CSP Timetable Conflict Resolver, Fee Ledger & Receipts, Faculty HR, Audit Trail, CMS |
| **3. Faculty Academic Console** | `/faculty` · `/teacher` | Subject Specialists (Physics, Chemistry, Math, Biology, Computer) | Today's shift countdown, 1-click roll-call attendance lock, DPP worksheet uploader, OMR/exam batch mark entry, teaching workload log, doubt desk |
| **4. Unified Student & Parent Portal** | `/portal` | Enrolled Students & Parents (Shared Single Login) | Batch timetable countdown, color-coded attendance calendar, transparent fee ledger & receipts, OMR percentiles & rank diagnostics, DPP submissions, online CBT player |

---

## 2. Granular RBAC Permission Matrix

| Capability / Endpoint Scope | Student & Parent | Faculty | Counselor / Center Manager | Master Admin |
|---|---|---|---|---|
| **Public Courses, Formulas, Calculators, Tests** | Read | Read | Read | Full |
| **Own Attendance, Fee Ledger & OMR Reports** | Read | — | Read | Full |
| **Roll-Call Attendance Submit & Lock** | — | Assigned Batches | Override | Full |
| **DPP & Study Material Upload (Cloudflare R2)** | Read / Submit | Assigned Subjects | Read / Moderate | Full |
| **Admissions CRM Pipeline & Lead Conversion** | — | — | Read / Write | Full |
| **Fee Payment Recording & Receipt (`RCP-YYYY-XXXX`)** | View Receipts | — | Issue / Print | Full |
| **Batch Creation, CSP Timetable & Audit Logs** | — | — | View | Full |
| **Academic Taxonomy Expansion (Classes 6–12, JEE/NEET)** | — | — | View | Full |

---

## 3. Security & Privacy Guardrails

- **Master Admin Non-Lockout Guarantee:** Primary administrative governance cannot be accidentally revoked or locked out.
- **JWT Session & Invalidation:** Passwords are salted and hashed with `bcryptjs`; password changes immediately invalidate prior JWT tokens.
- **Immutable Audit Trail:** All administrative updates, deletions, fee overrides, and role changes are recorded in an immutable `AuditLog` collection.
- **Zero-Egress Student Privacy:** Student personal records, phone numbers, and fee ledgers are never exposed to unauthenticated routes or public sitemaps (`robots.txt` strictly disallows `/admin`, `/portal`, `/faculty`, `/teacher`, and `/api/auth`).
- **Unified Student + Parent Transparency:** Parents share the Student Portal (`/portal`) directly so attendance alerts, fee receipts, and OMR rank analytics stay 100% transparent without fragmented secondary logins.
