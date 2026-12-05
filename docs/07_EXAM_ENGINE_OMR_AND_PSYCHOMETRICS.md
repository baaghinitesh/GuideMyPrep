# 07 — Guide My Prep EXAM ENGINE, OMR VISION & PSYCHOMETRICS SPECIFICATION

---

## 1. Assessment Lifecycle Overview

The **Guide My Prep Exam Engine** supports both continuous formative testing (Speed OMR drills, Chapter Quizzes) and summative milestone assessments (Mid-Terms, Pre-Boards).

```mermaid
graph TD
    ExamCreate[1. Test Scheduled & Answer Key Created] --> SheetDist[2. Standardized OMR Sheet Printed]
    SheetDist --> StudentExam[3. Exam Conducted in Classroom]
    StudentExam --> Scanner[4. Client-Side OpenCV.js Scan]
    Scanner --> AutoGrade[5. Instant Bubble Digitization]
    AutoGrade --> BatchSync[6. Ranks, Percentiles & Composite GPA]
    BatchSync --> Psychometrics[7. Item Analysis Lab Report]
```

---

## 2. Standardized OMR Sheet Layouts & Vision Scanner

Standardized bubble sheet layouts (20, 50, and 100 questions) feature 4 black rectangular corner registration markers for computer vision alignment:

```text
┌────────────────────────────────────────────────────────┐
│ [■] MARKER 1                              MARKER 2 [■] │
│                                                        │
│           Guide My Prep DIAGNOSTIC ASSESSMENT SHEET             │
│                                                        │
│ Q01: (A) (B) (C) (D)        Q26: (A) (B) (C) (D)       │
│ Q02: (A) (B) (C) (D)        Q27: (A) (B) (C) (D)       │
│ Q03: (A) (B) (C) (D)        Q28: (A) (B) (C) (D)       │
│ ...                         ...                        │
│                                                        │
│ [■] MARKER 3                              MARKER 4 [■] │
└────────────────────────────────────────────────────────┘
```

### OpenCV.js WebAssembly Processing Pipeline (`OmrScannerModal.tsx`)
1. **Corner Marker Detection:** Finds 4 outer registration markers using contour area filtering.
2. **Perspective Warp Transform:** Warps the captured smartphone image to an orthogonal $800 \times 1000$ coordinate space.
3. **Adaptive Thresholding:** Applies Otsu inverted binarization to isolate penciled/inked bubble fills.
4. **Grid Bubble Sampling:** Measures mean pixel fill intensity across options A, B, C, and D for each row.
5. **Zero-Egress Privacy:** Image processing runs completely inside the browser's WebAssembly sandbox. Raw student photographs are never transmitted over the network.

---

## 3. Automated Batch Mark Entry & Ranking Engine

When scores are uploaded via `POST /api/tests/batch-entry`, the backend automatically ranks the cohort:

```javascript
// Automated Percentile Rank Calculation
// P = ((B + 0.5 * E) / N) * 100
const sorted = marks.sort((a, b) => b.score - a.score);
const total = sorted.length;

sorted.forEach((student, index) => {
  const below = sorted.filter(s => s.score < student.score).length;
  const equal = sorted.filter(s => s.score === student.score).length;
  student.rank = index + 1;
  student.percentile = Number((((below + 0.5 * equal) / total) * 100).toFixed(1));
});
```

---

## 4. Psychometrics & Item Analysis Lab (`ItemAnalysisLab.tsx`)

Accessible to Faculty and Administrators, the psychometric lab assesses question quality across 4 Classical Test Theory dimensions:

| Dimension | Formula | Pedagogical Interpretation & Action |
|---|---|---|
| **Item Difficulty ($p_i$)** | $p_i = R_i / N$ | Measures proportion correct. $< 0.30$ = Very Hard, $> 0.85$ = Trivial. Ideal range: $0.40–0.75$. |
| **Discrimination ($D_i$)** | $D_i = p_U - p_L$ | Compares upper 27% vs. lower 27%. $D_i \ge 0.40$ = Excellent discriminator. $D_i < 0.20$ = Flagged. |
| **Point-Biserial ($r_{pbis}$)** | $r_{pbis} = \frac{\bar{X}_1 - \bar{X}_0}{s_X} \sqrt{p_i(1-p_i)}$ | Positive correlation indicates question rewards top overall performers. Negative value indicates flawed key. |
| **Test Reliability ($\alpha$)** | Cronbach's Alpha | Internal consistency of exam items. $\alpha \ge 0.80$ confirms high-stakes test validity. |

### Distractor Efficiency Analysis
Evaluates the plausibility of incorrect multiple-choice options. Any option selected by $< 5\%$ of lower-scoring students is flagged as a **Non-Functioning Distractor (NFD)** needing pedagogical revision.

