# 18 — Guide My Prep DEVELOPER ONBOARDING & QUICK START GUIDE

---

## 1. Prerequisites & Tooling

Before setting up the Guide My Prep digital platform, ensure your local development workstation has the following runtimes installed:
- **Node.js:** v20.x or v22.x LTS
- **npm:** v10.x+
- **MongoDB Atlas:** Active cluster or local MongoDB instance (v6.0+)
- **Git:** v2.30+
- **Python / uv (Optional for Knowledge Graph):** `uv tool install graphifyy`

---

## 2. Quick Setup in 4 Steps

### Step 1: Clone & Install Dependencies
```bash
# Navigate to project root
cd d:\projects\guide-my-prep

# Install backend dependencies
cd server && npm install

# Install Next.js frontend dependencies
cd ../next-client && npm install

# Return to root workspace
cd ..
```

### Step 2: Configure Environment Files
Copy the example templates and add required database secrets:

**In `server/.env`:**
```bash
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<USERNAME>:<PASSWORD>@<CLUSTER>.mongodb.net/guidemyprep
JWT_SECRET=<YOUR_SECURE_RANDOM_JWT_SECRET>
JWT_EXPIRE=30d
CLIENT_URL=https://guidemyprep.com
CLOUDINARY_CLOUD_NAME=boy73zrl
CLOUDINARY_API_KEY=[API_KEY]
CLOUDINARY_API_SECRET=[API_SECRET]
ILOVEAPI_PUBLIC_KEY=[PUBLIC_KEY]
ILOVEAPI_SECRET_KEY=[SECRET_KEY]
```

**In `next-client/.env.local`:**
```bash
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=boy73zrl
```

### Step 3: Seed Database Fixtures
Populate MongoDB with default demo students, faculty, batches, fee transactions, and courses:
```bash
# From workspace root
npm run seed
```

### Step 4: Launch Concurrent Dev Servers
```bash
# From workspace root
npm run dev
```
- **Next.js Client:** `https://guidemyprep.com`
- **Express REST API:** `http://localhost:5000`
- **API Health Check:** `https://guidemyprep.com/api/keepalive`

---

## 3. Active Verification & Quality Assurance

### Run TypeScript Static Compiler Check
Verify that all types, props, and client-server interfaces compile cleanly:
```bash
npm --prefix next-client exec -- tsc --noEmit
```
*Expected output: Code 0 with zero compiler diagnostics.*

### Verify Codebase Line-Count Constraint (Rule #1)
Ensure no file exceeds 1,000 lines:
```bash
node -e "const fs = require('fs'); const path = require('path'); function check(d) { for (const e of fs.readdirSync(d, { withFileTypes: true })) { const p = path.join(d, e.name); if (e.isDirectory()) { if (e.name !== 'node_modules' && e.name !== '.next') check(p); } else if (e.name.endsWith('.ts') || e.name.endsWith('.tsx') || e.name.endsWith('.js')) { const l = fs.readFileSync(p, 'utf8').split('\n').length; if (l >= 1000) console.log('OVER 1000:', p, l); } } } check('next-client'); check('server'); console.log('Check complete.');"
```

### Update Code Knowledge Graph (Graphify)
```bash
uv tool run --from graphifyy graphify update .
```
*AST-only scan updates `graphify-out/graph.json` without API token consumption.*

---

## 4. Key Architectural Standards Checklist

Before committing any code or submitting pull requests:
- [ ] **File Size Constraint:** Strictly under 1,000 lines (recommended target: under 400 lines).
- [ ] **Dual-Theme Engine:** No hardcoded hex values in JSX inline styles; semantic CSS tokens only (`var(--bg-base)`, `var(--text-primary)`).
- [ ] **Hydration Safety:** Preserved `suppressHydrationWarning` on `<html>` and `<body>` in `app/layout.tsx`.
- [ ] **Button Standard:** Uses `.btn-sq` / `.btn-circle-expand` with $7\text{px}$ radius.
- [ ] **Four Portals Boundary:** Code strictly belongs to Public (`/`), Admin (`/admin`), Faculty (`/faculty`), or Student/Parent (`/portal`).
- [ ] **Audit Logging:** Destructive administrative operations invoke `AuditLog.create()`.

