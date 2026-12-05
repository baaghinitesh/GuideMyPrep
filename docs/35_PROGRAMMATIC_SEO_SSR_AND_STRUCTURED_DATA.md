# 35 — PROGRAMMATIC SEO, SSR & STRUCTURED DATA ENGINE

---

## 1. Programmatic SEO Engine

Guide My Prep systematically indexes tens of thousands of high-intent educational landing pages using Next.js 16 App Router catch-all dynamic routes (`[...segments]`):
- `/learn/[board]/[grade]/[subject]/[chapter]` (Chapter curriculum hub)
- `/learn/.../q/[slug]` (Verified solved question with step-by-step math)
- `/learn/.../theorem/[slug]` (Axiomatic derivation and formal proof)
- `/tests/[exam]/[test-slug]` (CBT mock test readiness and blueprint)
- `/search/[query]` (Dynamic keyword search landing pages)

---

## 2. Centralized Schema.org Structured Data Factory (`structuredData.ts`)

Every dynamic template automatically injects validated JSON-LD microdata into the document `<head>`:

| Schema Type | Target Page | Key Properties | Google Rich Feature Unlocked |
|---|---|---|---|
| **`QAPage`** | `/learn/.../q/[slug]` | `Question`, `acceptedAnswer`, `author`, `mathExpression` | Google "Direct Answer" box & People Also Ask |
| **`Quiz`** | `/tests/[...segments]` | `timeRequired`, `educationalLevel`, `about` | Google Practice Problems & Quiz rich card |
| **`Course`** | `/learn/.../[chapter]` | `hasCourseInstance`, `provider`, `courseMode` | Course details badge in educational queries |
| **`FAQPage`** | Chapter Syllabus Hubs | `mainEntity.Question[]` | Expandable FAQ accordion in Google SERP |
| **`BreadcrumbList`** | All Dynamic Hubs | `itemListElement.position`, `name`, `item` | Hierarchical URL breadcrumb in search results |
| **`EducationalOrganization`** | Root & Landing Pages | `geo`, `areaServed`, `sameAs` | Local South Kolkata Knowledge Panel |

---

## 3. Dynamic Edge OG Image Generation (`/api/og`)

Social media platforms (WhatsApp, Twitter, LinkedIn) render custom 1200x630px social preview cards generated on-demand at the edge via Next.js `ImageResponse`:
- **Subject & Board Accents:** CBSE Gold, ICSE Emerald, WBBSE Sapphire.
- **Mathematical Formula Preview:** Renders formatted mathematical equations directly on the social image.
- **Branding:** Official Guide My Prep seal and institutional domain.

---

## 4. Multi-Shard Live Database Sitemap Engine

Sitemaps are sharded into 40,000-URL safe chunks and served via dynamic XML route handlers (`app/sitemaps/[id]/route.ts`):
- **Shard 0:** Core marketing pages, Board hubs, and Grade hubs.
- **Shard 1:** Live published questions bank (queried from MongoDB).
- **Shard 2:** Axiomatic theorems and mathematical proofs.
- **Shard 3:** All-India CBT mock test series.
- **Shard 4:** Editorial knowledge base and circulars.
- **Shard 5:** Official board syllabus and formula sheets.
- **Shard 6:** High-traffic programmatic search landing pages.
