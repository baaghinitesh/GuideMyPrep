# 20. ACADEMIC BLOG & AUTHORING SYSTEM

## 1. Overview & Purpose
The Guide My Prep Academic Blog System is an editorial and pedagogical knowledge hub designed to bridge institutional teaching with public academic discovery. It powers deep-dive conceptual writeups (e.g. Rotational Dynamics, Spaced Repetition in Chemistry, ICSE/CBSE Board Blueprints), student research, and examination strategies.

It faithfully ports the complete UI, responsiveness, and authoring capabilities from `launchyourconcept`, adapting them to Guide My Prep's Obsidian Dark and Clean Alabaster Light dual-theme design system.

---

## 2. Architecture & File Size Compliance
Adhering strictly to **Rule #1 (< 1,000 lines, target < 400 lines)**, the monolithic architecture from `launchyourconcept` (which had 1,330-line files) was completely decomposed into modular, isolated subcomponents:

### A. Public Discovery & Reading Experience
- `next-client/components/blog/ImprovedBlog.tsx`: Instant suggestions search dropdown, category pills, sort dropdown, and animated cards.
- `next-client/components/blog/SimpleBlogCard.tsx` & `EnhancedBlogCard.tsx`: Rich cards with fallback gradient generators (`BlogCardFallback.tsx`), tags, author avatars, and views/likes metrics.
- `next-client/components/blog/ModernBlogPost.tsx`: 2-column reader with cover banner, sticky Table of Contents (`TableOfContents.tsx`), reading progress bar (`ReadingProgressBar.tsx`), and floating actions (`FloatingBlogActions.tsx`).
- `next-client/components/blog/ModernBlogReader.tsx`: Render engine supporting Markdown, syntax-highlighted code blocks, callouts, lists, quotes, tables, and Mermaid diagrams.
- `next-client/components/blog/BlogReactions.tsx`: Like toggling, multi-reaction palette (👍 Like, ❤️ Love, 🔥 Fire, 😮 Wow), and copy-link notification.
- `next-client/components/blog/EnhancedCommentSystem.tsx`: Threaded comments, nested replies, inline editing, and deletion controls.
- `next-client/components/blog/WriterSpotlight.tsx` & `RecommendedBlogs.tsx`: Curated faculty and topper writer showcase with article recommendations.

### B. Responsive Authoring Studios (`BlogCreateRouter.tsx`)
- **Mobile Studio (< 768px — `MobileBlogCreate.tsx`):**
  - Bottom-docked sticky toolbar (`MobileBottomNav.tsx`).
  - Animated slide-up bottom sheets: `MobileAddBlockSheet.tsx`, `MobileMetadataSheet.tsx`, `MobileSEOSheet.tsx`.
  - Block editor (`MobileBlockEditor.tsx`), live preview toggle, TipTap rich text, and draft auto-persistence.
- **Desktop Studio (>= 768px — `ModernBlogCreate.tsx` & `ModernBlogEditor.tsx`):**
  - 3-column layout: Metadata Sidebar, Canvas, and Live Synchronized Preview.
  - Slash command menu (`SlashCommandMenu.tsx`) supporting `/heading`, `/code`, `/callout`, `/image`, `/quote`, `/table`, `/video`, `/mermaid`.
  - Reorderable block cards (`BlockCardEditor.tsx`) and syntax-highlighted code editor (`CodeBlockEditor.tsx`).

### C. Enterprise Admin Management Console (`/admin` -> `blogs`)
- `next-client/components/admin/AdminBlogTab.tsx`:
  - KPI overview: Total articles, published count, total views, total likes, and comments.
  - Filter bar: Search by title/author, filter by category or status (`all`, `published`, `draft`, `archived`).
  - Bulk actions: Bulk publish, unpublish, archive, or delete selected articles.
  - Data table: Sortable columns, inline status toggle, view live link, direct edit, and audit log integration.

---

## 3. Strict Storage Mandate (Zero Binary Blobs in MongoDB)
- **Mandate:** MongoDB stores **strictly text data, structured metadata, and URLs**.
- Image binary payloads, camera photos, and base64 strings are **never stored in MongoDB**.
- **Media Workflow:**
  1. User selects image in `ImageUploadPreview` or `ImageBlockUploader`.
  2. `compressImageLossless` (HTML5 Canvas + WebP 0.94 quality) optimizes the image in the browser before upload (Rule 7.2).
  3. Streamed via multipart POST to `/api/blog/upload-image`.
  4. Backend streams buffer to Cloudinary (`uploadImageStream`).
  5. Cloudinary returns secure HTTPS CDN URL.
  6. MongoDB saves only the URL string (`imageUrl`), `alt`, and `caption`.

---

## 4. Authentication & Authorization Matrix
| Capability | Public / Guest | Logged In Student | Logged In Faculty | Admin |
|---|---|---|---|---|
| View Blog Feed (`/blog`) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Read Full Article (`/blog/[slug]`) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Like & React to Articles | ❌ Prompts Login | ✅ Yes | ✅ Yes | ✅ Yes |
| Post Comments & Replies | ❌ Prompts Login | ✅ Yes | ✅ Yes | ✅ Yes |
| Write & Publish Blogs (`/blog/create`) | ❌ Prompts Login | ✅ Yes | ✅ Yes | ✅ Yes |
| Edit / Delete Own Articles | ❌ No | ✅ Own Only | ✅ Own Only | ✅ All Articles |
| Admin Status & Bulk Operations | ❌ No | ❌ No | ❌ No | ✅ Full Control |

---

## 5. SEO & Server-Side Rendering (SSR)
- **Dynamic Route SSR:** Both `/blog` and `/blog/[slug]` are server-rendered on demand (`Dynamic server usage`) via typed `serverFetch()`.
- **Dynamic Metadata:** `generateMetadata({ params })` generates OpenGraph `article` cards, Twitter summary cards, canonical URLs, and keyword arrays.
- **Structured Data:**
  - `/blog`: Schema.org `CollectionPage` and `ItemList` JSON-LD.
  - `/blog/[slug]`: Schema.org `BlogPosting` JSON-LD specifying headline, author, image, publisher, and timestamps for high Google/Bing search visibility.

---

## 6. REST API Endpoints Reference
- `GET /api/blogs` — Query published blogs with pagination, `category`, `tag`, `search`, and `sort`
- `GET /api/blogs/featured` — Featured articles
- `GET /api/blogs/categories` — Categories with article counts
- `GET /api/blogs/recent` — Most recent articles
- `GET /api/blogs/:slug` — Single article with atomic view increment and related articles
- `POST /api/blogs` — Create article (protected, any logged-in role)
- `PUT /api/blogs/:id` — Update article (protected, author/admin)
- `DELETE /api/blogs/:id` — Delete article (protected, author/admin)
- `POST /api/blogs/:slug/like` — Toggle article like (protected)
- `POST /api/blogs/:id/react` — Add/toggle emoji reaction (protected)
- `POST /api/blog/upload-image` — Upload image to Cloudinary (protected)
- `GET /api/comments/blog/:blogId` — Fetch threaded comments
- `POST /api/comments/blog/:blogId` — Post comment or nested reply (protected)
- `POST /api/comments/:commentId/like` — Like comment (protected)
- `DELETE /api/comments/:commentId` — Delete comment (protected)
- `GET /api/admin/blog` — Admin query with stats and status filters (admin only)
- `PATCH /api/admin/blog/:id/status` — Update article status (admin only)
- `POST /api/admin/blog/bulk-action` — Bulk status update or delete (admin only)
