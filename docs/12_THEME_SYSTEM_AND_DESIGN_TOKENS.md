# 12 — Guide My Prep DUAL-THEME ENGINE & DESIGN TOKEN SPECIFICATION

---

## 1. Dual-Theme Architectural Principle (Rule #2)

The Guide My Prep platform supports seamless runtime switching between two high-contrast themes, with **Clean Alabaster Light as the default and primary application theme**:
1. **Clean Alabaster Light (Default Production Theme):** Pure neutral alabaster surfaces (`#F7F9FB` to `#FFFFFF`) with crisp Obsidian Ink typography (`#0F172A` / `#1E293B`), primary **Ocean Cerulean (`#0685AE`)**, **Imperial Gold (`#FCC222`)**, and **Royal Amethyst (`#7E22CE`)**.
2. **Obsidian Dark (Night-Study / Low-Light):** Pure Obsidian Charcoal surfaces (`#09090B` to `#181B22`) accented with luminous **Sky Cerulean (`#38BDF8` / `#0685AE`)**, **Imperial Gold (`#FCC222`)**, and **Royal Amethyst (`#C084FC` / `#7E22CE`)**.

---

## 2. Theme Provider & Runtime Synchronization

- **State Persistence:** Stored in browser `localStorage` under the key `guide_my_prep_theme`.
- **DOM Binding:** Synchronized to the root element: `<html data-theme="dark|light">`.
- **Zero Hydration Flickering:** Initial script in `next-client/app/layout.tsx` checks `localStorage` and system preferences before initial paint.

---

## 3. CSS Semantic Custom Property Tokens (`globals.css`)

Never hardcode hex values (`#fff`, `#000`, `#ff7722`) in component JSX inline styles. Always reference semantic CSS variables:

### Surface Backgrounds
| Token Variable | Obsidian Dark Value | Clean Alabaster Light Value | Pedagogical Usage |
|---|---|---|---|
| `--bg-base` | `#09090B` | `#F7F9FB` (Clean Alabaster) | Pure neutral viewport background preventing color mud. |
| `--bg-surface` | `#111318` | `#FFFFFF` | Navigation headers, panels, and footers. |
| `--bg-card` | `#12151C` | `#FFFFFF` | Standard card and list-item background. |
| `--bg-elevated` | `#181B22` | `#F1F5F9` | Modals, dropdowns, and drawers. |
| `--bg-glass` | `rgba(17, 19, 24, 0.88)` | `rgba(255, 255, 255, 0.96)` | Frosted glass floating elements. |

> [!NOTE]
> **Pure Surface Calibration:** To keep `#0685AE`, `#FCC222`, and `#7E22CE` sharp and high-contrast without color mud, Light Mode uses pure `#F7F9FB` / `#FFFFFF` surfaces and Dark Mode uses pure charcoal `#09090B` / `#12151C` surfaces rather than tinted blue backgrounds.

### Typography Tokens
| Token Variable | Obsidian Dark Value | Clean Alabaster Light Value | Usage |
|---|---|---|---|
| `--text-heading` | `#FAFAFA` | `#0F172A` | Main page headings and titles. |
| `--text-primary` | `#E4E4E7` | `#1E293B` | Body copy and descriptions. |
| `--text-secondary` | `#A1A1AA` | `#475569` | Secondary labels and supporting copy. |
| `--text-muted` | `#71717A` | `#64748B` | Timestamps, captions, micro-labels. |
| `--text-gold` | `#FCC222` | `#A86D00` | Academic achievements, honors, and ranks. |
| `--text-ocean` | `#38BDF8` | `#067CA6` | Primary links and interactive brand labels. |
| `--text-plum` | `#C084FC` | `#7E22CE` | Royal Amethyst accent typography. |

### Border Tokens
| Token Variable | Obsidian Dark Value | Clean Alabaster Light Value | Usage |
|---|---|---|---|
| `--border-subtle` | `#232733` | `#E2E8F0` | Section dividing rules. |
| `--border-card` | `#262B38` | `#E2E8F0` | Card and panel perimeter. |
| `--border-gold` | `rgba(252, 194, 34, 0.42)` | `rgba(252, 194, 34, 0.50)` | Highlighting top performers. |

---

## 4. The 7px Button Radius Standard (`.btn-sq`)

