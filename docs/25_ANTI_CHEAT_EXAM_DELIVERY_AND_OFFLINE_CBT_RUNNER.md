# 25 — Guide My Prep ANTI-CHEAT EXAM DELIVERY & OFFLINE CBT RUNNER

---

## 1. High-Concurrency Exam Delivery Challenges

Online examinations for high-stakes competitive benchmarks (JEE Main, JEE Advanced, NEET-UG, WBJEE) encounter five acute hazards:
1. **Clock Tampering:** Manipulating device clocks to gain illicit exam time or unlock papers early.
2. **Cron Lag 404 Hazard:** Scheduling paper deployment to the exact second of exam start, causing 404 spikes during massive traffic rushes.
3. **Inspect Element Cheating:** Exposing correct options or solution rationales in client-side JSON payloads before submission.
4. **Network Dropouts:** Flaky mobile 4G/WiFi connections in rural zones causing total loss of student progress.
5. **Database Lock Exhaustion:** Thousands of simultaneous exam submissions locking the primary operational database.

---

## 2. 3-Tier Exam Architecture (`server/services/testPublisherService.js`)

```mermaid
graph TD
    ExamDoc[Master Exam Definition] --> Publisher[testPublisherService.publishTest]
    
    Publisher -->|Physical Sanitization| PublicPaper[Public Paper JSON]
    Publisher -->|Separate Encryption| MasterKey[Master Key JSON]
    
    PublicPaper -->|R2 CDN Bucket| R2_Public["tests/{id}/public_paper.json<br/>(No answers, No explanations)"]
    MasterKey -->|R2 Private Prefix| R2_Private["master-keys/{id}.json<br/>(Correct answers & marking rules)"]
    
    Student[Student Browser] -->|Pre-loads 15m early| R2_Public
    Student -->|Completes Exam| SubmitAPI[POST /api/tests/{id}/submit]
    SubmitAPI -->|Loads| R2_Private
    SubmitAPI -->|In-Memory Scoring| Scorer[Instant Evaluator]
    Scorer -->|Atomic Insert| NeonPG[(Neon PostgreSQL: exam_submissions)]
```

| Tier Mode | Intended Delivery | Access Control | Anti-Cheat Enforcement |
|---|---|---|---|
| **1. `public_practice`** | 24/7 Practice Tests, Solved Papers | Public R2 CDN; physical strip of answers/explanations | Client cannot inspect answers; solutions unlocked only post-evaluation |
| **2. `scheduled_live`** | Sunday All-India Mocks, Diagnostics | Pre-staged in R2 CDN; locked until monotonic server start time | Monotonic clock handshake; strict server timestamp cutoff (+60s grace) |
| **3. `restricted_signed_url`** | Scholarship Screening, Private Cohorts | HMAC-SHA256 Signed Access Token with cryptographic expiry | Access forbidden without valid signature; dynamic `noindex` crawler header |

---

## 3. Monotonic NTP Clock Handshake (`GET /api/tests/time`)

Countdown clocks must never rely on local JavaScript `new Date()`. The platform enforces monotonic time synchronization:

1. Client queries `GET /api/tests/time` recording `t0 = performance.now()`.
2. Server responds with `serverUtcTimestamp`. Client records `t1 = performance.now()`.
3. Client computes round-trip latency $\Delta t = t_1 - t_0$ and the server offset:
   $$\text{serverOffset} = \left(\text{serverUtcTimestamp} + \frac{\Delta t}{2}\right) - t_1$$
4. The CBT countdown timer advances strictly via monotonic `performance.now() + serverOffset`. OS clock adjustments have zero effect on remaining time.
5. Submission endpoint enforces hard boundary:
   $$\text{submissionUtc} \le \text{scheduledEndTime} + 60\text{ seconds}$$

---

## 4. Browser IndexedDB Local Exam Engine (`GUIDE_MY_PREP_CBT_EXAM_STORE`)

Implemented in `next-client/lib/indexedDbExam.ts`:
- **Store Name:** `GUIDE_MY_PREP_CBT_EXAM_STORE` / `exam_sessions`.
- **Atomic Local Persistence:** Answers (`answers`), review tags (`markedForReview`), and current question pointer persist immediately into IndexedDB on every click.
- **Fault Recovery:** If browser crashes, laptop battery dies, or tab is refreshed, the session restores instantly with zero lost answers.

---

## 5. NTA Standard Question Palette (`QuestionPalette.tsx`)

Complies with the National Testing Agency (NTA JEE/NEET) color standard:

| Status Code | Palette Color | Institutional Meaning |
|---|---|---|
| **Not Visited** | Silver / Gray (`var(--bg-card)`) | Candidate has not visited the question yet. |
| **Not Answered** | Coral / Red (`#ef4444`) | Visited but no option selected. |
| **Answered** | Emerald / Green (`#10b981`) | Option selected and saved. |
| **Marked for Review** | Violet / Purple (`#8b5cf6`) | Flagged for review; no option selected. |
| **Answered & Marked** | Indigo with Green Dot (`#6366f1`) | Option selected, but flagged for final verification. |

---

## 6. Neon PostgreSQL Ingestion (`server/controllers/testSubmissionController.js`)

To prevent lock contention on MongoDB Atlas M0 during submission surges:
- Submissions are evaluated in memory against `master-keys/{id}.json`.
- Results are inserted directly into **Neon PostgreSQL** table `exam_submissions`:
  ```sql
  INSERT INTO exam_submissions 
  (submission_id, test_id, student_id, student_name, student_email, 
   total_questions, attempted, correct, incorrect, unattempted, 
   score, max_score, percentage, time_taken_seconds, answers_payload, submitted_at)
  VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16);
  ```
- Detailed student JSON responses are archived into Cloudflare R2 (`submissions/{testId}/{submissionId}.json`).

