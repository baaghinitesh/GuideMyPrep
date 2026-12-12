# 24 — Guide My Prep DYNAMIC SITEMAP SHARDING & STRUCTURED DATA

---

## 1. High-Scale Sitemap Sharding Architecture

Search engine crawlers (Googlebot, Bingbot) enforce strict limits on XML sitemaps: a maximum of **50,000 URLs or 50 MB** per sitemap file. With hundreds of thousands of programmatic educational URLs (questions, theorems, curriculum hubs, and tests), Guide My Prep implements dynamic **40,000-URL safe sitemap sharding**.

```mermaid
graph TD
    Googlebot[Search Engine Crawler / Googlebot] -->|GET /robots.txt| Robots[app/robots.ts]
    Robots -->|References| Index[Sitemap Index /sitemap.xml]
    
    Index --> Shard0["/sitemaps/0 (Core Hubs, Mentors, Sarat Sir, Nitesh Jha & Courses)"]
    Index --> Shard1["/sitemaps/1 (Questions 1 – 40,000)"]
    Index --> Shard2["/sitemaps/2 (Theorems & Proofs)"]
    Index --> Shard3["/sitemaps/3 (CBT Mock Tests)"]
    Index --> Shard4["/sitemaps/4 (Academic Blogs)"]
    Index --> Shard5["/sitemaps/5 (Syllabus & Curricula)"]
    Index --> Shard6["/sitemaps/6 (Search Hubs)"]
    Index --> Shard7["/sitemaps/7 (529+ Formulas & Curves)"]
    Index --> Shard8["/sitemaps/8 (Kolkata 177-PIN Local Coaching Hubs)"]
    Index --> Shard9["/sitemaps/9 (Announcements & Exam Booster pSEO)"]
```

---

## 2. Next.js 16 Implementation

### 2.1 Shard Manifest Generator (`next-client/app/sitemap.ts`)
Next.js 16 supports native dynamic sitemap generation via `generateSitemaps()`:

```typescript
export async function generateSitemaps() {
  const totalUrls = await getEstimatedTotalPublicUrls();
  const shardCount = Math.max(1, Math.ceil(totalUrls / 40000));
  
  return Array.from({ length: shardCount }, (_, i) => ({ id: i }));
}
```

### 2.2 Dynamic XML Route Handler (`next-client/app/sitemaps/[id]/route.ts`)
Each shard is generated on demand as a streaming XML payload:
- Queries the dynamic taxonomy tree and question catalog corresponding to offset `id * 40000`.
- Generates compliant XML with `<loc>`, `<lastmod>`, `<changefreq>`, and `<priority>`.
- Returns `Content-Type: application/xml` with edge cache headers (`stale-while-revalidate`).

### 2.3 Crawler Directives & Agentic GEO Discovery (`app/robots.ts`, `/llms.txt`, `/llms-full.txt`, `/agent-facts.json`)
Declares allowed paths (`/`, `/sarat-sir`, `/nitesh-jha`, `/mentors`, `/courses`, `/coaching-in`, `/learn`, `/tests`, `/blog`, `/admissions`, `/llms.txt`, `/llms-full.txt`, `/agent-facts.json`, `/api/og`, `/og`) across standard crawlers and AI search bots (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`), while disallowing private portals (`/admin`, `/faculty`, `/teacher`, `/portal`, `/login`). Also serves `/sitemap.xml` directly as `<urlset>` when total URLs $\le 40,000$ or as `<sitemapindex>` across Shards `0–9`.

---

## 3. Rich Results Structured Data (Schema.org JSON-LD)

To dominate Google Search SERP features (Rich Snippets, People Also Ask, Question Carousels, Math Solvers), all dynamic pages inject verified JSON-LD schemas:

| Schema.org Type | Target Page | Key Properties | Google Rich Feature |
|---|---|---|---|
| **`QAPage`** | Question Viewer (`/learn/.../q-*`) | `mainEntity.name`, `acceptedAnswer.text`, `suggestedAnswer` | Direct answer rich snippet in SERP |
| **`Article` + `MathSolver`** | Theorem Viewer (`/learn/.../theorem-*`) | `headline`, `mathExpression`, `educationalLevel` | Math step-by-step solver box |
| **`Quiz`** | Test Engine (`/tests/...`) | `educationalLevel`, `timeRequired`, `hasPart` | Practice problem & quiz rich card |
| **`BreadcrumbList`** | All Catch-All Hubs | `itemListElement.position`, `name`, `item` | Hierarchical URL breadcrumb in Google search |
| **`Course`** | Curriculum Hubs | `courseCode`, `provider`, `hasCourseInstance` | Structured educational course badge |

---

## 4. Verification Suite (`server/scripts/validateSchemaOrg.js`)

The project includes an automated verification script that executes schema assertions across all 5 JSON-LD types:
```bash
node server/scripts/validateSchemaOrg.js
```
Ensures all required Schema.org fields are present, syntax is valid JSON, and no broken URLs exist before production deployments.