Standardized in `next-client/components/ui/Button.tsx`:

```css
.btn-sq, .btn-circle-expand {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 7px;
  position: relative;
  overflow: hidden;
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.btn-sq .btn-docked-icon {
  border-radius: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-sq::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 119, 34, 0.25) 0%, transparent 70%);
  transform: translate(-50%, -50%);
  transition: width 0.4s ease, height 0.4s ease;
}

.btn-sq:hover::before {
  width: 250%;
  height: 250%;
}
```

### Button Color Contrast Integrity across Themes
To prevent visual wash-out or illegible dark-on-dark text in Light Mode:
- `.btn-sq--navy`, `.btn-sq--sapphire`, `.btn-sq--saffron`, `.btn-sq--emerald`, `.btn-sq--violet`, `.btn-sq--coral`, `.btn-sq--indigo`, `.btn-sq--slate`: All enforce `color: #FFFFFF !important;` and `.btn-text { color: inherit !important; }`.
- `.btn-sq--gold`: Uses rich burnished gold (`#D4AF37`) with obsidian dark text (`#070D1E !important; font-weight: 700;`) when resting, shifting to `#FFFFFF` on hover as the radial navy wipe expands.
- In Light Theme (`[data-theme="light"]`), button text never inherits `--text-primary: #1E293B` on saturated or dark backgrounds.

---

## 5. Canonical Card Component Suite

### 1. `ProfileCard` (`next-client/components/ui/cards/ProfileCard.tsx`)
- Vertical 3.5px left accent rail with color indicators (`emerald`, `sapphire`, `saffron`, `gold`).
- Top badge cluster (`★ PREMIUM`, `★ SUPER-15`, `VERIFIED`) with monospaced system ID.
- Avatar with live online presence dot, verified badge, and structured SVG icon metadata rows.
- Compact ~340px vertical height with footer timestamp.

---

## 6. Dashboard Color Accent & Token Architecture (`dashboard.css`)

To provide visual clarity and prevent sterile, washed-out layouts, dashboard sidebars and top bars implement role-specific color systems:

### 6.1 Role Palettes & Class Bindings
- **Faculty Console (`.sidebar-tab-link--emerald`, `.dashboard-header-bar--emerald`):**
  - Accent Color: Emerald (`#10B981` / `#059669`)
  - Active Left Rail: `border-left: 3.5px solid #10B981`
  - Icon Squircle: 32px container with gradient `linear-gradient(135deg, #10B981 0%, #059669 100%)` and drop glow `rgba(16, 185, 129, 0.38)`.
  - Top Bar: Inset 3px accent rail (`inset 0 3px 0 0 #10B981`).
- **Master Admin Console (`.sidebar-tab-link--saffron`, `.dashboard-header-bar--saffron`):**
  - Accent Color: Imperial Saffron & Gold (`#E36414` / `#D4AF37`)
  - Active Left Rail: `border-left: 3.5px solid #E36414`
  - Icon Squircle: 32px container with gradient `linear-gradient(135deg, #E36414 0%, #D4AF37 100%)` and drop glow.
  - Top Bar: Inset 3px accent rail (`inset 0 3px 0 0 #E36414`).
- **Student & Parent Portal (`.sidebar-tab-link--sapphire`, `.dashboard-header-bar--sapphire`):**
  - Accent Color: Royal Sapphire (`#2563EB` / `#3B82F6`)
  - Active Left Rail: `border-left: 3.5px solid #2563EB`
  - Icon Squircle: 32px container with gradient `linear-gradient(135deg, #2563EB 0%, #3B82F6 100%)` and drop glow.
  - Top Bar: Inset 3px accent rail (`inset 0 3px 0 0 #2563EB`).

### 6.2 Light-Mode Sidebar Surface Gradient
To ensure maximum contrast on light screens:
```css
[data-theme="light"] .dashboard-sidebar-fixed {
  background: linear-gradient(180deg, #FFFFFF 0%, #FBFCFE 50%, #F8FAFC 100%) !important;
  border-right: 1px solid #E2E8F0 !important;
  box-shadow: 2px 0 12px rgba(15, 34, 74, 0.03) !important;
}
```

