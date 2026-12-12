# 22 — Guide My Prep DYNAMIC ACADEMIC TAXONOMY ENGINE

---

## 1. Architectural Motivation: Zero Hardcoded Enums & Zero-Code Expansion

Traditional learning management systems suffer from brittle schema lock-in by hardcoding academic streams as strict enums (`enum: ['ICSE', 'CBSE', 'WBBSE']` or `[8, 9, 10]`). Whenever an institute opens admissions for **Class 11**, **Class 12**, a new board (**ISC**, **WBCHSE**), a competitive track (**JEE Main**, **NEET-UG**, **WBJEE**), or a new subject, developers have to update models, forms, and UI filters across dozens of files.

The **Guide My Prep Dynamic Academic Taxonomy Engine** eliminates rigid academic enums across MongoDB schemas (`AcademicTaxonomy`, `Batch`, `CourseProgram`, `Student`, `Lead`, `Quiz`, `Dpp`, `QuestionDraft`), REST APIs, Admin/Faculty consoles, and Public pages.

---

## 2. Current Active Enrollment vs. Expandable Catalog

### Active Right-Now Scope (Live in Production)
- **Active Boards (`isActive: true`):** `ICSE`, `CBSE`, `WBBSE` (West Bengal), `ISC`, `WBCHSE` (West Bengal HS).
- **Active Grades (`isActive: true`):** `Class 8`, `Class 9`, `Class 10`, `Class 11`, `Class 12`.
- **Active Board-Mapped Subjects (`meta.boards`):**
  - **Classes 8–10 (ICSE & CBSE):** `Physics`, `Chemistry`, `Mathematics`, `Biology`, `Computer` ONLY.
  - **Classes 8–10 (WBBSE):** `Mathematics`, `Physical Science`, `Life Science` ONLY.
  - **Classes 11–12 (ISC, CBSE & WBCHSE):** **`Chemistry` ONLY** — taught by **The Legendary Sarat Bhandary Sir** (Fixed `₹1,000/student/month`, strictly No Offers; Thursday Evening & Saturday Morning batches).

### Expandable Upcoming Tracks (`isActive: false` by default)
Upcoming grades (`Class 6`, `Class 7`, `Dropper / Target`), competitive exams (`JEE Main`, `JEE Advanced`, `NEET-UG`, `WBJEE`, `Foundation Olympiads`), and additional subjects (`English`, `Commerce & Accounts`, `Economics`) remain seeded in MongoDB with `isActive: false` ready for instant activation.

---

## 3. How to Launch Class 11 (or Any New Class / Board / Subject) From Admin Panel With Zero Code Changes

1. **Activate or Add Class / Board (`/admin/taxonomy`):**
   - Click `Grades & Classes`, locate `Class 11` (seeded as inactive) and click **`Activate`** (or click `+ Add GRADE` to create a custom grade with `meta.numericGrade`).
   - Optionally activate `ISC`, `WBCHSE`, `JEE Main`, or `NEET-UG`, or create any custom Board / Exam.
2. **Verify / Add Subjects (`/admin/taxonomy` → `Subjects`):**
   - Activate or create any subject (e.g., `Accountancy` or `Applied Mathematics`) and select which Boards it belongs to using the **Mapped Academic Boards** checkboxes (`meta.boards`).
3. **Create Course Programs & Micro-Batches (`/admin/courses` & `/admin/batches`):**
   - `Class 11` and any newly activated Boards/Subjects automatically appear inside the Board, Class, and Subject chips in `CourseProgramModal`, `BatchFormModal`, `StudentFormModal`, and `CreateLeadModal`.
4. **Publish Tests & Chapters (`/admin/exams` & `/faculty/curriculum`):**
   - `CreateTestStudio` (`TestSettingsSidebar`), `QuestionBuilderStudio`, and `ChapterSyllabusStudioModal` read live taxonomy immediately. Any active test published in `/admin/exams` is automatically returned by `/api/quizzes/public` and displayed on `/tests`!
5. **Public Site Auto-Sync:**
   - `/learn`, `/learn/[board]`, `/learn/[board]/[grade]`, `EduClassCards`, `/batches`, `/tests`, `/courses`, `/learn/questions`, and `/admissions` read live from `/api/taxonomy/flat-catalog` and `/api/batches` without code deployment.

---

## 4. Implementation Files

- **MongoDB Model:** `server/models/AcademicTaxonomy.js` (`type`, `name`, `code`, `parentId`, `parentCode`, `order`, `color`, `isCompetitive`, `isActive`, `meta`)
- **API Controller & Routes:** `server/controllers/taxonomyController.js` & `server/routes/taxonomyRoutes.js`
  - `GET /api/taxonomy/flat-catalog` returns active items for Public/Forms (`?includeInactive=true` returns all items for Admin `TaxonomyManager`).
  - `GET /api/quizzes/public` exposes published/active quizzes so new Class 11/12 mock tests surface automatically on `/tests`.
- **Shared Frontend Hook & Catalog Helpers:** `next-client/hooks/useTaxonomy.ts` & `next-client/lib/academicCatalog.ts` (`getSubjectNamesForBoard`, `getActiveBoardNames`, `getActiveGradeNumbers`, `parseGradeNumber`).
- **Admin UI:** `next-client/components/admin/taxonomy/TaxonomyManager.tsx` & `TaxonomyItemModal.tsx`.
- **Synchronizer Script:** `server/scripts/syncActiveAcademicCatalog.js`.
