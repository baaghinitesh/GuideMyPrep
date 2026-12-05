# 04 — PLAN 2.0 ENTERPRISE SYSTEMS & ALGORITHMIC SPECIFICATION

---

## 1. Executive Overview

**Plan 2.0** elevates Guide My Prep from a traditional institute portal to an enterprise-grade academic engine. It incorporates research-backed algorithms in operations research, psychometrics, predictive risk modeling, and multi-scale grade standardization, coupled with cross-device responsive UI architecture.

---

## 2. Timetable Generation: Backtracking CSP Solver

### Formal Formulation
The timetable scheduling challenge is modeled as a formal **Constraint Satisfaction Problem (CSP)**:
- **Variables $\mathcal{V}$:** Each scheduled lecture $L_k = (\text{Batch}, \text{Subject}, \text{WeeklyHours})$.
- **Domain $\mathcal{D}_k$:** Cartesian product of Time Slots $\mathcal{T} \times$ Classrooms $\mathcal{R} \times$ Qualified Faculty $\mathcal{F}$.

### Constraint Hierarchy
1. **Room Exclusivity (Hard):** No classroom $R_j$ can accommodate two distinct batches at the same time slot $T_i$:
   $$\forall k_1 \neq k_2, \quad T(L_{k_1}) = T(L_{k_2}) \implies R(L_{k_1}) \neq R(L_{k_2})$$
2. **Faculty Uniqueness (Hard):** An instructor $F_m$ cannot instruct two different classes simultaneously:
   $$\forall k_1 \neq k_2, \quad T(L_{k_1}) = T(L_{k_2}) \implies F(L_{k_1}) \neq F(L_{k_2})$$
3. **Physical Capacity (Hard):** Batch enrollment size cannot exceed room capacity ($N_{\text{students}} \le \text{Capacity}(R_j)$).
4. **Faculty Workload Cap (Hard):** Weekly teaching hours for faculty member $F_m$ cannot exceed contract limit $H_{\max}(F_m)$.

### Solver Engine (`server/services/timetableSolver.js`)
The solver utilizes **Depth-First Search (DFS) Backtracking** augmented by:
- **Minimum Remaining Values (MRV) Heuristic:** Always picks the unassigned variable with the fewest remaining valid slot options.
- **Forward Checking:** Automatically prunes invalid domain options from unassigned variables after each placement.

---

## 3. Exam Engine: Psychometric Item Analysis Lab

Assessment quality is measured using **Classical Test Theory (CTT)** in `server/services/itemAnalysis.js`:

```mermaid
graph LR
    OMR["OMR Scanned Responses"] --> CTT["Item Analysis Engine"]
    CTT --> Diff["Difficulty Index (p_i)"]
    CTT --> Disc["Discrimination Index (D_i)"]
    CTT --> Pbis["Point-Biserial (r_pbis)"]
    CTT --> Alpha["Cronbach's Alpha (α)"]
```

### Mathematical Formulations

#### 1. Item Difficulty ($p_i$)
Proportion of students who answered item $i$ correctly:
$$p_i = \frac{R_i}{N}$$
- Range: $0.0 \le p_i \le 1.0$. Optimum pedagogical difficulty: $0.40 \le p_i \le 0.75$.

#### 2. Item Discrimination ($D_i$) — Kelley's 27% Rule
Differentiates between upper-performing ($U$) and lower-performing ($L$) cohorts:
$$D_i = \frac{R_{U, i}}{N_{U}} - \frac{R_{L, i}}{N_{L}}$$
- $D_i \ge 0.40$: Excellent item discrimination.
- $0.30 \le D_i < 0.40$: Good item; marginal revision needed.
- $D_i < 0.20$: Flawed item or ambiguous distractor; flagged for removal.

#### 3. Point-Biserial Correlation ($r_{pbis}$)
Correlation between student success on item $i$ and overall exam score:
$$r_{pbis} = \frac{\bar{X}_1 - \bar{X}_0}{s_X} \sqrt{\frac{p_i (1 - p_i)}{1}}$$
Where $\bar{X}_1$ is the mean total exam score of students who answered item $i$ correctly, $\bar{X}_0$ is the mean total score of those who answered incorrectly, and $s_X$ is the sample standard deviation.

