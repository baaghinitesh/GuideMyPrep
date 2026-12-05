# 01 — Guide My Prep PLATFORM SYSTEM ARCHITECTURE & ENGINEERING SPECIFICATION

---

## 1. Architectural Overview

The **Guide My Prep** platform is an enterprise-grade academic management system designed to support foundation and senior secondary coaching operations. It bridges institutional management, academic delivery, lead pipelines, student performance analytics, and cloud file distribution into a unified, secure platform.

```mermaid
graph TD
    subgraph Client Tier ["Next.js 16 App Router (:3000)"]
        PublicSide["Public Website (/)"]
        LearnHub["Academic Vault (/learn/...)"]
        TestHub["Test Series Engine (/tests/...)"]
        AdminSide["Admin Operations (/admin)"]
        FacultySide["Faculty Console (/faculty)"]
        StudentSide["Student Portal (/portal)"]
        OfflineCBT["IndexedDB Offline Exam Runner"]
    end

    subgraph Edge & Micro-Services
        CFWorker["Cloudflare Search Worker\n(api-search.guidemyprep.com)"]
        CF_D1_Q["Cloudflare D1 Questions DB\n(FTS5 Search)"]
        CF_D1_C["Cloudflare D1 Curriculum DB\n(FTS5 Search)"]
        R2_CDN["Cloudflare R2 Educational Vault\n(cdn.guidemyprep.com)"]
    end

    subgraph Service Tier ["Express API Server (:5000)"]
        AuthMid["JWT Auth & Better Auth Middleware"]
        AuditMid["Immutable Audit Logger"]
        RateLimiter["Rate Limiter & Helmet"]
        APIRouters["REST Controllers & Taxonomy Engine"]
        OCCService["Hydrate-on-Edit & OCC Engine"]
        TestScoreEngine["In-Memory Atomic Scoring (1ms)"]
        DNSService["DoH Resilient DNS Interceptor"]
    end

    subgraph Data & Multi-Cloud Tier
        NeonPG[(Neon Lakebase Postgres\nRelational ACID & Submissions)]
        NeonAuth[(Neon Managed Better Auth)]
        NeonS3[(Neon Object Storage\nAdmin Backups & Cold Store)]
        MongoDB[(MongoDB Atlas M0\nOperations, CRM & Active Drafts)]
        Cloudinary[(Cloudinary Media boy73zrl)]
    end

    ClientTier -->|REST API over Bearer JWT| ServiceTier
    ClientTier -->|< 5ms Edge Query| CFWorker
    CFWorker --> CF_D1_Q
    CFWorker --> CF_D1_C
    ClientTier -->|Direct Static Fetch| R2_CDN
    ServiceTier -->|pg Pool & @neondatabase/serverless| NeonPG
    ServiceTier -->|Mongoose ODM| MongoDB
    ServiceTier -->|S3 SDK / Presigned URLs| R2_CDN
    ServiceTier -->|Path-Style S3 / GZIP Dumps| NeonS3
    ClientTier -->|Lossless WebP Compression| Cloudinary
```

---

## 2. Technology Stack & Decoupling

| Layer | Technology | Version / Config | Key Architectural Responsibilities |
|---|---|---|---|
| **Frontend Framework** | Next.js (App Router) | v16.3+ with Webpack & Turbopack | SSR, Static Shells, Dynamic Route Segmenting (`/learn/...`, `/tests/...`), Sharded Sitemaps. |
| **Styling Engine** | Vanilla CSS + Tokens | `app/globals.css`, `dashboard.css` | Dual-theme token variables (`--bg-base`, `--text-primary`), KaTeX formulas, `.btn-sq` standard. |
| **Formula Rendering** | KaTeX Engine | v0.16.11 | Fast, zero-crash inline and block mathematical equation rendering. |
| **Offline Exam DB** | Browser IndexedDB | `GUIDE_MY_PREP_CBT_EXAM_STORE` | Zero-loss offline exam runner, real-time tick saving, and anti-tamper state. |
| **Type System** | TypeScript Strict | `types/index.ts` | Complete static contract coverage across models, taxonomy, and API responses. |
| **Backend Runtime** | Node.js (ES Modules) | v20.x+ (`"type": "module"`) | Asynchronous non-blocking event loop, strict ES module imports. |
| **API Framework** | Express.js | v4.21+ | REST endpoint routing, middleware chaining, JSON serialization. |
| **Relational Database** | Neon Lakebase Postgres | Serverless (Singapore `ap-southeast-1`) | ACID relational storage, high-throughput exam score ingestion, and rank percentiles. |
| **Auth Provider** | Neon Managed Better Auth | `neon_auth` relational schema | Multi-tenant authentication, session management, and JWT verification. |
| **Admin Object Store** | Neon S3 Object Storage | `uploads` bucket | GZIP database backup archives and institutional admin storage. |
| **Curriculum & Search DB**| Cloudflare D1 | Serverless SQLite (APAC) | FTS5 full-text search index, catalog cards (< 0.40ms query latency). |
| **Worker Micro-API** | Cloudflare Workers | `api-search.guidemyprep.com` | High-speed D1 query proxy bypassing Cloudflare REST API rate limits. |
| **Document Storage** | Cloudflare R2 | `guide-my-prep-documentations` | Zero-egress educational vault on `cdn.guidemyprep.com` with 1-year smart tiered cache. |
| **Documentary DB** | MongoDB Atlas M0 | v8.9+ (512 MB Cluster0) | Active teacher drafts, admissions CRM, audit logs, and OCC version tracking. |
| **Image CDN** | Cloudinary | `CLOUDINARY_CLOUD_NAME=boy73zrl` | Raster images with mandatory client-side lossless WebP optimization (`compressImageLossless`). |

