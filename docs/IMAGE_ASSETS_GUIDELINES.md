# GUIDE MY PREP — OFFICIAL IMAGE ASSET & DIMENSION GUIDELINES

This document serves as the mandatory reference for all Administrators, Faculty Members, and Engineers uploading visual assets to the Guide My Prep digital platform.

---

## 1. Universal Rules
1. **Lossless Compression (Rule 7.2):** All images are automatically compressed losslessly via `compressImageLossless` before being uploaded to Cloudinary (`CLOUDINARY_CLOUD_NAME=boy73zrl`).
2. **No Text-on-Image for Dynamic Banners:** Never upload banners containing baked-in titles or promotional text (e.g. "School-Sync Batches"). Titles and descriptions are rendered dynamically via Next.js HTML to guarantee dual-theme readability and zero layout clipping.
3. **Dual-Theme Optimization:** Images must retain contrast in both **Obsidian Dark Mode** and **Clean Alabaster Light Mode**.

---

## 2. Dimension & Aspect Ratio Reference Table

| Target UI Section | Page / Route | Aspect Ratio | Recommended Resolution | Description & Best Practices |
| :--- | :--- | :--- | :--- | :--- |
| **Top Admissions Spotlight Banner** | `/courses` | `16:9 Landscape` | `1920 × 1080 px` | Panoramic photographic backdrop of students studying or smart acoustic classrooms. Solid left opacity prevents text collision. |
| **Specialized Board Cohort Cards** | `/courses` | `3:2` or `4:3` | `1200 × 800 px` | Top banner of each curriculum card (ICSE, CBSE, WBBSE). Shows classroom learning, science labs, or textbooks. |
| **Campus Facilities Gallery Cards** | `/courses` | `3:2 Landscape` | `1200 × 800 px` | Full-image card background for classrooms, library, and 1-on-1 doubt desks. Supports multi-slide carousels (2–8 images). |
| **Board Results & Toppers Strip** | `/courses` | `16:10 Landscape` | `1200 × 750 px` | Left showcase card in Toppers Strip. Must feature authentic smiling student achievers with medals or certificates. |
| **Digital Student Portal Showcase** | `/courses` | `4:3` or `3:2` | `1200 × 900 px` | Sits inside the interactive tablet shell mockup next to the 2x2 feature matrix. Never use squished 3:1 letterbox images. |
| **Student Hall of Fame / Toppers** | `/results`, `/` | `1:1 Square` or `4:5` | `600 × 600 px` or `600 × 750 px` | Topper student profile cards with rank, score badge, and school affiliation. |
| **Faculty & Mentor Profiles** | `/faculty`, `/about` | `1:1 Square` | `600 × 600 px` | Senior faculty profile headshots in formal attire with neutral background. |
| **Student & Parent Testimonials** | `/`, `/admissions` | `1:1 Square` | `400 × 400 px` | Reviewer avatar shown in the testimonial carousel. |
| **Academic DPP / Worksheet Attachments** | `/portal`, `/faculty` | `A4 Portrait` | `1240 × 1754 px` | Handwritten problem sheets or printed question sheets uploaded to Doubt Desk. |

---

## 3. UI In-App Guidelines
Every upload field (`ImageUploadField` and `MultiImageUploadField`) across the Admin CMS and Teacher Console displays:
- 📍 **Section:** The exact page and route where the image appears.
- 📐 **Dimensions:** The target resolution and aspect ratio.
- 💡 **Notes:** Content constraints (e.g. no baked-in text, formal headshot, etc.).

---

## 4. Storage Architecture
- **Images:** Stored securely in Cloudinary CDN (`boy73zrl`) under subfolders `/courses`, `/toppers`, `/facilities`, `/faculty`, `/testimonials`.
- **Academic PDFs & Worksheets:** Stored in Cloudflare R2 with zero-egress pricing, compressed via iLoveAPI (strictly PDFs only).