#### 4. Exam Reliability: Cronbach's Alpha ($\alpha$)
Measures internal test consistency across $K$ items:
$$\alpha = \frac{K}{K - 1} \left( 1 - \frac{\sum_{i=1}^{K} \sigma_i^2}{\sigma_X^2} \right)$$
- $\alpha \ge 0.80$: Highly reliable test suitable for high-stakes diagnostic ranking.

---

## 4. Student Success: ABC Early Warning Risk Engine

The **ABC Predictive Risk Model** (`server/services/studentRiskService.js`) calculates a continuous risk index $R_i \in [0, 1]$ for every enrolled student:

$$R_i = w_a \cdot A_i + w_b \cdot B_i + w_c \cdot C_i$$

### Metric Components
1. **Attendance Risk ($A_i$, Weight $w_a = 0.40$):**
   - $A_i = 1.0$ if attendance $< 75\%$; $0.5$ if $75\% \le \text{attendance} < 85\%$; $0.0$ if $\ge 85\%$.
2. **Behavioral Risk ($B_i$, Weight $w_b = 0.25$):**
   - Derived from unsubmitted DPP worksheets, incomplete homework logs, and disciplinary remarks.
3. **Course Academic Risk ($C_i$, Weight $w_c = 0.35$):**
   - $C_i = 1.0$ if recent test average $< 40\%$; $0.5$ if $40\% \le \text{average} < 60\%$; $0.0$ if $\ge 60\%$.

### Intervention Tiers
- **Tier 1 (Healthy, $R_i < 0.20$):** Standard curriculum progression.
- **Tier 2 (Moderate Risk, $0.20 \le R_i < 0.45$):** Automated counselor review and remedial DPP assignment.
- **Tier 3 (Critical At-Risk, $R_i \ge 0.45$):** Escalated to the **EWS Banner** on the Admin Dashboard (`EwsEscalationBanner.tsx`) with 1-click parent SMS notification and mandatory faculty mentoring.

---

## 5. Multi-Scale Gradebook & Transcript Engine

`server/services/gradeScaleService.js` standardizes scores across diverse state and national boards:

### Weighted Composite Score Formula
$$\text{Composite} = 0.15 \cdot \text{HW} + 0.25 \cdot \text{OMR}_{\text{drop-lowest}} + 0.30 \cdot \text{MidTerm} + 0.30 \cdot \text{PreBoard}$$

### Board Conversion Scales
- **CBSE 9-Point Scale:**
  - $91–100\% \to \text{A1 (10.0 GP)}$
  - $81–90\% \to \text{A2 (9.0 GP)}$
  - $71–80\% \to \text{B1 (8.0 GP)}$
  - $61–70\% \to \text{B2 (7.0 GP)}$
  - $51–60\% \to \text{C1 (6.0 GP)}$
  - $41–50\% \to \text{C2 (5.0 GP)}$
  - $33–40\% \to \text{D (4.0 GP)}$
  - $< 33\% \to \text{E1/E2 (Essential Repeat)}$
- **ICSE Scale:** Percentage bracket mapping with Class Honors ($\ge 75\% = \text{Distinction}$).

---

## 6. Cross-Device Responsive UI Architecture

### Z-Index Hierarchy Matrix
Standardized across all global style sheets to eliminate modal overlap, backdrop clipping, and floating widget collisions:

| Element Role | CSS Class | Z-Index | Operational Guarantee |
|---|---|---|---|
| Sticky Headers & Navbars | `.site-header`, `.navbar` | `40–80` | Stays above page content; below interactive drawers |
| Floating Speed Dial Hub | `.guide-my-prep-speed-dial-root` | `850` | Floats above cards; beneath mobile backdrop drawers |
| Mobile Backdrop Overlay | `.dashboard-mobile-backdrop` | `1050` | Dimming overlay blocks background interaction |
| Fixed Dashboard Sidebar | `.dashboard-sidebar-fixed` | `1100` | Slide-in mobile drawer renders over backdrop |
| Standard Modals & Labs | `.modal`, `.exam-lab-modal` | `9999` | Centers on screen; blocks all background touch events |
| Critical Alert Dialogs | `.alert-overlay` | `99999` | Topmost layer for fatal network errors or confirmations |

### Dynamic Mobile Header & Scroll Offsets
- In `globals.css`: `@media (max-width: 768px) { :root { --nav-height: 56px; } }` (Desktop default is `64px`).
- Section anchors utilize standard CSS `scroll-margin-top: calc(var(--nav-height, 64px) + 20px);` ensuring clean jumps without overlapping sticky headers.

