# 16 — Guide My Prep STORAGE PIPELINES, R2 VFS & CLOUDINARY SPECIFICATION

---

## 1. Cloud Storage Architecture Overview

The Guide My Prep digital platform utilizes a decoupled storage strategy designed for cost efficiency, zero egress fees, fast global delivery, and data privacy:

```mermaid
graph TD
    Client[Client Browser] -->|Raster Image Upload| Compress[Browser Lossless Compression]
    Compress -->|Direct WebP Upload| Cloudinary[(Cloudinary boy73zrl)]
    
    Admin[Admin / Faculty] -->|PDF Worksheet Upload| API[Express Server]
    API -->|Strict PDF Compression| iLoveAPI[iLoveAPI Engine]
    iLoveAPI -->|Optimized PDF| R2[(Cloudflare R2 Bucket)]
    API -->|Register Path & Permissions| MongoVFS[(MongoDB Document VFS)]
    
    Student[Student Download] -->|Request File| API
    API -->|Verify RBAC| MongoVFS
    API -->|Generate 300s Presigned URL| R2
    R2 -->|Zero-Egress Direct Download| Student
```

---

## 2. Cloudflare R2 Virtual File System (VFS)

Cloudflare R2 provides zero-egress, S3-compatible private object storage for academic materials.

### Virtual File System Decoupling
Rather than maintaining empty folder objects in R2, the folder tree and permissions are managed in MongoDB (`server/models/Document.js`):
- **MongoDB:** Stores folder hierarchy, parent IDs, display labels, created dates, and role permissions.
- **Cloudflare R2:** Stores sanitized, immutable byte streams.
- **Presigned URLs:** Files remain private. When an authorized user requests a download (`GET /api/documents/download/:id`), the backend validates permissions and returns a presigned URL valid for **300 seconds**.

### Standard Path Taxonomy
```text
guide-my-prep-documentations/ (Cloudflare R2 Bucket)
├── administration/
│   ├── faculty_guidelines/
│   ├── student_policies/
│   └── fee_structures/
└── academics/
    ├── cbse/
    │   ├── class_08/
    │   ├── class_09/
    │   ├── class_10/ (mathematics, science, social_science)
    │   ├── class_11/ (physics, chemistry, mathematics, biology)
    │   └── class_12/ (physics, chemistry, mathematics, biology)
    ├── icse/ (classes 08 through 10)
    └── wbbse/ (classes 08 through 12)
```

---

## 3. Strict iLoveAPI Mandate (Rule #7.1)

- **Dedicated Scope:** `ILOVEAPI_SECRET_KEY` is reserved **strictly and exclusively for compressing PDF documents** (Daily Practice Problem worksheets, chapter question banks, OMR diagnostic reports, and institutional circulars).
- **Rule:** Under no circumstances may iLoveAPI be invoked for raster images, vector files, or general media conversions.

---

## 4. Cloudinary & Mandatory Client-Side Lossless Compression (Rule #7.2)

- **Cloudinary Instance:** `CLOUDINARY_CLOUD_NAME=boy73zrl`
- **Single Source of Truth:** All raster photography (hero banners, student avatars, topper galleries, faculty photos) resides in Cloudinary.
- **Mandatory Client-Side Lossless Optimization (`next-client/lib/imageCompression.ts`):**
  - All image files chosen by users or administrators must pass through client-side canvas-based lossless WebP compression **before** being uploaded.
  - Raw multi-megabyte camera photos are rejected at the file picker level until compressed.

---

## 5. Banner & Creative Asset Specifications

| Asset Type | Desktop Dimensions | Mobile Dimensions | Aspect Ratio | Format | Max File Size |
|---|---|---|---|---|---|
| **Hero Carousel Banner** | $1920 \times 800\text{ px}$ | $800 \times 800\text{ px}$ | $21:9$ / $1:1$ | WebP | $\le 250\text{ KB}$ |
| **Course Program Card** | $800 \times 450\text{ px}$ | $600 \times 338\text{ px}$ | $16:9$ | WebP | $\le 120\text{ KB}$ |
| **Faculty Profile Photo** | $400 \times 400\text{ px}$ | $300 \times 300\text{ px}$ | $1:1$ (Square) | WebP | $\le 60\text{ KB}$ |
| **Topper Hall of Fame** | $600 \times 800\text{ px}$ | $450 \times 600\text{ px}$ | $3:4$ (Portrait) | WebP | $\le 100\text{ KB}$ |
| **Campus Photo Gallery** | $1200 \times 800\text{ px}$ | $600 \times 400\text{ px}$ | $3:2$ | WebP | $\le 180\text{ KB}$ |

---

## 6. Neon S3 Object Storage & Disaster Recovery

- **Target Bucket:** `uploads` hosted on Neon Object Storage (`nak_live_*`).
- **Endpoint:** `https://br-wandering-thunder-a1h1zftf.storage.c-1.ap-southeast-1.aws.neon.tech`
- **S3 Configuration Mandate:** S3 clients communicating with Neon Object Storage MUST configure `forcePathStyle: true` to prevent wildcard SSL host mismatch errors.
- **Automated GZIP Snapshots:** Daily cron (`server/scripts/backupDatabase.js`) archives all MongoDB collections into compressed `.json.gz` files stored under `backups/guide_my_prep_backup_*.json.gz`.
- **R2 Master Test Keys:** Sanitized public test papers are stored under `tests/{id}/public_paper.json`, while encrypted scoring keys are isolated in `master-keys/{id}.json` with zero public read permissions.

