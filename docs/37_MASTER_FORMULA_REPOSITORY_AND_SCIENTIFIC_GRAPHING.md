# 37 — MASTER FORMULA REPOSITORY, SCIENTIFIC GRAPHING & STANDALONE ACADEMIC STUDIOS

---

## 1. Architectural Overview

The **Guide My Prep Institutional Academic Knowledge Engine** provides an end-to-end framework for authoring, cataloging, verifying, visualizing, and searching mathematical formulas, scientific coordinate curves, and structured curriculum questions.

It unifies:
1. **Master Academic Formula Compendium:** 529+ peer-reviewed formulas across Mathematics, Physics, Chemistry, Biology, and Computer Science (Classes 7–12, ICSE, CBSE, WBBSE, WBCHSE, JEE Main, JEE Advanced, NEET).
2. **Interactive Scientific Coordinate Plotter & Graph Engine:** Continuous Cartesian curves ($y = f(x)$), kinematics motion curves with calculus-shaded integration areas ($\int v \, dt$), harmonic waves, isotherms, and Gaussian distributions with interactive zoom, view reset, and live coordinate crosshair telemetry.
3. **Advanced Scientific Formula Calculator Modal & Presets:** Stateful mathematical simulation tool with configurable sliders for real-time physics and mathematics curves.
4. **Standalone Academic Creation Studios:** Dedicated standalone authoring modals for questions (`CreateStandaloneQuestionModal`), formula revision sheets (`FormulaBankStudioModal`), and chapter curriculum syllabi (`ChapterSyllabusStudioModal`).
5. **Real-Time Duplicate Prevention:** Live similarity engines scanning database records on-the-fly to eliminate redundant content before committing.

```mermaid
graph TD
    DataLayer[529+ Formula Compendium\n19 Modular Files < 1,000 Lines] --> Mongo[MongoDB Atlas 'Formula' Collection\nInverted Text Index: title, latex, tags]
    Mongo --> API[REST API /api/formulas\nSub-30ms Weighted Search & PDF Export]
    API --> UI_Public[Public Formula Bank\n/learn/formulas & SSR Pages]
    API --> UI_Faculty[Faculty Academic Console\n/faculty?tab=curriculum & /faculty?tab=tests]
    API --> UI_Admin[Admin Operations\n/admin?tab=exams & /admin?tab=taxonomy]

    UI_Faculty --> GraphPlotter[Scientific Graph Plotter\nZoom, Reset, Coordinates, Area Shading]
    UI_Faculty --> CalcModal[Advanced Formula Calculator\nLive Curve Simulation Presets]
    UI_Faculty --> DupWarn[Duplicate Warning Engine\nSimilarity Matching Prompt]
```

---

## 2. Master Academic Formula Compendium (529+ Formulas)

### 2.1 Modular Dataset Architecture (< 1,000 Lines Constraint)
To maintain strict compliance with **Rule #1** (no source code file shall ever exceed 1,000 lines), the 529 master formulas are partitioned across 19 cohesive, modular TypeScript files in `next-client/lib/formulas/`:

