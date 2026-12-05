# 06 — Guide My Prep TIMETABLE MATRIX & CSP SCHEDULING SPECIFICATION

---

## 1. Academic Scheduling Matrix

The academic operations of Guide My Prep center upon 3 dedicated classrooms and non-overlapping active micro-batches across Classes 8, 9 & 10 (ICSE, CBSE, WBBSE), with full capacity to schedule Class 11/12 cohorts directly from Admin Console:

```text
           Classroom 1 (WBBSE)            Classroom 2 (ICSE)             Classroom 3 (CBSE)
Morning    [Cl 8 WBBSE (M/W/F)]           —                              [Cl 8 CBSE (T/Th/S)]
Afternoon  —                              [Cl 9 ICSE (T/Th/S)]           [Cl 10 CBSE (M/W/F)]
Evening 1  —                              [Cl 8 ICSE (M/W/F)]            [Cl 9 CBSE (T/Th/S)]
Evening 2  [Cl 9 WBBSE (M/W/F)]           [Cl 10 ICSE (T/Th/S)]          —
Weekend AM [Cl 10 WBBSE (Sat/Sun)]        [Available for Class 11/12]    [Available for Doubt Clinics]
```

---

## 2. Real-Time Double-Booking Collision Prevention

Every batch creation or update (`POST /api/batches` or `PUT /api/batches/:id`) passes through the collision verification filter in `server/controllers/batchController.js`:

```javascript
// Verification: Room Double-Booking Check
const roomConflict = await Batch.findOne({
  _id: { $ne: batchId },
  roomNumber: roomNumber,
  days: { $in: days },
  $or: [
    { startTime: { $lt: endTime, $gte: startTime } },
    { endTime: { $gt: startTime, $lte: endTime } }
  ]
});

if (roomConflict) {
  return res.status(409).json({
    success: false,
    message: `Room Collision: Classroom ${roomNumber} is already occupied by batch "${roomConflict.name}" at this time.`
  });
}
```

An identical check evaluates the assigned faculty member's schedule to prevent double-booking instructors across rooms.

### Real-Time Client Collision Resolver & Matrix Telemetry
In addition to backend rejection, the frontend features immediate client-side collision telemetry:
1. **Algorithmic Detector (`lib/timetableConflictResolver.ts`):** Evaluates candidate intervals against all active batches in milliseconds, returning detailed collision reports and suggested alternatives.
2. **5th KPI Tile (`TimetableMatrixView.tsx`):** Displays real-time collision diagnostics (0 Collisions emerald status or N Collisions crimson alert).
3. **Cell Collision Badges:** Renders prominent collision warnings inside timetable grid cells when multi-batch overlaps occur.
4. **Resolution Banner (`ConflictResolverBanner.tsx`):** Surfaces 1-click alternative pills to reassign slots or classrooms dynamically.

*(For detailed architectural specifications, see [30_TIMETABLE_CONFLICT_RESOLVER_AND_COLLISION_TELEMETRY.md](./30_TIMETABLE_CONFLICT_RESOLVER_AND_COLLISION_TELEMETRY.md)).*

---

## 3. Automated Backtracking CSP Solver

When generating a semester or holiday revision timetable, manual allocation across multiple boards and grades becomes intractable. The CSP solver (`POST /api/batches/generate-timetable`) automates this process:

### Solving Steps
1. **Unassigned Batch Collection:** Extracts all active batches needing lecture time allocations.
2. **Domain Construction:** Matches batch subjects to qualified instructors and eligible classrooms.
3. **MRV Selection:** Prioritizes batches with the fewest eligible instructors or specialized laboratory requirements.
4. **Recursive Backtracking:** Tests slot assignments; backtracks immediately if any hard constraint (Room Exclusivity, Faculty Availability, Capacity) is breached.
5. **Conflict-Free Schedule Persistence:** Returns a complete schedule preview to the Admin for 1-click confirmation (`CspSolverModal.tsx`).

---

## 4. Smart Faculty Substitution Dispatch

When an instructor takes medical leave, the smart substitution recommender (`GET /api/batches/substitutes`) identifies optimal replacement faculty:

### Faculty Ranking Formulation
Every available faculty candidate $F_j$ receives a dynamic compatibility score:

$$\text{Score}(F_j) = 0.40 \cdot \text{SubjectMatch} + 0.35 \cdot \text{SlotFree} + 0.25 \cdot \text{WorkloadBalance}$$

- **$\text{SubjectMatch}$ ($1.0$ or $0.0$):** Verifies instructor qualifications in the target subject (e.g. Senior Secondary Physics).
- **$\text{SlotFree}$ ($1.0$ or $0.0$):** Confirms that instructor has no conflicting lecture at that time.
- **$\text{WorkloadBalance} \in [0, 1]$:** Favoring faculty with lower weekly hours to prevent instructor burnout.

Once approved by the Center Manager, the substitution is confirmed via `POST /api/batches/substitutes/assign`, updating the live roster and triggering an in-app schedule notification.

