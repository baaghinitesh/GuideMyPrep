# 36 — DYNAMIC COMPONENT CREATION ENGINE

---

## 1. Metadata-Driven Component Architecture

The **Dynamic Content Block Renderer** (`components/learn/DynamicContentBlockRenderer.tsx`) enables educators to embed rich, interactive scientific components into any chapter, topic, or solved question without requiring frontend code deployments.

Educational content is modeled as a stream of typed JSON blocks:
```typescript
interface DynamicContentBlock {
  id: string;
  type: DynamicBlockType;
  data: any;
}
```

```mermaid
graph TD
    JSON[Structured Block Payload] --> DCBR[DynamicContentBlockRenderer]
    DCBR --> FCB[FormulaCalloutBlock\nInteractive Variable Tooltips]
    DCBR --> SDB[StepDerivationBlock\nCollapsible Step Accordion]
    DCBR --> ISB[InteractiveSolverBlock\nReal-Time Equation Sliders]
    DCBR --> CCB[ConceptComparisonBlock\nSide-by-Side Matrix]
    DCBR --> PCW[PracticeCheckWidget\n3-Question Instant Diagnostic]
```

---

## 2. Dynamic Block Catalog

### 2.1 `FormulaCalloutBlock` (`components/learn/blocks/FormulaCalloutBlock.tsx`)
- Displays display-mode KaTeX mathematical formulas in a high-contrast container.
- Variable cards showing symbol, name, and SI units.
- Dedicated "Exam Strategy" callout box.
- One-click "Copy LaTeX" button.

### 2.2 `StepDerivationBlock` (`components/learn/blocks/StepDerivationBlock.tsx`)
- Numbered collapsible derivation accordion.
- Step statement + centered mathematical expression + physical justification note.
- Final conclusion highlight.

### 2.3 `InteractiveSolverBlock` (`components/learn/blocks/InteractiveSolverBlock.tsx`)
- Interactive parameter sliders (e.g., Mass $M$, Radius $R$, Velocity $v$).
- Live re-calculation of physical quantities (Moment of Inertia, Kinetic Energy, Escape Velocity) in real time.
- Instant feedback demonstrating direct and inverse mathematical relationships.

### 2.4 `ConceptComparisonBlock` (`components/learn/blocks/ConceptComparisonBlock.tsx`)
- Side-by-side comparative tables for contrasting concepts (e.g., Series vs Parallel, Elastic vs Inelastic collisions).

### 2.5 `PracticeCheckWidget` (`components/learn/blocks/PracticeCheckWidget.tsx`)
- Embedded 3-question diagnostic check.
- Instant evaluation with green/red feedback and faculty solution explanation.