---

## 3. Client-Server Communication Contract

### Typed Client Fetcher (`next-client/lib/api.ts`)
All network interactions between the Next.js client and the Express backend flow through a centralized, typed wrapper:

```typescript
export async function clientFetch<T>(
  endpoint: string,
  options: RequestInit = {}
): Promise<{ success: boolean; data?: T; message?: string }> {
  const token = typeof window !== 'undefined' ? localStorage.getItem('token') : null;
  const headers: Record<string, string> = {
    'Content-Type': 'application/json',
    ...(options.headers as Record<string, string>),
  };
  if (token) headers['Authorization'] = `Bearer ${token}`;

  const res = await fetch(`${API_BASE_URL}${endpoint}`, { credentials: 'omit', ...options, headers });
  return await res.json();
}
```

### Response Serialization Envelope
Every backend controller emits a predictable, standardized JSON envelope:

```json
{
  "success": true,
  "data": { ... },
  "message": "Operation completed successfully",
  "count": 25
}
```

In error scenarios:
```json
{
  "success": false,
  "message": "Resource conflict: Room 1 is already allocated for Batch 10A at 17:00."
}
```

---

## 4. Full-Stack State Decoupling & Port Isolation

```
Root Workspace (d:\projects\guide-my-prep)
├── package.json               --> Root orchestration scripts (concurrently)
├── server/                    --> Express Backend (:5000)
│   ├── config/                --> MongoDB connection & cloud configs
│   ├── controllers/           --> Business logic execution
│   ├── middleware/            --> Auth, RBAC, Audit, Rate Limiting
│   ├── models/                --> Mongoose document schemas
│   ├── routes/                --> Express router mountings
│   ├── services/              --> Pure algorithmic engines (CSP, CTT, Risk)
│   └── server.js              --> HTTP listener and middleware pipeline
└── next-client/               --> Next.js 16 Client (:3000)
    ├── app/                   --> App Router pages and layouts
    ├── components/            --> Modular React UI components
    ├── hooks/                 --> Custom React state hooks
    ├── lib/                   --> Client API fetchers, image compression
    └── types/                 --> TypeScript definitions
```

- **Port 3000:** Dedicated to Next.js Turbopack dev server. Client-rendered UI, static assets, and SSR route handlers.
- **Port 5000:** Dedicated to Express REST API. Mongoose database connection, auth token issuing, and file upload pipelines.
- **Concurrent Startup:** Running `npm run dev` in the root workspace initiates both services concurrently with coordinated console outputs.

---

## 5. Architectural Guardrails & Coding Rules

1. **Absolute File Size Constraint (< 1,000 Lines):**
   - **STRICT MANDATE:** Under no circumstances may any source code file exceed 1,000 lines. The target maintainability threshold is **under 400 lines**.
   - Modular decomposition must be applied: extract subcomponents into subdirectories (`components/admin/courses/`, `components/portal/`), move algorithmic helpers to `services/` or `lib/`, and centralize interfaces in `types/`.
2. **Dual-Theme Token Purity:**
   - Color hex values must never be hardcoded in component JSX inline styles.
   - All styling must reference CSS custom property variables (`var(--bg-base)`, `var(--text-primary)`, `var(--border-subtle)`).
3. **SSR & Hydration Safety:**
   - Global root layouts must include `<html lang="en" suppressHydrationWarning>` and `<body suppressHydrationWarning>` to prevent browser extension attribute injection from triggering hydration mismatches.
4. **Master Admin Non-Lockout Guarantee:**
   - The primary Master Admin account (`admin@guidemyprep.com`) cannot be deleted, deactivated, or stripped of administrative permissions.

