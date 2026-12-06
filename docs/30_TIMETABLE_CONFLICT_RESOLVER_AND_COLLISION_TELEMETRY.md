# 📅 30. Timetable Conflict Resolver & Collision Telemetry

---

## 1. Overview & Problem Statement

In academic coaching institutes like Guide My Prep with structured timetable slots across Admin-configured classrooms (currently **Room 1 — Main Smart Classroom**, expandable as new rooms & campuses launch) and shared faculty across ICSE, CBSE, and WBBSE batches:
1. **Room Double-Booking:** Two batches scheduled simultaneously in the same physical room causes immediate operational chaos.
2. **Faculty Over-Allocation:** An instructor assigned to teach Physics in one room cannot simultaneously conduct another class at the exact same slot.
3. **Capacity Overflow:** Over-enrolling students beyond room desk capacity breaches safety and pedagogical standards.

The **Guide My Prep Timetable Conflict Resolver & Collision Telemetry Engine** provides real-time client-side collision detection, visual matrix telemetry, 1-click alternative suggestions, and automated Backtracking CSP schedule resolution.

---

## 2. Collision Detection Algorithm (`timetableConflictResolver.ts`)

Located in [`next-client/lib/timetableConflictResolver.ts`](https://guidemyprep.com), this module implements pure algorithmic conflict detection:

```mermaid
flowchart TD
    A["Batch Candidate / Live Schedule"] --> B["Interval Normalization (parseTimeToMinutes)"]
    B --> C{"Day Overlap (days.some)"}
    C -- "No Day Overlap" --> D["Conflict-Free"]
    C -- "Day Overlap" --> E{"Time Interval Intersection"}
    E -- "StartA < EndB AND EndA > StartB" --> F["Detect Conflict Type"]
    E -- "Disjoint Times" --> D
    F --> F1["Room Collision (Same roomNumber)"]
    F --> F2["Faculty Collision (Same facultyId / name)"]
    F --> F3["Capacity Overflow (enrollment > capacity)"]
    F1 & F2 & F3 --> G["Generate Alternative Suggestions"]
```

### 2.1 Interval Overlap Formulation

Standardized time slots (e.g., `07:00 AM – 08:45 AM`, `16:30 – 18:00`) are converted to minutes from midnight via `parseTimeToMinutes(str)`:

$$\text{Overlap}(A, B) \iff (\text{start}_A < \text{end}_B) \land (\text{end}_A > \text{start}_B) \land (D_A \cap D_B \ne \emptyset)$$

### 2.2 Key Solver Functions
- `findScheduleConflicts(candidate, existingBatches)`: Evaluates a prospective or edited batch against all active batches. Returns a structured conflict report with overlap details and alternative recommendations.
- `detectAllScheduleCollisions(batches)`: Scans the entire active institute schedule, returning a map of all colliding batch pairs grouped by room and slot.
- `getRecommendedAlternatives(candidate, existingBatches)`: Identifies alternative configured rooms and time slots with zero collisions and sufficient desk capacity.

---

## 3. Real-Time Matrix Telemetry (`TimetableMatrixView.tsx`)

Located in [`next-client/components/admin/TimetableMatrixView.tsx`](https://guidemyprep.com), the interactive visual matrix displays live telemetry:

### 3.1 5th KPI Metric Tile
Alongside Active Batches, Total Desks, Enrollment, and Occupancy Rate, a **5th KPI Tile** tracks system collision status:
- **Clean State:** Displays `0 Collisions` with an emerald pulse indicator and "All rooms & faculty conflict-free" status.
- **Alert State:** Displays `N Collisions` with a vibrant crimson badge, highlighting affected rooms and slots immediately.

### 3.2 Cell Collision Alert Badges
When multiple batches occupy the same matrix cell (same room and time slot):
- The grid cell renders an animated crimson **Collision Alert Badge** (`.timetable-collision-badge`).
- Displays the overlapping batch names, allocated times, and a 1-click button to trigger the conflict resolver.

```tsx
{cellCollisions.length > 0 && (
  <div className="timetable-cell-collision-alert">
    <AlertTriangle className="w-4 h-4 text-rose-500" />
    <span>Collision Detected ({cellCollisions.length + 1} Batches)</span>
    <button onClick={() => openConflictResolver(slot, room)} className="btn-resolve-pill">
      Resolve
    </button>
  </div>
)}
```

---

## 4. Conflict Diagnostics Banner (`ConflictResolverBanner.tsx`)

Located in [`next-client/components/admin/ConflictResolverBanner.tsx`](https://guidemyprep.com):

- Renders immediately inside modal dialogs ([`BatchFormModal.tsx`](https://guidemyprep.com)) when an administrator selects an occupied room or time slot.
- Explains the exact nature of the collision (e.g., *"Room 1 is already occupied by 'Class 9 (ICSE+CBSE) Chemistry' at this time"*).
- Surfaces 1-click alternative pills (e.g. *"Shift to Next Available Time Slot"* or *"Switch to an Admin-Configured Room"*). Clicking an alternative instantly updates the form fields.

---

## 5. Constraint Satisfaction Solver Integration (CSP)

For large-scale scheduling adjustments across academic semesters, the matrix integrates with the automated Backtracking CSP Solver:
- Administrators click **"Run Timetable CSP Solver"** to open [`CspSolverModal.tsx`](https://guidemyprep.com).
- The solver analyzes all batch constraints (board, grade, qualified faculty, room capacity) and generates a globally optimal, 0-collision timetable.
- Administrators review side-by-side before-and-after diffs before committing changes to MongoDB.

