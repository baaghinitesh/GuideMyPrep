# 21 — Guide My Prep MULTI-CLOUD DISTRIBUTED SCALE ARCHITECTURE

---

## 1. Executive Multi-Cloud Decoupling Strategy

The **Guide My Prep** enterprise platform operates on a decoupled multi-cloud architecture. Rather than relying on a single monolithic cloud vendor with high egress tariffs, single points of failure, and database connection limits, Guide My Prep distributes operational workloads across specialized edge and serverless backends:

```mermaid
graph TD
    Client[Next.js 16 Web Client / Edge Users]
    
    subgraph Edge Tier [Cloudflare Edge Global CDN]
        CF_Worker[Cloudflare Search Worker]
        D1_Quest[(Cloudflare D1 Questions FTS5)]
        D1_Curric[(Cloudflare D1 Curriculum FTS5)]
        R2_Store[(Cloudflare R2 Academic Vault)]
    end
    
    subgraph App Server Tier [Core Node.js Express Cluster]
        API_Server[Express REST API Cluster]
        Taxonomy[Dynamic Taxonomy Engine]
        AntiCheat[Anti-Cheat Test Engine]
        HydrateEngine[Hydrate-On-Edit Engine]
    end
    
    subgraph Data Persistence Tier [Specialized Cloud Stores]
        MongoCore[(MongoDB Atlas M0 Transactional Core)]
        NeonPG[(Neon Serverless PostgreSQL)]
        NeonAuth[(Neon Managed Better Auth)]
        NeonS3[(Neon Object Storage / Backups)]
        Cloudinary[(Cloudinary Lossless Media CDN)]
    end

    Client -->|pSEO Search & Auto-Suggest| CF_Worker
    CF_Worker --> D1_Quest
    CF_Worker --> D1_Curric
    Client -->|Static Papers & Public Notes| R2_Store
    Client -->|Authenticated REST API| API_Server
    
    API_Server --> MongoCore
    API_Server --> NeonPG
    API_Server --> NeonAuth
    API_Server --> NeonS3
    API_Server --> R2_Store
    Client -->|Direct Lossless Image Upload| Cloudinary
```

---

## 2. Infrastructure Service Matrix

| Cloud Provider | Service / Database | Primary Functional Purpose | Latency Target | Egress & Billing Tier |
|---|---|---|---|---|
| **Cloudflare** | **D1 (`guide-my-prep-d1-questions`)** | Edge-distributed SQLite questions catalog with FTS5 BM25 search. | $< 1\text{ ms}$ edge | Zero egress fees |
| **Cloudflare** | **D1 (`guide-my-prep-d1-curriculum`)** | Edge curriculum nodes, chapter outlines, and formula theorems. | $< 1\text{ ms}$ edge | Zero egress fees |
| **Cloudflare** | **Workers (`cloudflare-search-worker`)** | Serverless edge router powering auto-suggest and instant search. | $< 10\text{ ms}$ global | Sub-millisecond compute |
| **Cloudflare** | **R2 (`guide-my-prep-documentations`)** | Zero-egress S3-compatible storage for DPPs, mock papers, and cold JSON archives. | Global CDN edge | \$0.00 egress |
| **Neon** | **Serverless PostgreSQL (`neondb`)** | Relational exam submission logging (`exam_submissions`), atomic grade ledgers. | Pooled pgbouncer $< 50\text{ ms}$ | Auto-scale to 0 CU |
| **Neon** | **Managed Better Auth (`neon_auth`)** | Enterprise user identity, sessions, password hashes, and OAuth routing. | Sub-second auth verification | Built-in managed auth |
| **Neon** | **Object Storage (`uploads`)** | Daily automated database GZIP backup storage and cold disaster recovery snapshots. | S3 Path-Style API | Isolated encrypted vault |
| **Cloudinary** | **Lossless Media CDN (`boy73zrl`)** | High-resolution academic photography, campus banners, topper galleries. | Optimized WebP/AVIF edge | Lossless client compression |
| **MongoDB Atlas** | **M0 Cluster (`cluster0`)** | Operational operational state: CRM leads, batch timetables, active attendance. | WiredTiger indexed | Capped $< 50\text{ MB}$ footprint |

---

## 3. High Availability & Connection Resilience

### 3.1 DNS over HTTPS (DoH) Edge Fallback
To ensure maximum availability for students across residential broadband and mobile networks across West Bengal and India, API client lookups implement an automated DNS-over-HTTPS (DoH) resolver fallback using Cloudflare `1.1.1.1` and Google `8.8.8.8` to defeat ISP-level DNS cache poisoning or timeout hazards.

### 3.2 Neon Connection Pooling (`pgbouncer`)
- Primary connection string utilizes the Neon pooling endpoint (`ep-delicate-bar-a15ofwik-pooler.ap-southeast-1.aws.neon.tech`).
- Mitigates connection exhaustion during high-concurrency exam submission peaks (e.g., 2,000 students submitting JEE mocks simultaneously).
- Idle compute scales to zero during overnight quiet hours, cutting operational costs to zero.

### 3.3 S3 Path-Style Endpoint Compatibility
To ensure interoperability between Cloudflare R2 and Neon Object Storage, the AWS S3 SDK v3 client configuration explicitly enforces:
```javascript
forcePathStyle: true
```
This avoids subdomain SSL wildcard mismatch issues when interacting with custom multi-tenant storage endpoints.

