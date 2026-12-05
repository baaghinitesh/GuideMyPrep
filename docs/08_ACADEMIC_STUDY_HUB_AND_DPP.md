# 08 — Guide My Prep ACADEMIC STUDY HUB, DPP & DOUBT DESK SPECIFICATION

---

## 1. Study Hub Architecture

The **Guide My Prep Academic Study Hub** provides continuous academic support beyond scheduled lectures. It comprises three core learning workflows:

```mermaid
graph LR
    subgraph Learning Loop
        DPP[1. Daily Practice Problems DPP] --> Eval[2. Faculty Feedback & Solutions]
        Quiz[3. Timed Practice Quizzes] --> Mastery[4. Real-time Skill Diagnostics]
        Doubt[5. 1-on-1 Doubt Desk] --> Resolution[6. Faculty Written Explanations]
    end
```

---

## 2. Daily Practice Problems (DPP) Homework Lifecycle

Daily practice is essential to foundation mastery. The DPP lifecycle enforces consistent homework completion:

### 1. Assignment Creation (Faculty Console)
- Instructors upload 10–15 subject-specific questions following each lecture (`POST /api/dpps`).
- Tagged with Grade (8–12), Board (ICSE, CBSE, WBBSE), Subject, Chapter Name, and Strict Due Date.
- Optional Answer Key PDF is uploaded simultaneously in a locked state.

### 2. Student Submission (Student Portal)
- Students solve problems offline or digitally, take photos, or export a single PDF.
- Uploads are submitted before the deadline via `POST /api/dpps/:id/submit`.
- Late submissions are automatically time-stamped and flagged for counselor review.

### 3. Faculty Evaluation & Marking
- Instructors view a submission roll call (`GET /api/dpps/:id/submissions`).
- Solutions are evaluated with marks (e.g., 9/10) and specific feedback notes (`PUT /api/dpps/submissions/:subId/evaluate`).
- Marks sync directly into the student's longitudinal homework performance record.

### 4. Answer Key Unlock
- Once the submission deadline passes, the official step-by-step Answer Key PDF unlocks automatically on the Student Portal.

---

## 3. Interactive Practice Quiz Player

For speed drills and concept reinforcement, students take timed online quizzes:

- **Timed Duration:** Standard 15-minute or 30-minute countdown with automatic submission on timer expiration.
- **Immediate Scoring:** The backend auto-evaluates submitted options upon completion (`POST /api/quizzes/:id/submit`).
- **Comprehensive Explanations:** Every question features detailed textual and formulaic explanations explaining why the selected option is correct or incorrect.

---

## 4. Academic Doubt Desk

The Doubt Desk guarantees that no student leaves a difficult concept unresolved:

### Ticket Workflow
1. **Ticket Creation (`POST /api/doubts`):**
   - Student enters Subject, Chapter, detailed problem description, and optional photo attachment of their handwritten attempt.
   - Status initialized to `open`.
2. **Faculty Resolution Queue (`GET /api/doubts`):**
   - Filtered by subject specialty and batch.
   - Instructors compose written explanations, attach diagrams, and submit answers via `PUT /api/doubts/:id/answer`.
3. **Notification & Verification:**
   - Instant in-app notification alerts the student that their doubt has been resolved.
   - Student can rate the explanation or mark the ticket as resolved.

---

## 5. Public Academic Learning Vault (`/learn`) & Multi-Tier Curriculum Engine

The **Guide My Prep Academic Vault** (`/learn`) is the public academic knowledge repository providing open access to curricula, syllabi, formula handbooks, axiomatic proofs, and verified question banks across CISCE (ICSE/ISC), CBSE, and State Boards.

### 5.1 Dynamic 5-Tier Hierarchical Depth Architecture
The repository resolves URLs deterministically through an App Router dispatcher (`CurriculumHub.tsx`):

```text
/learn                                          ── Level 0: Master Academic Vault
  ├── /learn/[board]                            ── Level 1: Board Hub (BoardHubView.tsx)
  │     ├── /learn/[board]/[grade]              ── Level 2: Grade Hub (GradeHubView.tsx)
  │     │     ├── /learn/.../[subject]          ── Level 3: Subject Hub (SubjectHubView.tsx)
  │     │     │     ├── /learn/.../[chapter]    ── Level 4: Chapter Hub (ChapterHubView.tsx)
  │     │     │     │     └── /learn/.../[topic]── Level 5: Topic Mastery (TopicMasteryView.tsx)
```

