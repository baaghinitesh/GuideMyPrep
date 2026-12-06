# 05 — Guide My Prep ADMISSIONS CRM & APPLICANT PORTAL SPECIFICATION

---

## 1. Admissions Pipeline Architecture

The **Guide My Prep Admissions CRM** adapts enterprise admissions workflows (inspired by Meritto and LeadSquared) specifically tailored for high-touch, small-batch educational institutes. It manages the entire lead lifecycle from initial inquiry capture to active student enrollment.

```mermaid
graph LR
    Inquiry[Inbound Web Form / Walk-in] --> NewLead[1. New Lead]
    NewLead --> Contacted[2. Contacted]
    Contacted --> Counsel[3. Counseling Scheduled]
    Counsel --> Demo[4. Demo Class]
    Demo --> Diag[5. Diagnostic Test]
    Diag -->|1-Click Convert| Enrolled[6. Admitted / Enrolled]
    Diag -->|Drop Out| Lost[7. Lost / Churned]
```

---

## 2. The 9-Stage Kanban Pipeline

Admissions counselors manage prospects across a visual drag-and-drop Kanban board (`next-client/components/admin/LeadsTab.tsx`):

| Pipeline Stage | Semantic Badge | Stage Definition & Mandatory Action |
|---|---|---|
| **New Lead** | `badge-blue` | Raw inbound inquiry from website form or WhatsApp click. SLA: First call within 4 hours. |
| **Contacted** | `badge-purple` | Counselor conducted preliminary phone qualification with parent. |
| **Counseling Scheduled** | `badge-amber` | In-person academic consultation booked at the South Kolkata campus. |
| **Demo Scheduled** | `badge-teal` | Student scheduled to attend a trial session in Classroom 1, 2, or 3. |
| **Diagnostic Test Given** | `badge-indigo` | Student completed baseline diagnostic aptitude test; OMR score evaluated. |
| **Fee Structure Sent** | `badge-violet` | Customized fee schedule and installment plan transmitted to parent. |
| **Admitted / Enrolled** | `badge-green` | Tuition fee paid; converted to active student with batch assignment. |
| **Follow-Up Deferred** | `badge-yellow` | Parent requested call back after school exams (date-tagged in calendar). |
| **Closed / Lost** | `badge-rose` | Churned lead; mandatory loss reason logging (competitor, fees, location). |

---

## 3. The 1-Click Lead Conversion Engine

The core operational innovation of the CRM is the atomic conversion endpoint (`POST /api/leads/:id/convert`):

```mermaid
sequenceDiagram
    autonumber
    actor Counselor as Admissions Counselor
    participant UI as Admin CRM Interface
    participant API as Express /api/leads/:id/convert
    participant DB as MongoDB Atlas
    actor Student as Enrolled Student

    Counselor->>UI: Click "Convert to Enrolled Student"
    UI->>API: POST { leadId, batchId, feePlan, rollNo }
    API->>DB: Atomic Counter: Generate GuideMyPrep-STUDENT-xxx
    API->>DB: Create Student Document with linked Batch
    API->>DB: Create User Auth Record (role: "student", hash password)
    API->>DB: Update Lead status to "admitted"
    API->>DB: Record immutable AuditLog event
    API-->>UI: { success: true, studentId: "GuideMyPrep-STUDENT-103" }
    UI-->>Counselor: Show Success Voucher & Credentials Modal
    API-)Student: Portal Account Activated
```

### Conversion Guarantee
- Generates an official sequential student registration ID (`GuideMyPrep-STUDENT-xxx`).
- Provisions portal authentication credentials (`student@guidemyprep.edu.in` / DOB password).
- Immediately binds the student into the designated batch roster (respecting the Admin-configured room capacity, default 25 seats).
- Marks the CRM lead stage to `admitted` with timestamp attribution.

---

## 4. Candidate Self-Service Portal (`/admissions/status`)

Prospective students and parents can independently track their admission status without contacting the helpdesk:

- **Universal Token Lookup:** Search by registered 10-digit mobile phone number or inquiry reference (`APP-XXXXXX`).
- **Self-Service Test Booking:** 1-click booking for baseline diagnostic aptitude tests into available classroom slots.
- **Document Submission:** Direct upload of previous school marksheets and student ID proof to Cloudinary.
- **Stage Progress Tracker:** Visual milestone bar displaying current progress (`Application Received` $\to$ `Counseling` $\to$ `Diagnostic` $\to$ `Seat Offered`).

