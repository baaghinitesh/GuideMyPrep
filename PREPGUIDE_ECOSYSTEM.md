# PrepGuide & PrepGuide Lite Ecosystem — Free Online Exam Portal & Guide My Prep Companion

<div align="center">

<img src="./assets/logos/prepguide-detailed-logo.png" alt="PrepGuide — Prepare to Succeed" width="320" />

<br/>

<img src="./assets/diagrams/partners-showcase-strip.png" alt="PrepGuide Lite, Guide My Prep & Launch Your Concept Partners" width="820" />

</div>

---

## 1. Ecosystem Architecture: Three Pillars Working Together

The **PrepGuide Ecosystem** connects nationwide free digital test preparation with structured South Kolkata classroom coaching — engineered and operated end-to-end by **Launch Your Concept**:

| Pillar | Platform | Role in Ecosystem | Live URL |
|---|---|---|---|
| **1. Free Test Creation & Study Notes** | **PrepGuide & PrepGuide Lite** | 100% free public platform with **3,000+ ready-made tests already live & added daily**, custom student/teacher test creator, study notes studio, formula sheets, smart search (`⌘K`), and leaderboards for **Classes 1–12** & **28+ Competitive Exams**. | [prepguide.launchyourconcept.com](https://prepguide.launchyourconcept.com) |
| **2. Open Question Bank & CDN** | **EduTest-data** | Public GitHub repository + **Cloudflare Pages Global CDN** serving **3,000+ mock tests**, study notes, and **4× daily automated updates** across **81+ curricula**. | [prepguidedata.launchyourconcept.com](https://prepguidedata.launchyourconcept.com) · [GitHub](https://github.com/baaghinitesh/EduTest-data) |
| **3. Offline Coaching Center + LMS** | **Guide My Prep** | Single Behala Chowrasta coaching campus near National Gems School (Room 1 · Classes 8–10 ICSE, CBSE, WBBSE + Classes 11–12 ONLY Chemistry by The Legendary Sarat Bhandary Sir) + 4-portal enterprise LMS, 529+ Formula Vault, STEM Calculators, OMR diagnostics, and React Native mobile app. | [guidemyprep.com](https://guidemyprep.com) |
| **4. Engineering & Maintenance** | **Launch Your Concept** | Full-stack product architecture, Next.js/MERN/React Native engineering, Cloudflare D1/R2 & Neon Postgres scaling, pSEO automation, and continuous maintenance. | [www.launchyourconcept.com](https://www.launchyourconcept.com) |

---

## 2. Visual Ecosystem Diagrams

<div align="center">
  <img src="./assets/diagrams/ecosystem-architecture.png" alt="PrepGuide Ecosystem Architecture" width="820" />
  <br/><br/>
  <img src="./assets/diagrams/institutions-blended-model.png" alt="Guide My Prep Blended Classroom + Digital Model" width="820" />
  <br/><br/>
  <img src="./assets/diagrams/test-generation-flow.png" alt="Topic-Wise Test Creation & 4x Daily AI Pipeline" width="820" />
</div>

---

## 3. PrepGuide Lite Capabilities (`prepguide.launchyourconcept.com`)

### 3.1 Academic & Exam Coverage (81 Curricula)
- **School Boards (Classes 1–12 across 7 Boards):** CBSE, ICSE, ISC, West Bengal Board (WBBSE / WBCHSE), Maharashtra Board, UP Board, Rajasthan Board.
- **28+ National & State Competitive Exams:**
  - **Engineering & Science:** JEE Main, JEE Advanced, GATE, KVPY, Olympiads (Math & Science)
  - **Medical & Nursing:** NEET UG, NEET PG, AIIMS NORCET
  - **Civil Services & Defense:** UPSC CSE, UPSC CAPF, NDA, CDS
  - **SSC, Banking & Railways:** SSC CGL, SSC CHSL, SSC MTS, IBPS PO, IBPS Clerk, SBI PO, RRB NTPC, RRB Group D
  - **Management, Law & University:** CAT, CLAT, CUET UG, CUET PG, CTET, DSSSB

### 3.2 Technical & Offline-First Highlights
- **7 Question Types:** MCQ, MSQ (multiple select), True/False, One Word, Short Answer, Essay, and Large Passage questions.
- **6 Study Sections:** Tests, Chapter Notes, PDF Books, Quick Formula Sheets, Extra Resources, and Performance Analytics.
- **Topic-Wise Tabbed Exam Engine:** Questions sharing a `subject`/`section` tag automatically group into clickable top section tabs (`ExamHeader`, `PalettePanel`, `ScrollableTabStrip`) mirroring official NTA / NORCET CBT screens.
- **Smart Text-to-Question Parser:** Educators paste raw text with `Topic:` / `Section:` headers for instant bulk test generation.
- **Offline PWA + IndexedDB:** Resilient exam attempts survive dropped internet connections and resume cleanly.
- **Lazy-Loaded KaTeX Math Engine:** High-speed inline and block LaTeX equations without heavy initial bundle bloat.
- **Command Search (`⌘K`) & `/search`:** Sub-30ms hybrid in-memory search across **3,000+ live mock tests**, topic hubs, and study notes (new tests added daily).
- **Crawler SSR & 53+ Custom OG Cards:** `vercel.json` bot rewrites serve pre-rendered HTML + Schema.org JSON-LD (`Quiz`, `FAQPage`, `Course`, `SearchResultsPage`) and `/sitemap.xml` with image tags.

---

## 4. PrepGuide Lite App Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://prepguide.launchyourconcept.com/classes">
        <img src="./assets/app-screenshots/prepguide-lite/class-competitive-listscreen.png" alt="PrepGuide Lite Classes & Competitive Exams Explorer" width="420" />
      </a><br/>
      <strong>Classes 1–12 &amp; 28+ Competitive Exams Directory</strong><br/>
      <sub>Browse 7 school boards and national exams with live test &amp; note counts.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://prepguide.launchyourconcept.com/create-test">
        <img src="./assets/app-screenshots/prepguide-lite/advance-testcreation-screen.png" alt="PrepGuide Lite Topic-Wise Test Creation Studio" width="420" />
      </a><br/>
      <strong>Topic-Wise Manual &amp; Bulk Test Creation Studio</strong><br/>
      <sub>Assign topic tabs, LaTeX math, negative marking &amp; instant CDN publish.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://prepguide.launchyourconcept.com/exam/norcet">
        <img src="./assets/app-screenshots/prepguide-lite/exam-screen.png" alt="PrepGuide Lite Tabbed Exam Interface" width="420" />
      </a><br/>
      <strong>NTA / NORCET Pattern Tabbed CBT Interface</strong><br/>
      <sub>Section tabs, question palette states, timer sync, hints &amp; offline save.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://prepguide.launchyourconcept.com/leaderboard">
        <img src="./assets/app-screenshots/prepguide-lite/leaderboard-screen.png" alt="PrepGuide Lite Real-Time Leaderboard" width="420" />
      </a><br/>
      <strong>Global, Class, Exam &amp; Per-Test Leaderboards</strong><br/>
      <sub>Tie-broken rankings by score, accuracy percentage, and completion speed.</sub>
    </td>
  </tr>
</table>

---

## 5. How Guide My Prep & PrepGuide Lite Connect

- **Prospective & Enrolled Students** at Guide My Prep Behala practice unlimited chapterwise tests and national competitive papers on **PrepGuide Lite** (`prepguide.launchyourconcept.com`) and **Guide My Prep** (`guidemyprep.com/tests`) at **₹0 cost**.
- **Official Readiness Diagnostic:** Students preparing for Guide My Prep admission can attempt the [Guide My Prep Intro & PCMB Readiness Quiz](https://prepguide.launchyourconcept.com/material/prepguide-institutions-intro-readiness-quiz-9e4c7a50) hosted directly on the PrepGuide CDN.
- **Dedicated Ecosystem Hub:** Explore the interactive web bridge at [guidemyprep.com/prepguide](https://guidemyprep.com/prepguide).