1. **Level 0 (`/learn` — Master Vault):**
   - High-contrast board selection cards (CBSE, ICSE & ISC, WBBSE) with official council tags and direct stage links.
   - Top quick-action cards for the **Public Solved Question Bank** (4,500+ solved questions) and **Zero-Login Study Materials** (180+ formula sheets).
   - High-contrast interactive school classes & competitive exams tab switcher (`EduClassCards.tsx`).
2. **Level 1 (`/learn/[board]` — Board Hub):**
   - Official board alignment badges (e.g. `CISCE Council Aligned`, `National Board Curriculum`).
   - Council-prescribed books repository (Selina Concise Physics/Chemistry/Biology, ML Aggarwal Mathematics, NCERT Exemplar).
   - Grouped grades directory (Middle School Classes 6–8, High School Classes 9–10, Senior Secondary Classes 11–12, Droppers & Repeaters).
   - Official 2025 specimen question papers with instant download links.
3. **Level 2 (`/learn/[board]/[grade]` — Grade Hub):**
   - Stage progression synopsis (e.g., Middle School Pre-Board Acceleration).
   - Core subject pathways styled in distinct thematic color cards (Mathematics = Gold, Physics = Sapphire, Chemistry = Emerald, Biology = Rose).
   - Complete formula handbooks and master DPP practice packs.
4. **Level 3 (`/learn/[board]/[grade]/[subject]` — Subject Hub):**
   - Complete chapter breakdown with unit tags, marks weightage chips (e.g. `8–10 Marks`), and derivation counters.
   - Dynamic synchronization with `/api/taxonomy?type=chapter` via `serverFetch` to automatically display custom chapters authored in the Admin or Faculty consoles.
5. **Level 4 (`/learn/[board]/[grade]/[subject]/[chapter]` — Chapter Hub):**
   - Chapter synopsis, core governing formulas, and key concepts breakdown.
   - Topic exploration cards with estimated study durations.
   - Dynamic synchronization with `/api/taxonomy?type=topic` via `serverFetch`.
   - Downloadable revision notes, formula cheat sheets, and 25-minute chapter diagnostic tests.
6. **Level 5 (`/learn/.../[topic]` — Deep Topic Mastery):**
   - **Axiomatic KaTeX Derivations (`TopicDerivationsList.tsx`):** Rigorous step-by-step mathematical proofs with initial axioms, transposition properties, and verification tests.
   - **Interactive Live Equation Solver (`TopicInteractiveSolver.tsx`):** Real-time algebraic calculation workbench supporting linear forms ($ax + b = c$), variables on both sides ($ax + b = cx + d$), and fractional expressions. Features step-by-step traces, preset buttons, and dynamic $\text{LHS} = \text{RHS}$ validation banners.
   - **Contextual Solved Questions Deck (`TopicPracticeDeck.tsx`):** Multi-difficulty practice problems dynamically merged with live questions from `/api/questions` authored by teachers.
   - **Formula Cheatsheet (`TopicKeyFormulas.tsx`):** One-click copyable KaTeX formula cards.
   - **Adjacent Topic Traversal:** Seamless sequential navigation through chapter curriculum modules.

### 5.2 Embedded Compact Breadcrumbs Standard
To eliminate visual clutter on public pages, standalone breadcrumb bars (which previously occupied 60–80px of vertical space and wrapped awkwardly on mobile devices) have been removed. Sleek, compact breadcrumb paths are embedded directly inside the Hero Header banners across all views, shifting primary page content up (`pt-1 pb-12`).

### 5.3 KaTeX Math Parsing Delimiter Sanitation (`MathRenderer.tsx`)
Outer LaTeX delimiters (`$$`, `$`, `\[`, `\]`, `\(`, `\)`) are sanitized via `cleanMathString()` before being passed into `katex.renderToString()`. This prevents KaTeX syntax exceptions and eliminates red monospace parser fallback errors.

