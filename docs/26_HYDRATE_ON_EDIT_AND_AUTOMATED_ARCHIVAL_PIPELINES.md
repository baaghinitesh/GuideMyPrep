# 26 — Guide My Prep HYDRATE-ON-EDIT & AUTOMATED ARCHIVAL PIPELINES

---

## 1. Motivation: Infinite Scaling Under MongoDB M0 Constraints

MongoDB Atlas Free Tier (M0) provides a hard limit of **512 MB of storage**. Storing 500,000 competitive exam questions directly in M0 documents would rapidly consume database memory, exhaust connection ceilings, and risk instance termination.

The **Guide My Prep Hydrate-on-Edit & Cold Archival Pipeline** ensures that the MongoDB database footprint remains **strictly below 50 MB forever**, regardless of whether the academic repository contains 50,000 or 5,000,000 questions.

```mermaid
graph LR
    subgraph Master Cold Storage
        R2[(Cloudflare R2 Cold Master Vault<br/>500k+ Questions)]
        D1[(Cloudflare D1 Edge SQLite<br/>Indexed Search)]
    end

    subgraph Hot Active Editing
        M0[(MongoDB Atlas M0 QuestionDraft<br/>Active Work In Progress < 50 MB)]
    end

    Faculty[Faculty / Content Editor] -->|1. Request Edit| Hydrate[hydrateOnEditService]
    Hydrate -->|2. Pull JSON| R2
    Hydrate -->|3. Hydrate with OCC Lock| M0
    Faculty -->|4. Save & Publish| Publisher[Publish Engine]
    Publisher -->|5. Commit New Version| R2
    Publisher -->|6. Sync FTS5 Index| D1
    Publisher -->|7. Mark Inactive| M0
    Purge[Cron Purge Job] -->|8. Delete drafts > 30 days| M0
```

---

## 2. Hydrate-on-Edit Model (`server/models/QuestionDraft.js`)

Only questions currently undergoing active authorship, review, or revision exist in MongoDB:

```javascript
const QuestionDraftSchema = new mongoose.Schema({
  questionId: { type: String, required: true, unique: true, index: true },
  title: { type: String, required: true },
  content: { type: mongoose.Schema.Types.Mixed, required: true },
  version: { type: Number, default: 1 },
  status: { 
    type: String, 
    enum: ['draft', 'in_review', 'approved', 'published'], 
    default: 'draft' 
  },
  isLocked: { type: Boolean, default: false },
  lockedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  lockedAt: { type: Date },
  publishedAt: { type: Date },
  lastHydratedFromR2At: { type: Date }
}, { timestamps: true });
```

---

## 3. Optimistic Concurrency Control (OCC) Engine

Implemented in `server/services/hydrateOnEditService.js`:

1. **Hydrate on Demand (`hydrateQuestionForEdit`):**
   - Checks if active draft exists in MongoDB.
   - If missing, retrieves the canonical JSON from Cloudflare R2 (`questions/{questionId}.json`) and creates a draft with `version = 1`.
2. **OCC Conflict Resolution (`saveQuestionDraft`):**
   - Editors pass the draft `version` they modified.
   - If `version` does not match the database state, the server aborts with:
     ```json
     { "success": false, "code": "OCC_VERSION_CONFLICT", "message": "Draft modified by another editor." }
     ```
   - On valid save, version increments atomically (`version + 1`).
3. **Automated 30-Day Purge (`purgeStaleDrafts`):**
   - Removes drafts in `'published'` status older than 30 days.
   - R2 and D1 remain the permanent source of truth, keeping M0 permanently lean.

---

## 4. Automated GZIP Database Backups (`server/scripts/backupDatabase.js`)

To guarantee institutional disaster recovery, all operational MongoDB collections are streamed, compressed, and archived daily to **Neon Object Storage**:

- **Compression:** Streamed in-memory via Node.js native `zlib.createGzip()`.
- **Target Bucket:** `uploads` on Neon Object Storage (`nak_live_*`).
- **Destination Path:** `backups/guide_my_prep_backup_YYYY-MM-DDTHH-mm-ss.json.gz`.
- **Performance:** Full database backup compressed and uploaded in **$\sim 2000\text{ ms}$**.
- **GitHub Actions Automation (`.github/workflows/daily-backup.yml`):**
  - Runs daily at `02:00 UTC` via GitHub Actions cron.
  - Stores backup run status in GitHub workflow run logs.

