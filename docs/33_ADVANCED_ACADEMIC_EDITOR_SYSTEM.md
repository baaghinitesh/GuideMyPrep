# 33 — ADVANCED ACADEMIC EDITOR SYSTEM & FORMULA STUDIO

---

## 1. Architectural Overview

The **Guide My Prep Academic Editor System** provides teachers, administrators, and contributors with a high-fidelity WYSIWYG authoring environment designed specifically for Indian board and competitive examination curricula (CBSE, ICSE, WBBSE, WBCHSE, JEE Main, JEE Advanced, and NEET).

It eliminates the requirement for educators to memorize raw LaTeX syntax, replacing manual textareas with an interactive, multi-domain formula palette, multi-pattern question authoring studio, and 6-stage pedagogical explanation builder.

```mermaid
graph TD
    Palette[AcademicMathKeyboard\n8-Domain Formula Palette] --> Rich[AcademicRichEditor\nTipTap v3 + KaTeX]
    Rich --> QStudio[QuestionBuilderStudio\nMCQ/Numerical/Assertion/Match]
    Rich --> ExplStudio[MultiStageExplanationStudio\n6-Stage Solution Framework]
    Rich --> ChapComposer[ChapterSyllabusComposer\nCurriculum & Weightage]
    Rich --> ThmEditor[TheoremProofEditor\nAxioms & Mathematical Proofs]
```

---

## 2. Component Catalog & Responsibilities

### 2.1 `AcademicMathKeyboard` (`components/editors/AcademicMathKeyboard.tsx`)
A virtual mathematical symbol and snippet palette organized into 8 tabbed domains:
- **Algebra & Arithmetic:** Fractions ($\frac{a}{b}$), Exponents ($x^n$), Radicals ($\sqrt{x}$, $\sqrt[n]{x}$), $\pm$, $\times$, $\div$, $\approx$, $\neq$, $\le$, $\ge$, $\infty$.
- **Calculus:** Integrals ($\int_{a}^{b}$, $\oint$), Derivatives ($\frac{df}{dx}$, $\frac{\partial f}{\partial x}$), Summations ($\sum$), Products ($\prod$), Limits ($\lim$).
- **Vectors & Matrices:** $\vec{v}$, $\hat{i}, \hat{j}, \hat{k}$, $\mathbf{A}\times\mathbf{B}$, $\nabla$, 2x2/3x3 matrices, and determinants.
- **Physics Mechanics & Electrodynamics:** $I = \frac{1}{2}MR^2$, $\vec{\tau} = \vec{r}\times\vec{F}$, $L = I\omega$, $\vec{F} = q(\vec{E}+\vec{v}\times\vec{B})$, $E=mc^2$, $\hbar$, $\varepsilon_0$, $\mu_0$, $\lambda = \frac{h}{p}$.
- **Chemistry:** $\text{H}_2\text{SO}_4$, equilibrium arrows ($\rightleftharpoons$), heat arrows ($\xrightarrow{\Delta}$), gas evolution ($\uparrow$), precipitate ($\downarrow$), ionic valencies ($\text{Cu}^{2+}$).
- **Greek Alphabets:** Lowercase ($\alpha$ through $\omega$) and Uppercase ($\Delta$ through $\Omega$).
- **Logic & Sets:** $\forall, \exists, \in, \notin, \subset, \cup, \cap, \implies, \iff, \therefore, \because$.

### 2.2 `AcademicRichEditor` (`components/editors/AcademicRichEditor.tsx`)
A universal WYSIWYG editor powered by TipTap v3 and KaTeX:
- **KaTeX Integration:** Automatically tokenizes and renders `$..$` (inline) and `$$..$$` (display block) formulas.
- **Modal Studios:** Formula Studio (`MathFormulaModal`) and Mermaid Diagram Studio (`DiagramEmbedModal`).
- **Modes:** Presets for `question`, `option`, `explanation`, `chapter`, `readonly`, and `full`.

### 2.3 `QuestionBuilderStudio` (`components/editors/QuestionBuilderStudio.tsx`)
Supports all major Indian competitive examination question formats:
- **Single Choice MCQ:** 4 options with LaTeX math in each option.
- **Multiple Choice MCQ:** Partial marking support for JEE Advanced (+4 full, +1 partial, -2 incorrect).
- **Numerical / Integer:** Upper and lower tolerance intervals ($[V - \delta, V + \delta]$) and significant figures.
- **Assertion & Reason:** Statement 1 (Assertion) and Statement 2 (Reason) with standardized board choices.
- **Matrix / Column Matching:** Column I paired with Column II multi-match connections.

### 2.4 `MultiStageExplanationStudio` (`components/editors/MultiStageExplanationStudio.tsx`)
Implements a 6-stage pedagogical explanation framework:
1. **Given Data & Free Body Diagram:** Physical quantities with SI units.
2. **Governing Law / Axiom:** Core principle or theorem.
3. **Mathematical Derivation:** Numbered step-by-step algebraic progression.
4. **Numerical Substitution:** Arithmetic evaluation with unit cancellations.
5. **Final Result & Option Justification:** Highlighting the correct answer.
6. **Competitive Shortcut / Pitfall Alert:** Common traps and dimensional analysis tips.