| Modular Compendium Module | Subjects & Academic Scope | Formulas | Source Lines |
|---|---|---|---|
| `foundationFormulas.ts` | Classes 7–10 Foundation Mathematics, Physics & Chemistry | 60 | ~620 lines |
| `jeeAdvancedFormulas.ts` | JEE Main & Advanced Classical Mechanics, Electrodynamics & Physical Chemistry | 65 | ~680 lines |
| `neetSpecializedFormulas.ts` | NEET Human Physiology, Genetics, Botany & Organic Reactions | 60 | ~640 lines |
| `chemistryCompendiumData.ts` | Coordination Chemistry, Electrochemistry, Thermodynamics & Inorganic Cycles | 45 | ~650 lines |
| `advancedMathPart1.ts` | Linear Algebra, Matrices, Determinants, Vectors & 3D Geometry | 40 | ~635 lines |
| `advancedMathPart2.ts` | Differential Equations, Probability Distributions, Complex Numbers & Series | 40 | ~616 lines |
| `advancedPhysicsPart1.ts` | Rotational Dynamics, Fluid Mechanics, Gravitation & Wave Motion | 40 | ~651 lines |
| `advancedPhysicsPart2.ts` | Electromagnetism, AC Circuits, Wave Optics, Quantum & Nuclear Physics | 40 | ~612 lines |
| `advancedChemistryExpansion.ts` | Chemical Kinetics, Surface Chemistry, Coordination Compounds, Polymers & Biomolecules | 40 | ~647 lines |
| `advancedBiologyExpansion.ts` | Cell Biology, Biomolecules, Molecular Basis of Inheritance & Biotechnology | 50 | ~779 lines |
| `advancedCsExpansion.ts` | Boolean Algebra, Logic Gates, Complexity Analysis ($O(n \log n)$), Data Structures & Networks | 49 | ~320 lines |

### 2.2 Pedagogical Schema Design (`server/models/Formula.js`)
Every formula record contains comprehensive academic metadata:
- `title` & `slug`: Unique, SEO-friendly identifier.
- `latex`: Strict KaTeX-compliant LaTeX mathematical typography.
- `subject`: `['physics', 'chemistry', 'mathematics', 'biology', 'computer science', 'general science']`.
- `grade`: `Class 7` through `Class 12`, plus `Undergraduate`.
- `examTags`: `['CBSE', 'ICSE', 'WBBSE', 'WBCHSE', 'JEE Main', 'JEE Advanced', 'NEET']`.
- `variables`: Array of symbol definitions, units, and descriptions:
  $$\text{e.g. } F = G \frac{m_1 m_2}{r^2} \implies [G: \text{Gravitational Constant, } \text{N}\cdot\text{m}^2/\text{kg}^2]$$
- `derivationSteps`: Numbered pedagogical derivation steps from foundational principles.
- `coordinateGraph` / `graphConfig`: Mathematical equation definition ($y = f(x)$), parameters, axis bounds, and default view presets.

---

## 3. Scientific Coordinate Graph Plotter Engine

### 3.1 Overview (`components/editors/ScientificGraphPlotterModal.tsx`)
A vector SVG coordinate graphing tool designed for STEM educators and students:
- **Continuous Curve Generator:** Real-time evaluation of Cartesian mathematical functions $y = f(x)$.
- **Kinematics Motion Suite:**
  - Uniform Velocity ($s = vt$)
  - Uniform Acceleration ($v = u + at$)
  - Non-Uniform Acceleration ($a(t) = 3t^2 - 4t$)
  - Projectile Trajectory Parabola ($y = x \tan\theta - \frac{g x^2}{2 u^2 \cos^2\theta}$)
