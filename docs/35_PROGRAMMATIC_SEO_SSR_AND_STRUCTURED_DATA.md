# 35 — PROGRAMMATIC SEO, SSR & STRUCTURED DATA ENGINE

---

## 1. Programmatic SEO Engine

Guide My Prep systematically indexes tens of thousands of high-intent educational landing pages using Next.js 16 App Router catch-all dynamic routes (`[...segments]`):
- `/sarat-sir` & `/sarat-sir/[slug]` (The Legendary Sarat Bhandary Sir — Class 11–12 Chemistry hyper-local Behala hubs)
- `/nitesh-jha` & `/nitesh-jha/[slug]` (Mentor Nitesh Jha CEO & Founder hyper-local & studio entity hubs)
- `/mentors` & `/mentors/[slug]` (Faculty dossiers & weekly schedule pages)
- `/coaching-in/[locality]` (177 serviceable PIN codes across 0–25 km South Kolkata, Howrah & Hooghly)
- `/announcements/[slug]/[boardClass]` (Exam booster & circular pSEO matrix)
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

## 3. Static & Dynamic Edge OG Image Generation (`/og/*.jpg` & `/api/og`)

Social media platforms (WhatsApp, X/Twitter, LinkedIn, Facebook) render custom 1200x630px social preview cards served from pre-rendered static cards (`public/og/*.jpg` including `home.jpg`, `sarat-sir.jpg`, `nitesh-jha.jpg`, `mentors.jpg`) and on-demand Edge generation via `app/api/og/route.tsx` (`sharp` + `ImageResponse`):
- **Faculty & Team Cards:** Dedicated portrait & team preview cards for **The Legendary Sarat Bhandary Sir**, **Mentor Nitesh Jha (CEO)**, and **Meet The Team**.
- **Subject & Board Accents:** CBSE Gold, ICSE Emerald, WBBSE Sapphire, ISC & WBCHSE Senior Chemistry.
- **Mathematical Formula Preview:** Renders formatted mathematical equations directly on the social image.
- **Branding:** Official Guide My Prep seal, Launch Your Concept studio mark, and Behala Chowrasta address.

---

## 4. Multi-Shard Live Database Sitemap & Agentic GEO Feeds

Sitemaps are sharded across 10 shards (`app/sitemaps/[id]/route.ts`) and unified via `/sitemap.xml`, paired with `/llms.txt`, `/llms-full.txt`, and `/agent-facts.json`:
- **Shard 0 (`hubs`):** Core marketing pages, `/sarat-sir/*`, `/nitesh-jha/*`, `/mentors/*`, Board hubs, and Grade hubs.
- **Shard 1 (`questions`):** Live published questions bank (queried from MongoDB).
- **Shard 2 (`theorems`):** Axiomatic theorems and mathematical proofs.
- **Shard 3 (`tests`):** All-India CBT mock test series.
- **Shard 4 (`blogs`):** Editorial knowledge base and circulars.
- **Shard 5 (`syllabus`):** Official board syllabus and curriculum breakdowns.
- **Shard 6 (`search-hubs`):** High-traffic programmatic search landing pages.
- **Shard 7 (`formulas`):** 529+ formulas and coordinate curves.
- **Shard 8 (`local-coaching`):** 80+ Kolkata, Howrah & Hooghly 25km locality hubs (177 PIN codes).
- **Shard 9 (`announcements`):** Official test notices, exam booster drives, and board×class circular hubs.
