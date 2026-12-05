# 34 — FAST-RETRIEVAL SEARCH ENGINE & INVERTED INDEXES

---

## 1. Architectural Strategy

The **Guide My Prep Academic Search Engine** provides sub-30ms instant auto-suggestions and high-relevance full-text search across all educational artifacts:
1. Solved Questions Bank (`QuestionDraft` / `Question`)
2. CBT Mock Tests & Diagnostic Papers (`Quiz`)
3. Curriculum Taxonomy & Chapter Blueprints (`AcademicTaxonomy`)
4. Micro-Batches & Schedules (`Batch`)
5. Institutional Editorial Knowledge Base (`Blog`)
6. Official Circulars & Notices (`Announcement`)

```mermaid
graph TD
    UserQuery[Search Query / Keyword] --> Normalizer[LaTeX Formula Normalizer]
    Normalizer --> Scoring[Weighted Field Scorer\nTitle: 10 | Formula: 8 | Chapter: 5 | Text: 3]
    Scoring --> MongoFTS[MongoDB Atlas Inverted Indexes]
    
    MongoFTS --> InstantAC[Sub-30ms Autocomplete API\n/api/search/autocomplete]
    MongoFTS --> SSRLanding[Public SSR Landing Pages\n/search/[query]]
    MongoFTS --> ModalUI[Universal Search Modal\nCmd+K Client]
```

---

## 2. LaTeX Formula Normalization

Search queries containing mathematical expressions often vary in formatting. The normalizer (`server/lib/searchEngine.js`) standardizes formula tokens before querying:
- Stips outer delimiters (`$$` and `$`).
- Converts LaTeX fractions (`\frac{a}{b}`) into canonical division expressions (`a/b`).
- Replaces multiplication operators (`\cdot`, `\times`) with standard tokens (`*`).
- Enables queries like `1/2 MR^2` and `\frac{1}{2}MR^2` to return identical results.

---

## 3. Weighted Relevance Scoring

| Field | Search Weight | Description |
|---|---|---|
| **Title / Slug / Code** | **10** | Exact match on question title, chapter slug, or batch code. |
| **Key Formula / Theorem Name** | **8** | Match on mathematical equation or formal theorem name. |
| **Chapter & Topic** | **5** | Taxonomy unit or curriculum subtopic match. |
| **Statement / Body Text** | **3** | Core question statement or article excerpt. |
| **Options & Explanation** | **1** | Choice options and solution walkthrough. |

---

## 4. Public SSR Search Landing Pages (`/search/[query]`)

To maximize external search engine indexing (Google, Bing, Perplexity):
- **URL Structure:** Programmatic clean slugs (e.g. `/search/moment-of-inertia`, `/search/jee-main-cbt-mock-test`).
- **Crawler Access:** Explicitly enabled in `app/robots.ts` with `robots: { index: true, follow: true }`.
- **Dynamic Structured Data:** Injects `SearchResultsPage` Schema.org JSON-LD referencing top educational results.
- **Hybrid Rendering:** Pre-renders top 20 matches on the server (SSR), with interactive client-side facets for students.
