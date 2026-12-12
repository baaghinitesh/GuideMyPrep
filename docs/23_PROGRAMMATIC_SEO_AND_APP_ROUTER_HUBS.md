# 23 — Guide My Prep PROGRAMMATIC SEO & APP ROUTER HUBS

---

## 1. Programmatic SEO (pSEO) Strategy

The **Guide My Prep Programmatic SEO Engine** systematically generates thousands of high-intent, indexable landing pages targeting students and parents searching for competitive exam solutions, board syllabus guides, and chapter-wise mock questions across India.

Instead of hand-crafting thousands of static pages, Next.js 16 App Router catch-all dynamic segments (`[...segments]`) dynamically resolve hierarchical taxonomy paths:

| URL Pattern | Page Intent | Resolved View Component | Schema.org Type |
|---|---|---|---|
| `/sarat-sir` · `/sarat-sir/[slug]` | Senior Chemistry Faculty & Local Hubs | `FacultyLocalLandingView.tsx` | `Person` + `Course` + `FAQPage` |
| `/nitesh-jha` · `/nitesh-jha/[slug]` | CEO & Founder Entity & Local Hubs | `FacultyLocalLandingView.tsx` | `Person` + `EducationalOrganization` + `FAQPage` |
| `/mentors` · `/mentors/[slug]` | Faculty Directory & Dossiers | `MentorsDirectoryClient.tsx` / `MentorDetailView.tsx` | `Person` + `Course` |
| `/coaching-in/[locality]` | 177-PIN South Kolkata & 25km Local Hubs | `CoachingLocalitySections.tsx` | `EducationalOrganization` + `FAQPage` |
| `/announcements/[slug]/[boardClass]` | Exam Booster & Notice pSEO Hubs | `AnnouncementDetailView.tsx` | `EducationEvent` + `Article` + `FAQPage` |
| `/learn/cbse/class-12/physics` | Subject Curriculum Hub | `CurriculumHub.tsx` | `Course` / `LearningResource` |
| `/learn/jee-main/physics/electrostatics` | Chapter Study Hub | `CurriculumHub.tsx` | `LearningResource` |
| `/learn/jee-main/physics/coulombs-law` | Concept Theorem & Formula | `TheoremViewer.tsx` | `Article` + `MathSolver` |
| `/learn/.../q-10492` | Individual Solved Question | `QuestionViewer.tsx` | `QAPage` |
| `/tests/cbse/class-10/mathematics` | Filterable Mock Test Catalog | `TestCatalog.tsx` | `Quiz` |
| `/tests/jee-main/mock-exam-01` | Pre-Exam Instruction & Readiness | `TestPreExamView.tsx` | `Quiz` |
| `/tests/practice/sample-test-01` | Instant-Feedback Practice Mode | `TestPracticeView.tsx` | `Quiz` |

---

## 2. Catch-All Route Architecture

### 2.1 Learn Route (`next-client/app/learn/[...segments]/page.tsx`)
1. Analyzes URL path segments (e.g. `['cbse', 'class-12', 'physics', 'electrostatics']`) through the unified dispatcher `CurriculumHub.tsx`.
2. Resolves hierarchical depth deterministically via `academicDataResolver.ts`:
   - **Depth 1 (Board Hub):** Renders `BoardHubView.tsx` with board badges, prescribed books (Selina/ML Aggarwal), grouped grades, and specimen papers.
   - **Depth 2 (Grade Hub):** Renders `GradeHubView.tsx` with thematic subject cards (Gold, Sapphire, Emerald, Rose) and formula booklets.
   - **Depth 3 (Subject Hub):** Renders `SubjectHubView.tsx` with units and chapter lists, dynamically synchronized with `/api/taxonomy?type=chapter` via `serverFetch`.
   - **Depth 4 (Chapter Hub):** Renders `ChapterHubView.tsx` with concepts, topic lists (synced with `/api/taxonomy?type=topic`), and chapter diagnostic tests.
   - **Depth 5 (Topic Mastery View):** Renders `TopicMasteryView.tsx` with:
     - Axiomatic derivations (`TopicDerivationsList.tsx`)
     - Live interactive equation solver (`TopicInteractiveSolver.tsx`)
     - Solved practice deck (`TopicPracticeDeck.tsx`) dynamically merged with questions from `/api/questions`
     - Key formula sheets (`TopicKeyFormulas.tsx`)
3. Checks terminal segment:
   - If starts with `q-` or matches question ID: mounts `QuestionViewer.tsx`.
   - If matches theorem or formula slug: mounts `TheoremViewer.tsx`.
4. Fetches lightweight JSON metadata and ensures zero random content changes on reloads (strict determinism).
5. Generates dynamic SEO meta-tags (`title`, `description`, `canonical`, `openGraph`).

### 2.2 Tests Route (`next-client/app/tests/[...segments]/page.tsx`)
1. Determines whether the terminal segment represents a catalog filter, an exam overview (`TestPreExamView`), or an untimed practice session (`TestPracticeView`).
2. Provides seamless 1-click transition into the full-screen NTA CBT Exam Runner (`ExamRunnerModal`).

---

## 3. Mathematical Formula Rendering & Delimiter Sanitization (`MathRenderer.tsx`)

Competitive physics and mathematics content requires pristine LaTeX typography. The platform uses a lightweight, client-safe KaTeX renderer with strict delimiter sanitation:

- **Outer Delimiter Sanitation (`cleanMathString()`):** Outer delimiters (`$$...$$`, `$...$`, `\[...\]`, `\(...\)`) are stripped before passing strings to `katex.renderToString()`. This prevents KaTeX parse exceptions that would otherwise cause red monospace fallback error displays.
- **Inline vs Display Rendering:** Controlled via the `block={boolean}` prop.
- **Resilient Fallback:** If any complex LaTeX expression contains syntax anomalies, it degrades cleanly to formatted monospace text without breaking application layout or throwing hydration errors.
- **SSR Hydration Safety:** Suppresses hydration mismatch flags when rendering KaTeX-generated MathML or HTML trees.

---

## 4. Embedded Compact Breadcrumbs Standard

To eliminate visual clutter on public pages, standalone breadcrumb bars (which previously occupied 60–80px of vertical space and wrapped awkwardly on mobile devices) have been removed. Sleek, compact breadcrumb paths are embedded directly inside the Hero Header banners across all views, shifting primary page content up (`pt-1 pb-12`).

---

## 5. UI Consistency & Dual-Theme Compliance

All pSEO views strictly adhere to the institutional design tokens:
- **Button System:** Class `.btn-sq` with 7px border radius, docked icon container, and radial hover animation. Tab switchers and toggle pills use dedicated classes (`.tab-pill`) to prevent `.btn-sq` white-on-white text clashes.
- **Theming:** Surfaces utilize `var(--bg-base)`, `var(--bg-card)`, and `var(--bg-surface)`. Text uses `var(--text-primary)`, `var(--text-secondary)`, and `var(--text-gold)`.
- **Breadcrumbs (`next-client/lib/taxonomyBreadcrumbs.ts`):** Renders responsive breadcrumb trail with full Google-compliant `BreadcrumbList` JSON-LD structured data.

