# 14 — Guide My Prep UI NAVIGATION, SPEED DIAL & FLOATING WIDGETS SPECIFICATION

---

## 1. Floating Speed Dial Widget Architecture

The **Guide My Prep Floating Speed Dial** (`next-client/components/MainAppFloatingWidget.tsx`) provides persistent role-aware quick actions across desktop and mobile screens:

```text
       [ (32px) Help Desk Ticket ]      ▲
       [ (36px) Academic Calendar ]     │
       [ (40px) Timetable Matrix ]      │ Decreasing Diameter
       [ (44px) Quick Call / WhatsApp ] │ (Bottom to Top)
       [ (48px) Saffron Close (X) ]     ▼
```

### Decreasing Capsule Geometry
- **Vertical Alignment:** All circular action capsules align along a single vertical axis ($54\text{px}$ width).
- **Stepped Diameters:** Circular action icons decrease strictly from bottom to top:
  - Base Toggle: $48\text{px}$ diameter with vibrant saffron background (`#FF7722`) and white `CloseIcon`.
  - Action 1: $44\text{px}$
  - Action 2: $40\text{px}$
  - Action 3: $36\text{px}$
  - Action 4: $32\text{px}$
- **Z-Index Layering:** Set to `z-index: 850;`. This ensures the floating widget floats above standard cards and sticky navbars, but is automatically covered by mobile slide-out backdrops (`z-index: 1050;`) and modal dialogs (`z-index: 9999;`).

### Multi-Portal CMS Configuration
Managed dynamically via `FloatingMenuCmsEditor.tsx` in the Admin Console. Each portal surface has independent shortcuts:
- **Public:** Call Us, WhatsApp Counselor, Admissions Inquiry, Slot Matcher.
- **Admin:** New Lead, Add Batch, Add Student, Record Fee.
- **Faculty:** Roll Call, Add DPP, Batch Mark Entry, Doubt Queue.
- **Student:** My Attendance, Download DPP, View Fee Receipt, Submit Doubt.

---

## 2. Right-Edge Sticky Social Bar (`SocialStickyBar.tsx`)

A non-intrusive social presence dock positioned on the right viewport edge:
- **Starting Position:** Begins immediately below the hero header on the right margin.
- **6 Integrated Channels:** Facebook, YouTube, LinkedIn, WhatsApp, Instagram, and Twitter/X.
- **Micro-Interaction:** Resting square icon boxes ($44\text{px}$) expand smoothly to $140\text{px}$ on hover, revealing channel labels.
- **Admin CMS Control:** Channel links and visibility can be updated in real time via `SocialStickyCmsEditor.tsx`.

---

## 3. Navbar Mega-Dropdown Responsive Clamping

The main navigation dropdown menu (`NavbarDropdown.tsx`) provides quick visual navigation across academic programs.

### Viewport Boundary Clamping
To prevent the mega-dropdown from bleeding off the right or left edge of laptop viewports:

```css
.pw-dropdown-menu {
  position: absolute;
  top: 100%;
  width: min(940px, calc(100vw - 32px));
  max-width: 940px;
  box-sizing: border-box;
}

@media (max-width: 1240px) {
  .pw-dropdown-menu {
    left: -120px;
  }
}

@media (max-width: 1080px) {
  .pw-dropdown-menu {
    left: -200px;
  }
}
```

This ensures touch devices and mid-sized desktop screens render the full multi-column grid without triggering horizontal scrollbars.

---

## 4. Mobile Top-Bar Login Pill & Auth Shell Exclusions

### 4.1 Mobile 1-Tap Login Pill (`.pw-nav-mobile-login-pill`)
To guarantee frictionless student access on smartphones without opening drawers or dropdowns:
- A compact, high-contrast action pill is docked directly in the mobile top navigation bar (`next-client/components/Navbar.tsx`) right beside the mobile hamburger menu toggle.
- Mirrors the active theme, displaying a lock icon and "Login" label linking directly to the unified login portal (`/login`).
- Redundantly mirrored inside the mobile drawer (`MobileNavbarSidebar.tsx`) as a full-width primary CTA.

### 4.2 Full-Screen Auth Viewport Isolation (`AppShell.tsx`)
Authentication views (`/login`, `/signup`, `/forgot-password`, `/reset-password`) are dedicated, full-screen edge-to-edge experiences:
- The global top navbar, footer, side sticky social bar (`SocialStickyBar`), and floating speed dial (`MainAppFloatingWidget`) are strictly excluded via `isAuth` in `next-client/components/AppShell.tsx`.
- Prevents visual clutter, overlap with form elements, or accidental background clicks during critical sign-in, registration, or password reset operations.