### 2.5 `VisualFormulaBuilder` (`components/editors/VisualFormulaBuilder.tsx`)
An interactive placeholder formula constructor:
- Visual slots for fractions (numerator/denominator), definite integrals ($a$ to $b$ of $f(x) dx$), summations ($\sum_{n=1}^{\infty}$), 2x2/3x3 matrices, chemical reactions with catalyst/heat arrows, and calculus limits.
- Compiles dynamically to KaTeX math and inserts directly into the active editor caret.

### 2.6 `ScienceDiagramStudioModal` (`components/editors/ScienceDiagramStudioModal.tsx`)
Procedural scientific vector SVG generator for Physics and Optics:
- **Free Body Diagram (FBD) Generator:** Object mass block, normal force $N$, weight $mg$, frictional resistance $f_k$, and applied force $F$.
- **Optics Ray Diagram Generator:** Convex/Concave converging and diverging lenses, focal points ($F$, $2F$, $F'$, $2F'$), object arrows, parallel/center rays, and real/virtual inverted image formation.

### 2.7 `SmartQuestionTextImporter` (`components/editors/SmartQuestionTextImporter.tsx`)
Heuristic question parser that digests raw unformatted questions pasted from Word documents, PDFs, or question banks and extracts the statement, choices (A/B/C/D), correct answer identifier, and explanation into the studio state.

### 2.8 `LiveStudentCbtSimulator` (`components/editors/LiveStudentCbtSimulator.tsx`)
Side-by-side live simulator rendering the exact student view from the real NTA CBT Test runner (`ExamRunnerModal.tsx`), with live option selection, timer badge, question palette, and responsive mobile/desktop rendering.

### 2.9 `PedagogicalTemplatesModal` (`components/editors/PedagogicalTemplatesModal.tsx`)
Pre-engineered domain solution templates for JEE Advanced Mechanics, Definite Integration, Chemical Kinetics, and Organic Mechanisms with 1-click loading.

### 2.10 `DraftRecoveryBar` (`components/editors/DraftRecoveryBar.tsx`)
Continuous background auto-saving to local storage with timestamp indicators, snapshot counting, and previous version restoration.

### 2.11 `ChemistryReactionStudioModal` (`components/editors/ChemistryReactionStudioModal.tsx`)
Advanced chemical equation authoring studio:
- **State Symbols & Catalysts:** $(\text{s}), (\text{l}), (\text{g}), (\text{aq})$, equilibrium arrows ($\rightleftharpoons$), resonance ($\leftrightarrow$), heat ($\xrightarrow{\Delta}$), gas evolution ($\uparrow$), precipitate ($\downarrow$), and electron transfers.
- **Curriculum Reaction Presets:** Photosynthesis, Haber ammonia synthesis, esterification, neutralization, redox half-reactions with 1-click template insertion.

### 2.12 `LatexSyntaxValidator` (`components/editors/LatexSyntaxValidator.tsx`)
Real-time KaTeX syntax linter and auto-fixer:
- **Error Detection:** Catches unbalanced braces `{ ... }`, unbalanced brackets `[ ... ]`, unclosed `\left` / `\right` delimiters, unescaped `%` comment characters, and trailing superscripts/subscripts.
- **1-Click Auto-Fix:** Automatically balances missing delimiters and sanitizes syntax on demand with visual status badges.

### 2.13 `ScientificGraphPlotterModal` & `ScientificGraphBlock`
Vector SVG coordinate graphing engine:
- **Curves Plotted:** Cartesian functions ($y = ax + b$, $y = ax^2 + b$, $y = a\sin(x+b)$, $y = a/x$), kinematics $v-t$ graphs, $s-t$ graphs, and Simple Harmonic Motion waves.
- **Interactive Features:** Parameter sliders ($A$, $B$), cursor coordinate readout, and area-under-the-curve calculus shading ($\int v \, dt$).

### 2.14 Mobile Responsive Touch Architecture
Designed for frictionless academic authoring across all mobile phones and tablets:
- **Touch Navigation Strip:** Virtual math keyboard provides dedicated touch buttons for `( )`, `[ ]`, `{ }`, `x²`, `x/y`, `√x`, `±`, `␣ Space`, and `Clear`.
- **Horizontal Swipe Menus:** Toolbar, pattern selectors, and template tabs use touch-optimized horizontal scroll bars (`overflow-x-auto scrollbar-none flex-nowrap`) preventing vertical screen squishing.
- **Adaptive Split-Screen CBT Mode:** On desktops ($> 1024\text{px}$), renders side-by-side authoring and student simulator; on mobile devices, renders a slick segmented toggle `[Editor] [Student Simulator Preview]` for full-width mobile testing.
- **Decomposed Architecture:** Files decomposed into modular subcomponents (`QuestionTaxonomyBar.tsx`, `QuestionPatternWorkspace.tsx`, `QuestionStudioModals.tsx`, `DynamicBlockConfigForms.tsx`) strictly under 400 lines each.

---

## 3. Storage & Portability Contract

To achieve 100% fidelity and zero latency:
- **Re-editability:** TipTap JSON AST stored in `statementJson` or `contentJson`.
- **SSR Speed:** Rendered, sanitized HTML stored in `statement` or `contentHtml` for zero-hydration SSR delivery.
- **Embeddability:** Exported cleanly from `components/editors/index.ts` for reuse in Admin, Faculty, Doubts, Blog, and external apps.
