# Guide My Prep PLATFORM — MASTER DASHBOARD CREATIVE GRAPHICS & KINETIC BACKGROUND ENGINE

*Document ID: 32_DASHBOARD_CREATIVE_GRAPHICS_AND_BACKGROUND_ENGINE*  
*Status: Approved Production Specification*  
*Last Updated: November 2026*  

---

## 1. Executive Summary & Design Mandate

Following institutional design review and creative reference art directives, this system delivers an interactive, theme-responsive 3D kinetic graphic background engine tailored specifically for:
1. **Admin Console (`/admin`)** — Command center leadership, isometric institutional data blocks, and security telemetry.
2. **Faculty / Teacher Console (`/teacher` / `/faculty`)** — Scholarly excellence, curriculum milestone pathways, and mentorship lightbulbs.
3. **Student & Parent Portal (`/portal`)** — Aspirational learning voyages, soaring origami paper airplanes, and top-rank milestone stairs.
4. **Dedicated Sidebars** across all three side apps — Frosted glass acrylic backing with scaled vertical perspective canvases.

> [!IMPORTANT]
> **Strict Public Side Isolation:**  
> The public-facing website (`/`, `/courses`, `/about`, `/results`, `/admissions`) retains its canonical [`CreativeTechBackground.tsx`](https://guidemyprep.com) canvas without modification.

---

## 2. Reference Art Synthesis & Visual Layers

The background aesthetic directly synthesizes two creative reference artworks provided for the Guide My Prep brand identity:

### Reference Artwork 1: 3D Isometric Geometric Crystals & Perspective Rays
- **Orthogonal Vanishing Point Rays:** Construction lines receding to an atmospheric focal point with traveling photon packets (`@keyframes photonTravel1`, `@keyframes photonTravel2`).
- **Multi-Chromatic 3D Glass Cubes:** Translucent isometric blocks with top, left, and right perspective facets, glowing edge wireframes, and interior crystal refraction highlights:
  - *Sky Cyan Cube:* `#38BDF8` / `#0284C7` (clarity and vision).
  - *Amber / Saffron Cube:* `#FDE047` / `#EA580C` (Guide My Prep institutional gold).
  - *Royal Sapphire Cube:* `#818CF8` / `#4338CA` (academic authority).
  - *Vivid Magenta / Purple Cube:* `#E879F9` / `#9333EA` (creative curiosity).
  - *Mint Emerald Cube:* `#6EE7B7` / `#059669` (growth and discipline).
- **Subtle Ambient Halos:** Spatial depth radial vignettes calming the center of the viewport for foreground content contrast.

### Reference Artwork 2: Academic Ambition & Visionary Kinetic Motifs
- **Soaring Origami Paper Airplanes:** Aerodynamically modeled paper planes gliding upward along curved dashed trails (`@keyframes planeGlideMain`).
- **Incandescent Idea Lightbulbs:** Golden bulb contour with glowing filament pulse (`@keyframes bulbFilamentPulse`) and four-point idea sparks.
- **Milestone Growth Staircase:** Step-level progress chart leading upward to top rank targets.
- **Orbital Knowledge Spheres:** Elliptical coordinate rings revolving with satellite learning nodes (`@keyframes orbitRotateSlow`).

---

## 3. Modular Architecture (`next-client/components/design/dashboard/`)

```
next-client/components/design/dashboard/
├── AcademicIllustrationLayer.tsx # Collaborative whiteboard, climber staircase, analytics charts, textbooks
├── KineticSkyMotifs.tsx          # Soaring yellow origami paper planes, glowing idea bulb, orbital globe
├── DashboardCanvas.tsx           # Master full-screen responsive SVG composition
├── SidebarCanvas.tsx             # Scaled 320x900 vertical canvas for 305px sidebar columns
└── DashboardBackground.tsx       # Universal wrapper, theme transitions, contrast tokens
```

### Component Roles & Specifications:
1. [`AcademicIllustrationLayer.tsx`](https://guidemyprep.com):
   - Left Scene: Collaborative planning whiteboard with yellow/coral/teal Kanban sticky notes and mentoring faculty.
   - Right Scene: Milestone staircase with student climbing with backpack toward top ranks, upward growth curve, colorful analytics bar chart (emerald, sky cyan, amber, coral), pie chart, and rotating precision engineering gear.
   - Peripheral Desktops: Yellow succulent plant pot, textbook stack (royal blue, coral, yellow), steaming coffee mug, open study journal with fountain pen.
2. [`KineticSkyMotifs.tsx`](https://guidemyprep.com):
   - Soaring Origami Yellow Paper Airplane gliding along an aerodynamic curved dashed trail (`@keyframes planeSwoopMain`).
   - Incandescent Idea Lightbulb with pulsing tungsten filament (`@keyframes bulbFilamentBreathe`), 6 radiant beams, and twinkling 4-point golden star.
   - Global Connectivity Sphere with latitude/longitude grid, continents, and revolving communication satellite nodes.
   - Role badges: Enterprise Shield (Admin), Syllabus Podium (Faculty), Target Compass (Student).
4. [`DashboardCanvas.tsx`](https://guidemyprep.com):
   - High-performance master SVG canvas (`viewBox="0 0 1600 950"`, `preserveAspectRatio="xMidYMid slice"`).
   - Central calming radial vignette ensuring high foreground legibility.
5. [`SidebarCanvas.tsx`](https://guidemyprep.com):
   - Dedicated 320×900 vertical canvas tailored for 305px sidebar rails.
   - Features scaled floating cube clusters, soaring paper plane, and vertical perspective lines.
6. [`DashboardBackground.tsx`](https://guidemyprep.com):
   - Top-level wrapper managing role variant (`admin` | `faculty` | `student`).
   - Dynamic dual-theme background gradient.

---

## 4. Dual-Theme Engine & Contrast Enforcement

| Feature | Clean Alabaster (Light Mode) | Obsidian Dark Mode |
|---|---|---|
| **Base Surface Gradient** | `linear-gradient(150deg, #F0F4FA 0%, #E9EFF6 45%, #EDF3F9 100%)` | `linear-gradient(150deg, #070B14 0%, #0A101E 50%, #080D18 100%)` |
| **Canvas Artwork Opacity** | `0.24` (soft, blueprint-grade, zero glare) | `0.30` (luminous high-tech glowing glass) |
| **Cards & Modals Background** | `100% Solid #FFFFFF` | `100% Solid #10192D` |
| **Table Headers & Cells** | `#F8FAFC` header / `#FFFFFF` cells | `#0B1324` header / `#10192D` cells |
| **Input Fields** | Solid `#FFFFFF`, `#0F172A` text | Solid `#0B1324`, `#F8FAFC` text |
| **Sticky Navigation Bars** | `rgba(255, 255, 255, 0.88)` + `blur(16px)` | `rgba(13, 21, 39, 0.88)` + `blur(16px)` |
| **Sidebar Acrylic Backing** | `rgba(248, 250, 252, 0.88)` + `blur(16px)` | `rgba(8, 12, 20, 0.86)` + `blur(16px)` |

> [!NOTE]
> All foreground operational cards, tables, modals, and input controls enforce strict `opacity: 1 !important;` with solid background fills, ensuring zero text bleed-through or contrast degradation.

---

## 5. Responsive Behavior Across All Screen Sizes

- **Desktop (> 1023px):**
  - Left Sidebar (305px sticky) renders [`SidebarCanvas.tsx`](https://guidemyprep.com) behind frosted acrylic.
  - Main workspace scrolls independently with full-viewport canvas floating in gutters and margins.
- **Tablet & Mobile (<= 1023px):**
  - Left Sidebar transforms into a slide-in drawer (`width: 295px; max-width: 86vw`) with smooth cubic bezier slide animation.
  - Sticky mobile header with frosted blur (`backdrop-filter: blur(16px)`).
  - Main scroll pane accommodates single-column cards with responsive tables.