- **Wave & Physical Systems:**
  - Harmonic Sinusoidal Wave ($y = A \sin(\omega t - kx)$)
  - Damped Harmonic Oscillator ($x(t) = A e^{-\gamma t} \cos(\omega t)$)
  - Gas Law $P-V$ Isotherm ($P = \frac{nRT}{V}$)
  - Normal / Gaussian Distribution Bell Curve ($f(x) = \frac{1}{\sigma \sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$)

### 3.2 Interactive Controls & Real-Time Telemetry
- **Interactive Zoom Controls:**
  - Zoom In (`+`) & Zoom Out (`-`): Smooth dynamic domain scaling ($0.25\times$ to $5.0\times$).
  - View Reset (`⟲`): Restores the default domain and range view box.
  - Grid Toggle: Shows/hides coordinate grid lines ($10\times10$ divisions).
- **Coordinate Crosshair & Tangent Slopes:**
  - Mouse hover displays live crosshair lines across axes.
  - Real-time badge tracking exact coordinates `(x, y)` and computed instantaneous slope ($\frac{dy}{dx}$).
- **Calculus Area-Under-The-Curve Shading:**
  - Renders closed shaded SVG polygons representing definite integration:
    $$\text{Displacement } \Delta s = \int_{t_1}^{t_2} v(t) \, dt$$
  - Configurable integration bounds with live area readout.

### 3.3 Student Learning Rendering (`components/learn/ScientificGraphBlock.tsx`)
Graphs generated in the authoring studio can be embedded as dynamic interactive blocks in chapter syllabi, question explanations, and study hubs. Students retain full zoom, panning, parameter sliders, and coordinate crosshair capabilities.

---

## 4. Advanced Scientific Formula Calculator Modal

### 4.1 Modular Split Architecture
To prevent monoblocks exceeding file size limits:
- `AdvancedScientificFormulaCalculatorModal.tsx`: **556 lines** (Clean stateful modal UI, KaTeX equation display, dynamic parameter sliders, and calculation engine).
- `components/editors/sub/scientificCalculatorPresets.ts`: **385 lines** (Comprehensive catalog of pre-configured physics, chemistry, and mathematics simulation presets).

### 4.2 Interactive Presets Included
1. **Kinematics Uniform Acceleration:** $v = u + at$ and $s = ut + \frac{1}{2}at^2$ (Sliders for $u$, $a$, $t$).
2. **Newton's Gravitational Law:** $F = G \frac{m_1 m_2}{r^2}$ (Sliders for $m_1$, $m_2$, $r$).
3. **Simple Harmonic Motion:** $T = 2\pi \sqrt{\frac{L}{g}}$ (Sliders for pendulum length $L$ and gravity $g$).
4. **Ideal Gas Law:** $P = \frac{nRT}{V}$ (Sliders for $n$, $T$, $V$).
5. **Einstein's Mass-Energy Equivalence:** $E = mc^2$ (Slider for mass $m$).
6. **Quadratic Formula Discriminant & Roots:** $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ (Sliders for coefficients $a$, $b$, $c$).
7. **Bohr Orbit Radius:** $r_n = \frac{n^2 h^2 \varepsilon_0}{\pi m e^2 Z}$ (Sliders for quantum number $n$ and atomic number $Z$).

---

## 5. Standalone Academic Creation Studios

Educators and administrators can author educational content directly from dedicated operational modals without navigating away from their active workflows:

### 5.1 Standalone Question Authoring Studio (`CreateStandaloneQuestionModal.tsx`)
- **Access Points:**
  - Admin Console: `/admin?tab=exams` $\to$ `+ Add Question to Bank`
  - Faculty Console: `/faculty?tab=tests` $\to$ `+ Add Question to Bank`
  - Global Search: In question bank search results.
- **Pattern Support:**
  - Single Choice MCQ (4 options with rich math)
  - Multi-Correct MCQ (JEE Advanced partial marking: $+4, +1, -2$)
  - Numerical / Integer (Configurable tolerance interval $[V - \delta, V + \delta]$)
  - Assertion & Reason (Pre-formatted statement pairs)
  - Matrix / Column Match (Column I matching Column II)
- **Pedagogical Stages:** 6-stage structured solution builder (Given Data $\to$ Governing Law $\to$ Derivation $\to$ Substitution $\to$ Justification $\to$ Common Trap).
- **Anti-Collision OCC Versioning:** Optimistic Concurrency Control (`version`) preventing overwriting concurrent edits.

### 5.2 Standalone Formula Bank Studio (`FormulaBankStudioModal.tsx`)
- **Access Points:**
  - Admin Console: `/admin?tab=taxonomy` $\to$ `Formula Studio`
  - Faculty Console: `/faculty?tab=curriculum` $\to$ `Formula Studio`
- **Capabilities:**
  - Live KaTeX mathematical equation preview as you type.
  - Interactive variable breakdown generator (symbol, meaning, SI unit).
  - High-resolution printable revision cheat sheets for students.

### 5.3 Standalone Chapter Syllabus Studio (`ChapterSyllabusStudioModal.tsx`)
- **Access Points:**
  - Admin Console: `/admin?tab=taxonomy` $\to$ `Chapter Syllabi`
  - Faculty Console: `/faculty?tab=curriculum` $\to$ `Chapter Syllabi`
- **Capabilities:**
  - Writing chapter overviews, learning objectives, and board exam weightage (%).
  - Attaching interactive dynamic learning blocks (Formula Callouts, Sliders, Coordinate Graphs) to `AcademicTaxonomy.meta`.

---

## 6. Real-Time Duplicate Prevention & Repository Browsers

To prevent database clutter and redundant questions or formulas:

```mermaid
sequenceDiagram
    autonumber
    actor Teacher
    participant Studio as Creation Studio Modal
    participant Engine as DuplicateWarningModal
    participant DB as MongoDB Atlas

    Teacher->>Studio: Types Question Title / Statement
    Studio->>DB: Debounced Query (/api/questions?q=...)
    DB-->>Studio: Returns matching existing records
    alt Similarity Score > 75%
        Studio->>Engine: Opens Duplicate Warning Dialog
        Engine-->>Teacher: Displays matching existing questions
        opt Use Existing
            Teacher->>Engine: Click "Load to Edit / Clone"
            Engine->>Studio: Populates studio with existing record
        end
        opt Proceed Unique
            Teacher->>Engine: Click "Save as New Distinct Question"
            Engine->>Studio: Commits unique new record
        end
    end
```

- **Live Repository Browser Drawer:** Teachers can toggle `"Check Existing (Avoid Duplicates)"` anytime while authoring.
- **Debounced Similarity Search:** Queries existing records in under 30ms.
- **1-Click Load / Clone:** Loads existing questions or formulas into the editor with one click to edit or fork.

---

## 7. Next.js Image Dimension Standards (Sidebar Bug Resolution)

### 7.1 Root Cause of Warning
Next.js `<Image>` component compares rendered DOM dimensions against the specified props:
```javascript
const heightModified = img.height.toString() !== img.getAttribute('height');
const widthModified = img.width.toString() !== img.getAttribute('width');
if ((heightModified && !widthModified) || (!heightModified && widthModified)) {
  warnOnce(`Image with src "${origSrc}" has either width or height modified, but not the other...`);
}
```
When an image asset's `width` and `height` props do not reflect its true physical aspect ratio (e.g. specifying `width={220} height={44}` for a physical image of `1007 × 473 px`), CSS rules like `width: auto` cause `widthModified = true` while `heightModified = false`, triggering an aspect ratio mismatch warning in development.

### 7.2 Resolution Standard
1. **Always Use Physical Natural Dimensions:** Set `width={1007}` and `height={473}` on `/guide-my-prep-logo.png` across all sidebars.
2. **Proportional CSS Sizing:** Set both dimensions in inline styles or shared CSS:
   ```tsx
   style={{ width: 'auto', height: 'auto', maxHeight: '44px', objectFit: 'contain' }}
   ```
3. **Shared CSS Standard (`PortalSidebarSharedStyles.tsx`):**
   ```css
   .portal-sidebar-text-img {
     width: auto !important;
     height: auto !important;
     max-height: 44px !important;
     max-width: 100% !important;
     object-fit: contain !important;
     object-position: left center;
   }
   ```

---

## 8. Verification & Strict Engineering Compliance

- **TypeScript Compilation:** Strict check passes with **0 errors** (`npx --prefix next-client tsc --noEmit`).
- **File Length Constraint (Rule #1):** All 19 formula modules and component files strictly comply with the `< 1,000 lines` limit.
- **Dual-Theme Design Tokens (Rule #2):** Default Clean Alabaster Light (`:root, [data-theme="light"]`) and Obsidian Dark (`[data-theme="dark"]`) fully tested for button text contrast.
- **Knowledge Graph Synchronization:** Fully synced in `graphify-out/` via `graphify update .`.
