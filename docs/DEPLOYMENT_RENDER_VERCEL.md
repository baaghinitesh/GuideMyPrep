# Deployment Guide: Render (Express API) + Vercel (Next.js 16)

Guide My Prep is pre-configured for decoupled cloud hosting across **Render** (Node.js/Express API) and **Vercel** (Next.js App Router SSR/SSG frontend), complete with a dual-layer 5-minute anti-sleep keepalive system.

---

## 1. Backend Deployment on Render (`render.yaml`)

1. Connect the repository in **Render → New → Blueprint** (it automatically reads root [`render.yaml`](https://guidemyprep.com)) OR create a Web Service manually with:
   - **Root Directory:** `server`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/api/ping`
2. Set the secret environment variables in Render Dashboard (`NODE_ENV=production`, `ENABLE_SELF_PING=true`, `MONGO_URI`, `JWT_SECRET`, `CLIENT_URL=https://guidemyprep.com`, `ALLOWED_ORIGINS=https://guidemyprep.com,https://www.guidemyprep.com`, plus Cloudinary, R2, iLoveAPI, and Neon keys matching `server/.env.example`).
3. Reverse-proxy compatibility (`app.set('trust proxy', 1)`), CORS support for Vercel (`*.vercel.app` & custom domains), and fast zero-DB-wake keepalive endpoints (`GET /api/ping` & `GET /ping`) are built into [`server/server.js`](https://guidemyprep.com).

---

## 2. Anti-Sleep Keepalive System (Every 5 Minutes)

To prevent Render free-tier instances from sleeping:

1. **In-Process Express Self-Pinger ([`server/utils/selfPing.js`](https://guidemyprep.com)):**
   - Automatically uses `RENDER_EXTERNAL_URL` (auto-injected by Render) or `SELF_PING_URL` when `NODE_ENV=production` or `ENABLE_SELF_PING=true`.
   - Pings `/api/ping` every **5 minutes (`300,000 ms`)** with an 8-second timeout without waking Neon/cloud databases.
2. **External GitHub Actions 5-Minute Cron ([`.github/workflows/render-keepalive.yml`](https://guidemyprep.com)):**
   - Runs every 5 minutes (`cron: '*/5 * * * *'`) outside Render so the backend wakes immediately even after a cold restart.
   - To activate: in GitHub Repository **Settings → Secrets and variables → Actions → Variables**, add **`RENDER_API_URL`** set to your live Render base URL (`https://guide-my-prep.onrender.com`).
3. **Frontend Relay Endpoint ([`/api/keepalive`](https://guidemyprep.com)):**
   - Exposes `GET https://guidemyprep.com/api/keepalive` on Vercel to verify end-to-end Vercel → Render reachability.

---

## 3. Frontend Deployment on Vercel (`next-client/vercel.json`)

1. Import the repository in **Vercel → Add New Project** and set:
   - **Root Directory:** `next-client`
   - **Framework Preset:** `Next.js` (auto-reads [`next-client/vercel.json`](https://guidemyprep.com))
2. Configure environment variables in Vercel Project Settings (see [`next-client/.env.example`](https://guidemyprep.com)):
   - `NEXT_PUBLIC_API_URL=https://guide-my-prep.onrender.com/api`
   - `NEXT_PUBLIC_SITE_URL=https://guidemyprep.com`
   - `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=boy73zrl`
   - `NEXT_PUBLIC_CDN_URL=...` and `NEXT_PUBLIC_D1_WORKER_URL=...`
3. Attach `guidemyprep.com` and `www.guidemyprep.com` domains in Vercel, then redeploy so sitemaps, canonicals, `/llms.txt`, and `/api/og` cards resolve cleanly.
