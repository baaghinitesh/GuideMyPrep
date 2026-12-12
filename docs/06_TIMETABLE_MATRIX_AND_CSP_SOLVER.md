# 06 — Guide My Prep TIMETABLE MATRIX & CSP SCHEDULING SPECIFICATION

---

## 1. Academic Scheduling Matrix

The academic operations of Guide My Prep currently schedule all weekday and weekend Classes 8, 9 & 10 (ICSE, CBSE, WBBSE) cohorts plus **Classes 11 & 12 Senior Secondary ONLY Chemistry** taught by **The Legendary Sarat Bhandary Sir** (ISC, CBSE, WBCHSE) across our active **Room 1 (Main Smart Classroom, Behala Chowrasta)** without overlaps, while supporting Admin-expandable classrooms:

```text
Monday–Friday Shifts (Room 1 · Behala Chowrasta):
  7:00–9:00 AM     WBBSE Cl 10 Math (Mon) | Cl 9 Math (Tue) | Cl 8 Math (Wed) | Cl 8 Phy Sci (Thu) | Cl 9 Phy Sci (Fri)
  5:00–6:30 PM     ICSE+CBSE Cl 9 Chem (Mon) | Cl 9 Math (Tue) | Cl 8 Chem (Wed) | Cl 11 Chem — The Legendary Sarat Bhandary Sir (Thu) | Cl 10 Chem (Fri)
  6:30–8:00 PM     ICSE+CBSE Cl 9 Bio (Mon)  | Cl 9 Phy (Tue)  | Cl 8 Bio (Wed)  | Cl 12 Chem — The Legendary Sarat Bhandary Sir (Thu) | Cl 10 Bio (Fri)
  8:00–10:00 PM    ICSE+CBSE Cl 10 Comp (Mon)| Cl 9 Comp (Tue) | Cl 8 Comp (Wed) | Cl 11 & 12 Chem — The Legendary Sarat Bhandary Sir (Thu) | WBBSE Cl 10 Phy Sci (Fri)

Saturday & Sunday Shifts (Room 1 · Behala Chowrasta):
  Sat Morning (6:30 AM–1:30 PM): Cl 12 Chem (6:30–8 AM) | Cl 11 Chem (8–11 AM) | Cl 12 Chem (11 AM–12 PM) | Cl 11 & 12 Chem (12–1:30 PM) — The Legendary Sarat Bhandary Sir
  Sun Morning (8:00–11:00 AM):   Test & Extra Class blocks + Reserve (Abriti Class) [Internal]
  Sat/Sun Afternoon–Eve:         Cl 10 ICSE+CBSE Phy/Math, Cl 10 WBBSE Bio, Cl 9/8 WBBSE Bio, Cl 8 ICSE+CBSE Math/Phy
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

