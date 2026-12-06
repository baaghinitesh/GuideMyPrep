# 15 — Guide My Prep WEBSITE CMS & CONTENT MANAGEMENT SPECIFICATION

---

## 1. Dynamic CMS Architecture

The **Guide My Prep CMS Engine** decouples marketing content from hardcoded frontend templates. Administrators edit homepage banners, about page sections, toppers, and testimonials directly through the Admin Console (`/admin`), synchronizing instantly to the public site without redeployment.

```mermaid
graph LR
    Admin[Admin Console /admin] -->|PUT /api/content/:section| API[Express API Server]
    API -->|Persist Document| DB[(MongoDB Content Store)]
    PublicUser[Public Visitor /] -->|GET /api/content| API
    DB -->|Cached JSON Envelope| PublicUser
```

---

## 2. Content Storage Schema (`server/models/Content.js`)

Content is stored as structured JSON blocks partitioned by section key:

```javascript
const contentSchema = new mongoose.Schema({
  section: { type: String, required: true, unique: true }, // e.g., 'hero', 'about', 'campus'
  data: { type: mongoose.Schema.Types.Mixed, required: true },
  lastUpdatedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
}, { timestamps: true });
```

---

## 3. About Us Page CMS & Legacy Content Blocks

Managed via `AboutPageCmsEditor.tsx` in the Admin Console and rendered dynamically on `/about`:

### 1. Visionary Legacy of Swami Vivekananda
- Dynamic quotes, philosophical manifesto on human potential, and the core institutional ethos (*"Arise, awake, and stop not till the goal is reached"*).
- Visual timeline detailing the founding values and modern adaptation of ancient Gurukul mentorship.

### 2. Modern Pedagogical Framework
- Interactive modular cards detailing the focused small-batch methodology (default 25 seats, Admin-configurable), diagnostic testing cycles, and live in-class doubt resolution.

### 3. Campus Infrastructure Showcase
- Authentic photographic cards displaying the Behala Chowrasta entrance near National Gems School and Air-Conditioned Smart Classroom (`Room 1 — Main Smart Classroom`, expandable as new rooms open).

---

## 4. Academic High Achievers & Toppers Directory (`/api/toppers`)

Managed in `server/models/Topper.js` and displayed on `/results` and the homepage carousel:
- **Attributes:** Student Name, Academic Year, Board (ICSE, CBSE, WBBSE), Percentage Score, State/All-India Rank, Photograph URL, and School Name.
- **Filtering & Ordering:** Filterable by board and year, sorted by rank.

---

## 5. Student & Parent Testimonials (`/api/testimonials`)

Managed in `server/models/Testimonial.js`:
- **Attributes:** Author Name, Relationship (`Student`, `Parent`, `Alumnus`), Star Rating (1–5), Quote Text, Student Grade/Batch, and `isFeatured` flag.
- **Featured Reviews:** Rendered prominently on the public homepage testimonial carousel.

---

## 6. Hydration Safety & Graceful Fallbacks

When the frontend renders CMS sections on the server (SSR):
- Components verify content availability before rendering.
- If the database returns an unseeded state, default fallback copy is rendered to prevent empty layouts or hydration mismatches.