### 6.3 Tab Text Contrast Standard
**CRITICAL RULE:** The global button class `.btn-sq` enforces `color: #FFFFFF !important` for action buttons. **Under no circumstances should `.btn-sq` be applied to inactive tab pill switchers inside white/elevated containers**.
Doing so results in invisible white text on white backgrounds in Light Mode. All tab bars (e.g. `EduClassCards.tsx`, `CoursesExplorer.tsx`) must use dedicated tab pill classes (`.tab-pill`, `.dashboard-tab-pill`) that inherit semantic `var(--text-secondary)` in inactive states and transition to high-contrast brand gradients when active.

### 2. `OpCard` (`next-client/components/ui/cards/OpCard.tsx`)
- Operational, image-free card for metric KPIs, timetable slots, fee transactions, and doubt tickets.
- 44px frosted square-rounded icon container with subtle lift effect.
- 2-column micro-stat grid with word-wrapped values preventing text truncation.
- Symmetrical flex alignment ensuring action buttons dock at identical baseline heights.

---

## 7. Modern Modal & Form Design Token System

To provide institutional aesthetic consistency matching user requirements:
- **Dim Backdrop Overlay:** `background: rgba(0, 0, 0, 0.72)` in Obsidian Dark; `background: rgba(15, 23, 42, 0.55)` in Clean Alabaster Light, paired with `backdrop-filter: blur(8px)`.
- **Architectural Vector Line-Art Header:** Campus skyline illustration (`FormModalGraphicHeader.tsx`) styled with `stroke-width: 1.6` and `opacity: 0.88`, using `var(--color-saffron)` or `var(--accent-gold)`.
- **Top Action Strip (`.btn-modal-action`):** Dismiss and Clear buttons with 13px typography, subtle borders, and smooth hover state transitions.
- **Floating Semantic Badges (`.form-floating-badge`):** High-contrast micro-labels docked along input top borders.
- **Pill Selectors (`.btn-chip`):** High-contrast category chips with active SVG vector checkmarks.

*(For full implementation patterns, see [31_MODERN_MODAL_FORM_AND_FILTRATION_ENGINE.md](./31_MODERN_MODAL_FORM_AND_FILTRATION_ENGINE.md)).*

---

## 8. Authentic White Text Logo Dual-Theme Architecture

To prevent muddy CSS filter inversions (`brightness(0) invert(1)`) that distort saffron flame colors and cause React hydration mismatches:
1. **Asset Pair**:
   - Light Mode: `/guide-my-prep-logo.png` (dark navy typography with imperial saffron flame).
   - Dark Mode: `/guide-my-prep-logo.png` (crisp white typography with vivid saffron flame and radiant accents).
2. **Native Dual-Image Display Toggling**:
   ```css
   .guide-my-prep-auth-brand-text-img--dark { display: none !important; }
   .guide-my-prep-auth-brand-text-img--light { display: block !important; }

   [data-theme='dark'] .guide-my-prep-auth-brand-text-img--dark { display: block !important; }
   [data-theme='dark'] .guide-my-prep-auth-brand-text-img--light { display: none !important; }
   ```
3. **Universal Deployment**: Integrated across the global Navbar, Footer, Sidebars (Admin, Faculty, Student), Mobile Drawer, and Auth screens.

---

## 9. Full-Screen Edge-to-Edge Auth System & Custom Dropdowns

Auth views (`/login`, `/signup`, `/forgot-password`, `/reset-password`) operate on a dedicated full-screen layout:
1. **Viewport Strategy**:
   - **Desktop**: Full-bleed `height: 100dvh; overflow: hidden;` with zero scroll, two-column split (form left, transparent 3D editorial illustration right).
   - **Mobile / Tablet (`< 1024px`)**: Dynamically unlocks `min-height: 100dvh; overflow-y: auto; -webkit-overflow-scrolling: touch;` so submit buttons and bottom links are easily accessible.
2. **Custom Space-Saving Dropdowns (`AuthSelectDropdown`)**:
   - Eliminates Windows Chrome native `<select>` glitches (tiled chevrons and vertically cut text).
   - Built with flex centering (`display: flex; align-items: center; justify-content: space-between; height: 40px;`), rotating Lucide chevron, and popover listbox (`.guide-my-prep-auth-dropdown-menu`) with active checkmark indicators.


