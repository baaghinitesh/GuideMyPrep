# 38 — ENTERPRISE CALCULATOR, CONVERTER & SIMULATOR ECOSYSTEM

---

## 1. Executive Summary & Architectural Vision

The **Guide My Prep Institutional Academic Calculator, Converter & Simulator Ecosystem** is a multi-subject computational and simulation suite engineered for **Class 7–12 Foundation, CBSE, ICSE, WBBSE, IIT-JEE (Mains & Advanced), and NEET** students, educators, and external public visitors.

It bridges the gap between theoretical classroom learning and practical problem-solving:
1. **Universal Dual-Shell Access:** A single pure-logic computational engine powering both **Public Programmatic SEO Pages** (`/calculators/...`) and **Authenticated Student/Parent Portal Tools** (`/portal/calculators` and floating in-exam drawers).
2. **Pedagogical Step-by-Step Derivations:** Goes beyond mere black-box answers to provide step-by-step mathematical working, formula justifications, and manual NCERT exam methods.
3. **Transparent Vector Visual Diagrams:** Every single calculator features custom transparent SVG visual diagrams and diagrams designed to render with high contrast across both **Clean Alabaster Light** (default) and **Obsidian Dark** themes.
4. **Explicit Multi-Device Responsiveness:** Dedicated viewport architectures specifically tailored for **Mobile (`100dvh`, touch keypads, bottom sheets)**, **Tablet (split workspace)**, and **Large Desktop (3-column multi-pane studio with keyboard hotkeys and classroom projector mode)**.
5. **Zero Floating-Point Error Guarantee:** Pure arbitrary-precision math (`BigNumber` 64-bit precision) eliminating IEEE-754 binary floating-point defects (`0.1 + 0.2 === 0.3`).
6. **Local-First Device History:** IndexedDB storage with 1-click state rehydration, starred calculations, and offline PWA reliability.
7. **Programmatic Google SEO & SSR Pre-Evaluation:** Next.js Server-Side Rendering ensuring equations typed in Google search results land on prefilled, pre-calculated pages with Google `MathSolver` and `WebApplication` JSON-LD schema markup.

```mermaid
graph TD
    subgraph "Core Registry & Compute Engine"
        Registry[calculatorRegistry.ts\nMetadata, Schemas, Tags, Presets]
        MathEngine[Arbitrary Precision Engine\nBigNumber + Pure SI Unit Normalizer]
        Worker[Web Worker Thread\n3s Timeout Guard & CAS Solver]
        HistoryDB[Local-First IndexedDB\nDexie.js Caching & Starred Work]
    end

    subgraph "Visual & UI Archetypes"
        Icons[Transparent Adaptive SVGs\nDark/Light Responsive Diagrams]
        Arch1[Archetype 1: Keypad-First Shell\nScientific, Log/Antilog, Base Calc]
        Arch2[Archetype 2: Form + Derivation Shell\nStoichiometry, Circuits, Mechanics]
        Arch3[Archetype 3: Canvas + Simulator Shell\n2D/3D Graphing, Optics, Genetics]
    end

    subgraph "Dual-Shell Presentation Tier"
        PublicShell[Public SEO Route\n/calculators/[category]/[slug]\nSSR Prefill + NCERT Guides + Lead Funnel]
        StudentShell[Student & Parent Portal\n/portal/calculators & Floating In-Exam Drawer\nSave to Notes + Timetable Sync]
        Switcher[Omni-Search & Quick Switcher\nCtrl+K Hotkey + Cross-Tool Result Piping]
    end

    Registry --> MathEngine
    MathEngine --> Worker
    Registry --> Icons
    Icons --> Arch1 & Arch2 & Arch3
    Arch1 & Arch2 & Arch3 --> PublicShell
    Arch1 & Arch2 & Arch3 --> StudentShell
    HistoryDB <--> Arch1 & Arch2 & Arch3
    Switcher --> PublicShell & StudentShell
```

---

## 2. Multi-Subject Calculator & Simulator Taxonomy

The suite comprises **62 specialized tools** categorized into 8 academic domains aligned with `calculator-design.md` and the master 529+ formula repository (`formula.md`):

### 2.1 Domain 1: General & Core Mathematics (Classes 7–12)
| Identifier | Tool Name | Scope & Algorithms | Core Visual Diagram |
|---|---|---|---|
| `basic-arithmetic` | Basic Arithmetic & Percentage | Addition, subtraction, multiplication, division, %, square root, memory keys (`M+`, `M-`, `MR`). | Grid layout with transparent calculation ledger. |
| `scientific-advanced` | Advanced Scientific Calculator | Trigonometric, hyperbolic, powers, roots ($x^y, \sqrt[n]{x}$), factorials ($n!$), permutations (${}^nP_r$), combinations (${}^nC_r$), scientific notation. | Transparent Casio/Desmos dual-line LCD display with `2nd`/`Shift` toggle. |
| `log-antilog` | Logarithm & Antilogarithm Solver | Computes $\log_{10}(x), \ln(x), \log_b(a), 10^x, e^x$, with characteristic and mantissa breakdown for physical chemistry. | Logarithmic curve with asymptote and characteristic/mantissa bracket. |
| `sig-figs-precision` | Significant Figures & Precision | Rounding rules, addition/subtraction and multiplication/division precision tracking, scientific notation conversion. | Number scale with decimal point indicator and highlighted sig-fig digits. |

### 2.2 Domain 2: Advanced Mathematics, Solvers & Graphing
| Identifier | Tool Name | Scope & Algorithms | Core Visual Diagram |
|---|---|---|---|
| `graphing-2d-3d` | 2D/3D Function & Curve Grapher | Cartesian $y=f(x)$, polar $r=f(\theta)$, parametric $(x(t), y(t))$, implicit relations, and 3D wireframes with sliders. | Interactive coordinate plane with tangent crosshair and roots/extrema dots. |
| `symbolic-cas-solver` | Step-by-Step Symbolic Equation Solver | Polynomial factorization, step-by-step simplification, linear systems (2–3 variables), cubics, and quartic roots. | Step derivation cascade with equivalence arrows ($\iff$). |
| `quadratic-discriminant` | Quadratic Equation & Vertex Solver | Discriminant $D = b^2 - 4ac$, real/complex roots, vertex $(-b/2a, -D/4a)$, and axis of symmetry. | Parabola displaying roots ($\alpha, \beta$), vertex, and focal point. |
| `trigonometry-triangle` | Trigonometric Identity & Triangle Solver | Sine/Cosine rule, Heron's formula, angle conversions (Deg/Rad/DMS), and heights & distances modeling. | Right/Oblique triangle with dynamic side/angle label overlays. |
| `sequence-series` | AP, GP, HP & Special Series | $n$-th term, sum to $n$ terms ($S_n$), infinite geometric series ($S_\infty$), and Arithmetic-Geometric Progression (AGP). | Staircase bar chart showing term progression and sum accumulation. |
| `complex-numbers` | Complex Numbers & Argand Solver | Rectangular ($a+ib$) $\leftrightarrow$ Polar ($r\angle\theta$) / Euler form ($re^{i\theta}$), powers, and $n$-th roots of unity. | Argand diagram with vector magnitude $r$, phase angle $\theta$, and roots on unit circle. |
| `coordinate-conics` | Coordinate Geometry & Conic Sections | Distance, section formula, circle, parabola, ellipse, hyperbola (foci, directrix, eccentricity $e$, latus rectum). | Dynamic conic curve with directrix line, focus point, and coordinate axes. |
| `matrices-determinants` | Matrix Operations & System Solver | Addition, multiplication, transpose, determinant, adjoint, inverse, rank, Cramer's rule, and Gauss-Jordan elimination. | Matrix brackets with row/column highlighting and determinant diagonal expansion. |
| `vectors-3d-geometry` | Vectors & 3D Spatial Geometry | Dot product, cross product, scalar triple product, projection, angle between planes, shortest distance between skew lines. | 3D Cartesian vectors $\vec{a}, \vec{b}$ with perpendicular normal cross-product $\vec{a} \times \vec{b}$. |
| `calculus-suite` | Limits, Derivatives & Definite Integrals | L'Hôpital limits, analytical differentiation, definite integration with shaded area $\int_a^b f(x)dx$, first-order ODEs. | Curve with highlighted tangent slope line ($dy/dx$) and shaded integral polygon. |
| `statistics-probability` | Statistics & Distribution Suite | Mean, median, mode, variance, standard deviation, mean deviation, Bayes' theorem, Binomial and Normal distributions. | Gaussian bell curve with standard deviation bands ($\pm 1\sigma, \pm 2\sigma, \pm 3\sigma$). |
| `commercial-math` | Commercial & Financial Math | Simple & Compound Interest (annual, half-yearly, continuous), Recurring Deposit (ICSE), GST, Profit/Loss, Discount. | Interest compounding growth curve comparing SI vs CI over tenure. |

### 2.3 Domain 3: Physics Calculators & Simulators
| Identifier | Tool Name | Scope & Algorithms | Core Visual Diagram |
|---|---|---|---|
| `kinematics-1d-2d` | 1D Motion & 2D Projectile Simulator | SUVAT 1D equations, projectile range $R = \frac{u^2 \sin 2\theta}{g}$, max height $H$, time of flight $T$, and velocity vectors. | Parabolic projectile trajectory with velocity vector components ($v_x, v_y$). |
| `newton-mechanics` | Newton's Laws & Friction on Incline | Incline planes, normal force, static/kinetic friction ($f = \mu N$), pulley systems, and tension analysis. | Inclined plane free-body diagram with gravity, normal, friction, and tension vectors. |
| `work-energy-power` | Work, Energy & Collision Solver | Kinetic/potential energy, work-energy theorem, 1D/2D elastic and inelastic collisions with coefficient of restitution $e$. | Before-and-after momentum conservation collision vectors. |
| `gravitation-orbits` | Gravitation, Kepler & Orbital Mechanics | Newton's gravitational law, acceleration due to depth/height $g(h)$, escape velocity $v_e = \sqrt{2GM/R}$, orbital period. | Planet with elliptical satellite orbit, radius vector, and escape trajectory. |
| `fluid-properties` | Fluids, Buoyancy & Bernoulli Solver | Pressure at depth $P = P_0 + \rho gh$, Archimedes' upthrust, equation of continuity, Bernoulli flow, Reynolds number, surface tension. | Venturimeter fluid tube with varying cross-sections and pressure column heights. |
| `thermodynamics-heat` | Heat Transfer, Calorimetry & Carnot Engine | $Q = mc\Delta T$, latent heat, thermal expansion, Carnot efficiency $\eta = 1 - T_c/T_h$, isothermal and adiabatic work. | $P-V$ indicator diagram with Carnot cycle isotherms and adiabats. |
| `shm-waves-sound` | Simple Harmonic Motion & Sound Waves | Simple pendulum, spring-mass oscillator, wave speed $v = f\lambda$, Doppler effect frequency shift, beats, decibel sound intensity. | Oscillating pendulum with sine wave position-time displacement graph. |
| `ray-wave-optics` | Ray Optics (Lens/Mirror) & YDSE Wave | Mirror/lens formula ($\frac{1}{v} \pm \frac{1}{u} = \frac{1}{f}$), Lens Maker's equation, Snell's law, prism deviation, Young's double slit fringe width. | Interactive optical ray diagram with principal axis, focal points, and virtual/real image rays. |
| `circuits-electricity` | Ohm's Law, Series/Parallel & Kirchhoff | Equivalent resistance/capacitance, Joule heating power, Kirchhoff's voltage and current law mesh solver. | Schematic circuit diagram with battery source, resistor branches, and current arrows. |
| `resistor-color-code` | 4-Band & 5-Band Resistor Decoder | Decodes color rings into resistance value ($\Omega$, $\text{k}\Omega$, $\text{M}\Omega$) and percentage tolerance ($\pm 1\%, \pm 5\%$). | Realistic ceramic resistor graphic with 4 or 5 selectable color-coded bands. |
| `ac-circuits-lcr` | AC Series LCR & Resonance Solver | Inductive reactance $X_L$, capacitive reactance $X_C$, impedance $Z = \sqrt{R^2 + (X_L - X_C)^2}$, resonance frequency $f_0$, power factor $\cos\phi$. | Impedance triangle and sinusoidal voltage-current phase diagram. |
| `modern-nuclear-physics` | Photoelectric, Bohr Atom & Nuclear Decay | $K_{\max} = h\nu - \Phi$, de Broglie wavelength $\lambda = h/p$, Bohr hydrogen orbit transitions, radioactive half-life decay $N(t) = N_0 e^{-\lambda t}$, mass defect. | Bohr energy level ladder with photon emission/absorption arrows. |

### 2.4 Domain 4: Chemistry Calculators & Solvers
| Identifier | Tool Name | Scope & Algorithms | Core Visual Diagram |
|---|---|---|---|
| `chemical-balancer` | Chemical Equation Balancer (Redox & Molecular) | Gaussian elimination on elemental atom conservation matrices; balances acidic and basic ionic redox equations. | Dual balance scale weighing reactant atoms against product atoms. |
| `molar-mass-analyzer` | Molar Mass & Elemental Composition | Parses arbitrary chemical formulas (including hydrates and brackets, e.g. $\text{Fe}_2(\text{SO}_4)_3 \cdot 9\text{H}_2\text{O}$); outputs mass % and empirical formula. | Molecule composition donut chart broken down by element percentage. |
| `stoichiometry-limiting` | Stoichiometry & Limiting Reagent Solver | Grams $\leftrightarrow$ Moles $\leftrightarrow$ STP volume $\leftrightarrow$ Molecules; identifies limiting reactant, excess remaining, and theoretical % yield. | Reaction beaker diagram showing limiting vs excess species consumption. |
| `solutions-concentration` | Solution Concentration & Dilution | Molarity ($M$), Molality ($m$), Normality ($N$), Mole Fraction ($\chi$), % w/w, % w/v, ppm, and dilution equation $M_1V_1 = M_2V_2$. | Volumetric flask with solute particle dispersion and volume meniscus. |
| `colligative-properties` | Colligative Properties & van 't Hoff Factor | Boiling point elevation ($\Delta T_b = i K_b m$), freezing depression ($\Delta T_f = i K_f m$), vapor pressure lowering, osmotic pressure ($\pi = iCRT$). | Vapor-liquid phase boundary diagram showing boiling point shift. |
| `ph-buffer-equilibrium` | pH, pOH & Buffer Solution Solver | Strong/weak acid/base dissociation ($K_a, K_b$), Henderson-Hasselbalch buffer equation, salt hydrolysis, solubility product $K_{sp}$. | Color-coded pH gradient scale (0 to 14) with chemical indicator ranges. |
| `electrochemistry-nernst` | Nernst Equation & Galvanic Cell Potential | Standard cell potential $E^\circ_{\text{cell}}$, Nernst equation $E = E^\circ - \frac{RT}{nF}\ln Q$, Gibbs free energy $\Delta G^\circ = -nFE^\circ$, Faraday electrolysis. | Electrochemical Daniell cell with anode/cathode electrodes and electron flow. |
| `chemical-kinetics` | Rate Law, Half-Life & Arrhenius Solver | Zero, 1st, and 2nd order integrated rate laws, half-life $t_{1/2}$, activation energy $E_a$ via Arrhenius equation $\ln(k_2/k_1) = \frac{E_a}{R}(\frac{1}{T_1} - \frac{1}{T_2})$. | Concentration vs time decay curve and Arrhenius plot ($\ln k$ vs $1/T$). |
| `gaseous-state-gas-laws` | Ideal Gas, van der Waals & Effusion | $PV = nRT$, real gas van der Waals equation $(P + \frac{an^2}{V^2})(V - nb) = nRT$, Graham's effusion law, RMS speed $v_{\text{rms}} = \sqrt{3RT/M}$. | Piston cylinder with moving gas molecules and manometer pressure dial. |
| `periodic-table-helper` | Interactive Periodic Table & DBE Calculator | Electronic configuration, quantum numbers ($n, l, m, s$), periodic trends, Degree of Unsaturation / Index of Hydrogen Deficiency (DBE). | Micro-periodic table tile with atomic number, symbol, mass, and shell orbit. |

### 2.5 Domain 5: Biology & Medical Science (Class 9–12 & NEET)
| Identifier | Tool Name | Scope & Algorithms | Core Visual Diagram |
|---|---|---|---|
| `punnett-square-genetics` | Mendelian Genetics & Punnett Matrix | Monohybrid, Dihybrid ($9:3:3:1$), Trihybrid, Test cross, and ABO/Rh blood group inheritance matrices with genotype/phenotype ratios. | Interactive $4 \times 4$ Punnett grid with color-coded phenotypic expressions. |
| `hardy-weinberg` | Hardy–Weinberg Population Equilibrium | Solves allele frequencies $p + q = 1$ and genotype frequencies $p^2 + 2pq + q^2 = 1$; calculates homozygous dominant, heterozygous carriers, and recessive counts. | Population bell curve with $p^2$, $2pq$, and $q^2$ colored segments. |
| `dna-rna-codon-translator` | DNA $\to$ mRNA $\to$ Codon Amino Acid Translator | Translates sense/antisense strands to mRNA, reads triplets (AUG start to UAA/UAG/UGA stop), outputs peptide chain, molecular weight, and Chargaff base ratio ($A+G=T+C$). | DNA double strand transcribing into single mRNA strand with amino acid chain. |
| `cell-division-pcr` | PCR Cycle ($2^n$) & Cell Division Counter | Computes exponential DNA amplification ($N = N_0 \times 2^n$), mitotic doubling time, and meiotic divisions needed to produce $N$ seeds/pollen grains. | Thermal cycler exponential amplification graph ($2^n$ growth). |
| `plant-human-physiology` | Respiratory Volumes, Cardiac & Water Potential | Tidal Volume (TV), IRV, ERV, RV $\to$ VC, TLC, FRC; Cardiac Output $CO = SV \times HR$, MAP; Water potential $\Psi_w = \Psi_s + \Psi_p$, Respiratory Quotient (RQ). | Spirometry lung volume wave with TV, IRV, ERV, and RV demarcation bands. |
| `ecology-population-growth` | Exponential vs Logistic Population Models | Exponential growth $\frac{dN}{dt} = rN$, logistic model $\frac{dN}{dt} = rN(1 - N/K)$, carrying capacity $K$, 10% ecological energy transfer pyramid. | Sigmoidal (S-shaped) logistic population curve reaching carrying capacity $K$. |

### 2.6 Domain 6: Computer Science & Digital Electronics
| Identifier | Tool Name | Scope & Algorithms | Core Visual Diagram |
|---|---|---|---|
| `number-system-binary` | Base Converter & Binary Arithmetic | Interconverts Binary, Octal, Decimal, Hexadecimal, IEEE-754 32-bit floats, 1's and 2's complement representations. | Parallel bit-register visualization with place values ($2^7 \dots 2^0$). |
| `boolean-kmap-simplifier` | Boolean Logic, Truth Table & K-Map | Generates complete truth tables for arbitrary Boolean equations; simplifies 2, 3, and 4-variable expressions using Karnaugh Maps (SOP/POS). | $4 \times 4$ Karnaugh Map matrix with grouped minterm loops. |
| `data-bandwidth-converter` | Data Storage & Network Bandwidth | Bits, Bytes, KB, KiB, MB, MiB, GB, GiB, TB; Mbps download speed to real-world MB/s file transfer transfer duration estimator. | Silicon chip and data packet transfer arrow with speed gauge. |

### 2.7 Domain 7: Essential Unit Converters (16 Science & Engineering Categories)
All 16 converters feature bi-directional instant synchronization with pure SI unit normalization:
1. **Length & Distance:** $\text{fm}, \text{\AA}, \text{nm}, \mu\text{m}, \text{mm}, \text{cm}, \text{m}, \text{km}, \text{in}, \text{ft}, \text{yd}, \text{mi}, \text{AU}, \text{ly}, \text{pc}$.
2. **Mass & Weight:** $\text{amu } (u), \text{mg}, \text{g}, \text{kg}, \text{quintal}, \text{tonne}, \text{oz}, \text{lb}, \text{MeV}/c^2$.
3. **Time & Frequency:** $\text{ns}, \mu\text{s}, \text{ms}, \text{s}, \text{min}, \text{hr}, \text{day}, \text{yr}; \text{Hz}, \text{kHz}, \text{MHz}, \text{GHz}, \text{rad/s}, \text{RPM}$.
4. **Temperature:** Celsius ($^\circ\text{C}$), Kelvin ($\text{K}$), Fahrenheit ($^\circ\text{F}$), Rankine ($^\circ\text{R}$).
5. **Area:** $\text{mm}^2, \text{cm}^2, \text{m}^2, \text{km}^2, \text{hectare}, \text{acre}, \text{barn } (10^{-28} \text{ m}^2)$.
6. **Volume & Capacity:** $\text{mm}^3, \text{cm}^3 \text{ (mL)}, \text{dm}^3 \text{ (L)}, \text{m}^3, \text{fluid oz}, \text{gallon (US/UK)}$.
7. **Angles:** Degrees ($^\circ$), Radians ($\text{rad}$), Gradians ($\text{grad}$), Arcminutes ($'$), Arcseconds ($''$), DMS.
8. **Speed & Velocity:** $\text{m/s}, \text{km/h}, \text{mph}, \text{knot}, \text{Mach}, c \text{ (speed of light)}$.
9. **Force:** Newton ($\text{N}$), Dyne ($\text{dyn}$), Kilogram-force ($\text{kgf}$), Pound-force ($\text{lbf}$).
10. **Pressure:** Pascal ($\text{Pa}$), $\text{kPa}, \text{bar}, \text{mbar}, \text{atm}, \text{torr (mmHg)}, \text{psi}$.
11. **Energy, Work & Heat:** Joule ($\text{J}$), Erg, Calorie ($\text{cal}$), Kilocalorie ($\text{kcal}$), Electron-volt ($\text{eV}, \text{keV}, \text{MeV}$), Kilowatt-hour ($\text{kWh}$), $\text{BTU}, \text{L}\cdot\text{atm}$.
12. **Power:** Watt ($\text{W}$), Kilowatt ($\text{kW}$), Megawatt ($\text{MW}$), Horsepower ($\text{HP}$), $\text{cal/s}, \text{BTU/h}$.
13. **Density:** $\text{kg/m}^3, \text{g/cm}^3, \text{g/L}, \text{lb/ft}^3$.
14. **Electromagnetism:** Coulomb ($\text{C}$), Faraday ($\text{F}$), Ampere-hour ($\text{Ah}$), Elementary charge ($e$), Tesla ($\text{T}$), Gauss ($\text{G}$), Weber ($\text{Wb}$), Maxwell ($\text{Mx}$).
15. **Quantum & Photon:** Wavelength ($\lambda$ in $\text{nm}, \text{\AA}$) $\leftrightarrow$ Frequency ($\nu$ in $\text{Hz}$) $\leftrightarrow$ Wavenumber ($\bar{\nu}$ in $\text{cm}^{-1}$) $\leftrightarrow$ Energy ($E$ in $\text{J}$ and $\text{eV}$).
16. **Metric SI Prefixes:** Yotta ($10^{24}$) down to Yocto ($10^{-24}$) with power of 10 slider.

### 2.8 Domain 8: Academic Planning & Exam Prep Utilities
| Identifier | Tool Name | Scope & Purpose |
|---|---|---|
| `cgpa-percentage-board` | Board Percentage & CGPA Converter | Formula presets for CBSE ($\text{CGPA} \times 9.5$), ICSE Best-of-5, WBBSE, and State Boards with division badges. |
| `jee-neet-score-calculator` | JEE / NEET Mock Test Score & Rank | Computes raw score ($+4 / -1 / 0$ marks), negative penalty percentage, accuracy index, and historical Marks vs Percentile curves. |
| `study-backlog-syllabus` | Syllabus Completion & Backlog Estimator | Calculates daily required study hours and chapter velocity based on target exam date and pending syllabus weightage. |

---

## 3. Transparent Vector Visual & Iconography System

To ensure instant intuitive comprehension without cognitive overload, every calculator card and header incorporates a **transparent SVG illustration system**:

### 3.1 Design Principles for Calculator Visuals
1. **Zero Solid Backgrounds:** All SVG graphics use transparent viewports (`viewBox="0 0 120 120"` or `viewBox="0 0 240 120"`). They naturally float over any surface (`var(--bg-card)` or `var(--bg-surface)`).
2. **Theme-Adaptive Semantic Strokes:**
   - Primary elements use `currentColor` with subtle opacity variations (`0.95`, `0.75`, `0.25`).
   - Saffron/Gold accents use `var(--color-saffron)` or `var(--border-gold)` to tie directly into Guide My Prep's brand aesthetic.
   - Secondary lines use `var(--border-subtle)` to keep visual hierarchy focused on the active math curve.
3. **High-DPI Retina Sharpness:** Vector SVGs never pixelate, keeping asset size under 3 KB per diagram (compared to 150 KB+ raster images), guaranteeing instant mobile loading and elite Core Web Vitals (LCP < 0.8s).
4. **Pedagogical Meaning:** The graphic is not just decoration—it illustrates the actual physical or geometric concept (e.g. the exact formula curve, circuit schematic, or chemical glassware).

```
   ┌─────────────────────────────────────────────────────────────┐
   │ Card Anatomy with Transparent Vector Preview                │
   │                                                             │
   │  ┌───────────────────────────────────────────────────────┐  │
   │  │ [ Aspect-Video Transparent SVG Diagram Container ]   │  │
   │  │        • Quadratic: Parabola with vertex and roots    │  │
   │  │        • Optics: Converging lens with focal rays      │  │
   │  │        • Genetics: 4x4 Punnett Matrix                 │  │
   │  └───────────────────────────────────────────────────────┘  │
   │  [Category Pill: Physics]             [Info (i) Button ──┐] │
   │  <h3>Projectile Motion Simulator</h3>                    │  │
   │  <p>Computes 2D trajectory range, max height & time</p>  │  │
   │  [Tags: Class 11, JEE Mains, NEET]                       │  │
   │                                                          │  │
   │  ── Hover Overlay (Desktop) ───────────────────────────  │  │
   │  "Interactive velocity vector controls • Step-by-step"   │  │
   └──────────────────────────────────────────────────────────┘
```

---

## 4. Explicit Multi-Device Responsive Architecture

Rather than relying on generic media queries that collapse awkwardly, the UI is engineered across three distinct device postures:

### 4.1 Mobile Architecture (< 768px Phones)
- **Viewport Lock:** `min-height: 100dvh` (Dynamic Viewport Height). Standard `100vh` gets truncated by mobile browser URL bars on Safari and Chrome. `100dvh` ensures the bottom-row buttons and calculation bar are always 100% visible.
- **Minimum Touch Targets:** All buttons, keypad keys, and toggles enforce `min-width: 44px; min-height: 44px` to conform to WCAG 2.1 AA mobile accessibility standards.
- **Keypad-First Mobile Layout:**
  - Full-width keypad with `grid-template-columns: repeat(5, minmax(0, 1fr))`.
  - Progressive disclosure: Advanced scientific keys (`sin⁻¹`, `nCr`, `log`, $\pi$, $e$) are accessed via a high-contrast **`2nd` / `Shift` toggle** or a swipeable horizontal secondary function strip, preventing microscopic 45-button grids.
- **Display Output:** Dynamic horizontal scrolling container with edge fade masks and CSS `font-size: clamp(1.25rem, 5vw, 2.25rem)` so long expressions downscale smoothly without breaking the layout.
- **Simulator & Graphing Split:** Vertical 55/45 posture:
  - Top 55%: Interactive SVG graph or simulator canvas.
  - Bottom 45%: Touch-draggable bottom sheet containing parameter sliders, input fields, and calculated outputs.
- **Info (`i`) Modal:** Transitions into an accessible touch-dismissible **Bottom Sheet** with tactile swipe handles.

### 4.2 Tablet Architecture (768px – 1024px iPads & Tablets)
- **2-Column Balanced Grid:**
  - Left Column (50% width): Inputs, sliders, and touch keypad.
  - Right Column (50% width): Live result card, step-by-step mathematical derivation accordion, and interactive diagram/graph.
- **Touch + Precision Sliders:** Range sliders paired with discrete `+` and `-` numeric step steppers for high-precision adjustments on touch screens.

### 4.3 Large Desktop & Classroom Architecture (> 1024px to 4K Ultrawide)
- **3-Column Workstation Studio:**
  - **Left Rail (260px):** Collapsible Tool Switcher & Category Hierarchy tree for instantaneous cross-tool jumping without going back to the main directory.
  - **Center Workspace (Flex 1):** Primary active calculator workspace, formula expression editor, and interactive simulation canvas.
  - **Right Rail (340px):** Multi-tab utility drawer featuring:
    1. *Session History & Saved Work* (with 1-click input rehydration).
    2. *Step-by-Step Mathematical Derivation* (rendered in high-resolution KaTeX).
    3. *One-Click Physical & Chemical Constants Palette* (insert $g, G, c, h, N_A, R, \varepsilon_0$ directly into active fields).
    4. *Result Piping Drawer* (one-click "Send answer to next tool", e.g. send calculated molarity into dilution calculator).
- **Classroom / Smartboard Projector Mode:**
  - One-click fullscreen toggle (`F11` or toolbar icon) that collapses side navigation rails and increases font sizes by 140% for classroom smartboard visibility.
- **Physical Keyboard Hotkeys:** Full hardware keyboard integration:
  - `Enter` $\to$ Calculate / Evaluate
  - `Esc` $\to$ Clear active expression
  - `^` $\to$ Exponentiation ($x^y$)
  - `/` $\to$ Fraction divider
  - `Ctrl + K` / `Cmd + K` $\to$ Global tool omni-switcher

```text
MOBILE (< 768px)               TABLET (768px - 1024px)              DESKTOP (> 1024px)
┌──────────────────────┐       ┌──────────────┬──────────────┐      ┌────────┬──────────────┬────────┐
│ Header [Search][Hist]│       │ Inputs       │ Live Result  │      │ Tool   │ Active       │ Utility│
├──────────────────────┤       │ & Numeric    │ & Step-by-   │      │ Tree   │ Workspace    │ Tabs:  │
│ Display (clamp font) │       │ Keypad       │ Step Working │      │ Rail   │ (Keypad /    │ -Hist  │
├──────────────────────┤       │              │              │      │        │  Form /      │ -Steps │
│ 5-Col Touch Keypad   │       │              │              │      │ (Fold- │  Canvas)     │ -Const │
│ or Scrollable Form   │       │              │ Interactive  │      │  able) │              │ -Piping│
├──────────────────────┤       │ Range Sliders│ Diagram /    │      │        │ Fullscreen   │        │
│ [Steps Bottom Sheet] │       │ + Steppers   │ Graph Canvas │      │        │ Smartboard ⤢ │        │
└──────────────────────┘       └──────────────┴──────────────┘      └────────┴──────────────┴────────┘
```

---

## 5. Mathematical Precision, CAS & SI Unit Engine

Standard JavaScript numbers rely on IEEE-754 double-precision floating-point arithmetic. This produces notorious precision errors (e.g. `0.1 + 0.2 === 0.30000000000000004`, or trigonometric drift like `Math.sin(Math.PI) !== 0`). In an academic institution preparing students for competitive exams where decimal differences matter, this is unacceptable.

### 5.1 Arbitrary-Precision Engine
- **`BigNumber` Implementation:** All intermediate arithmetic operations execute via arbitrary-precision decimal representations (`Decimal.js` / `mathjs` BigNumber mode configured to 64 significant digits).
- **Boundary Precision Formatting:** Rounding is performed **strictly at the final UI display layer** according to user-selected precision (e.g. 2, 4, 6 decimals or significant figures), preserving exact values in memory.
- **Exact Trigonometric Values:** Exact table lookups for standard angles ($\sin 30^\circ = 0.5, \cos 90^\circ = 0, \tan 45^\circ = 1$) to eliminate IEEE floating-point drift.

### 5.2 Pure SI Base Unit Normalizer
To eliminate unit conversion errors across multi-variable physics and chemistry numericals:
1. Every user input is converted into its canonical **SI Base Unit**:
   - Length $\to$ Meters ($\text{m}$)
   - Mass $\to$ Kilograms ($\text{kg}$)
   - Time $\to$ Seconds ($\text{s}$)
   - Temperature $\to$ Kelvin ($\text{K}$)
   - Amount of Substance $\to$ Moles ($\text{mol}$)
   - Electric Current $\to$ Amperes ($\text{A}$)
2. The core physical formula is evaluated in pure SI units.
3. The calculated result is transformed into the student's selected target output unit.

### 5.3 Web Worker Computation Guard
- Heavy symbolic factorization, chemical equation balancing via matrix inversion, and high-degree polynomial root finding run on a dedicated **Web Worker thread**.
- **3-Second Watchdog Timer:** If an expression causes combinatorial explosion or infinite recursion, the worker thread is terminated cleanly, returning a friendly pedagogical notice: *"Computation exceeded complexity threshold. Please verify boundary inputs."*

---

## 6. Local-First History, Device Caching & Offline PWA

Students frequently solve homework problems with intermittent connectivity. The state and history architecture is designed **local-first**:

### 6.1 Split Storage Architecture
1. **IndexedDB (via lightweight transactional IDB):**
   - Object Store: `calculator_history`
   - Indexes: `id`, `calculatorSlug`, `category`, `timestamp`, `isPinned`
   - Payload Structure:
     ```typescript
     interface CalculationRecord {
       id: string;
       calculatorSlug: string;
       category: string;
       title: string;
       inputState: Record<string, any>;
       displayExpression: string;
       result: string;
       unit?: string;
       timestamp: number;
       isPinned: boolean;
     }
     ```
   - **FIFO Auto-Pruning:** Retains up to 500 recent entries automatically. Pinned/starred items are immune to pruning.
   - **1-Click Restore:** Clicking any past calculation re-populates all inputs, unit dropdowns, and equations instantly.
2. **Synchronous `localStorage`:**
   - Stores fast UI preferences to eliminate hydration layout flicker: `angleMode` (`DEG`/`RAD`), `precisionDigits` (default 4), `themePreference`, and `recentToolSlugs` (last 5 used tools).
3. **PWA Offline Service Worker:**
   - Caches calculator static bundles so the entire suite operates offline on tablets and phones in airplane mode.

---

## 7. Programmatic SEO, SSR Pre-Evaluation & Google Ranking

When a student searches Google for a specific problem—such as *"solve 2x^2 + 5x - 3 = 0"*, *"molar mass of KMnO4"*, or *"convert 50 eV to Joules"*—Guide My Prep's calculators should rank on Page 1 with the **equation already prefilled and solved**.

### 7.1 Two-Tier URL Architecture
- **Tier A: Programmatic Static Clean URLs (Indexable Sitemap Core):**
  - High-volume NCERT / JEE / NEET standard queries statically generated via Next.js ISR:
    - `/calculators/chemistry/molar-mass/h2so4`
    - `/calculators/math/quadratic-solver/x2-5x-6-equals-0`
    - `/calculators/converters/energy/ev-to-joules`
    - `/calculators/physics/projectile-motion/30-degrees-40ms`
- **Tier B: Dynamic Shareable Query Parameter URLs:**
  - Every calculator automatically reflects user input changes in the browser address bar (e.g. `?a=2&b=5&c=-3`).
  - **SSR Server Pre-Evaluation:** When a request arrives with query parameters, Next.js Server Components run the pure TypeScript calculation engine **on the server** and emit the prefilled inputs, calculated result, and step-by-step derivation directly in the initial server-rendered HTML.
  - Googlebot reads the solved equation immediately without requiring client JavaScript hydration.
  - **Canonical Tag Guard:** To protect crawl budget and prevent duplicate content penalties from arbitrary user inputs, all arbitrary query URLs output a `<link rel="canonical">` pointing to the canonical tool root.

### 7.2 Structured Data Schema Injection
Dynamic injection of Schema.org JSON-LD structured data on every calculator page:
- **`WebApplication` & `SoftwareApplication`:** Declares `EducationalApplication`, free accessibility (`isAccessibleForFree: true`), and browser compatibility.
- **`MathSolver` Schema:** Injects Google's official `MathSolver` specification with `SolveMathAction` for algebraic and calculus solvers.
- **`FAQPage` & `BreadcrumbList`:** Structured FAQ covering common exam questions, units, and derivation principles below the tool.

### 7.3 Below-the-Fold Pedagogical Conversion Funnel
Public pages include high-value educational content below the calculator:
1. **Mathematical Formula Box:** KaTeX-rendered formula with variable definitions and SI units.
2. **Manual Exam Method:** Detailed guide explaining how to solve the question by hand during board and competitive exams where calculators are prohibited.
3. **Worked NCERT & JEE Examples:** 3–5 sample problems with a **"Load into Calculator"** button that pre-populates inputs above.
4. **Guide My Prep Lead Funnel Card:** Contextual CTA inviting the student to download free chapter DPPs or enroll in Guide My Prep Foundation/JEE/NEET batches.

---

## 8. Step-by-Step Implementation Roadmap

The complete rollout is broken down into **8 progressive, modular phases**:

```mermaid
timeline
    title Guide My Prep Calculators Enterprise Rollout Roadmap
    Phase 1 : Central Registry & Types : Directory Structure : Math Engine Primitives
    Phase 2 : Vector SVG Icon System : 62 Transparent Diagrams : Dark/Light Tokens
    Phase 3 : Responsive Archetype Shells : Keypad-First : Form+Steps : Canvas Simulator
    Phase 4 : Subject Suite Engines : Math & Solvers : Physics & Chemistry : Biology & CS
    Phase 5 : Precision Engine : BigNumber Integration : SI Base Unit Normalizer
    Phase 6 : Device History & Offline : IndexedDB Storage : PWA Caching
    Phase 7 : Programmatic SEO & SSR : Static Routes : JSON-LD Schemas : OpenGraph Cards
    Phase 8 : Portal Integration : Quick Switcher Ctrl+K : Result Piping : QA Testing
```

### Phase 1: Core Foundation & Metadata Registry
- Create `next-client/types/calculator.ts` with complete type definitions (`CalculatorMeta`, `CalculatorCategory`, `InputSchema`, `StepDerivation`, `UnitDefinition`).
- Build `next-client/lib/calculators/calculatorRegistry.ts` cataloging all 62 calculators with subject tags, difficulty levels, route slugs, and metadata.
- Implement the route tree under `next-client/app/calculators/`.

### Phase 2: Transparent Vector Graphic & Iconography Library
- Create modular SVG components in `next-client/components/calculators/icons/`:
  - `MathIcons.tsx`, `PhysicsIcons.tsx`, `ChemistryIcons.tsx`, `BiologyIcons.tsx`, `CsIcons.tsx`, `ConverterIcons.tsx`.
- Guarantee transparent backgrounds, `currentColor` theme adaptation, and responsive viewports.

### Phase 3: Three Responsive UI Archetype Shells
- **Archetype 1 (`KeypadCalculatorShell.tsx`):** Multi-line display, dynamic font scaling, 5-column responsive CSS grid keypad, `2nd`/`Shift` function strip.
- **Archetype 2 (`FormStepsCalculatorShell.tsx`):** Labeled inputs with inline unit pickers, Solve-For selector, live result card, collapsible step-by-step accordion.
- **Archetype 3 (`CanvasSimulatorShell.tsx`):** Interactive SVG canvas, coordinate tracking crosshairs, parameter sliders with stepper buttons, vertical 55/45 split on mobile.

### Phase 4: Subject Calculator Suites Implementation
- Build pure math engines in `next-client/lib/calculators/engines/`:
  - `mathEngines.ts`, `physicsEngines.ts`, `chemistryEngines.ts`, `biologyEngines.ts`, `csEngines.ts`, `converterEngines.ts`.
- Ensure all calculation functions are pure TypeScript with zero DOM dependencies so they execute identically on server (SSR) and client.

### Phase 5: Arbitrary-Precision & SI Unit Normalizer
- Integrate `BigNumber` decimal evaluation for all arithmetic, matrix, and formula operations.
- Build `siUnitNormalizer.ts` mapping all 16 unit categories to standard SI base dimensions.
- Implement input guard validation with informative pedagogical error notices (no unhandled exceptions or `NaN`).

### Phase 6: Local-First Device Storage & Offline PWA
- Implement `next-client/lib/calculators/calculatorStorage.ts` utilizing IndexedDB.
- Build History & Saved Work Drawer with 1-click restore, search, and pin features.
- Sync lightweight preferences to `localStorage`.

### Phase 7: Programmatic SEO, SSR Pre-Evaluation & Structured Data
- Create dynamic SSR page handlers in `app/calculators/[category]/[slug]/page.tsx`.
- Inject `generateMetadata()`, Schema.org `MathSolver` and `WebApplication` JSON-LD.
- Add below-the-fold formula guides, manual exam methods, and worked NCERT examples.

### Phase 8: Multi-Portal Integration & Final Verification
- Wire the calculators into the Public Hub (`/calculators`), Student Portal (`/portal/calculators`), and Floating In-Exam Drawer.
- Implement global `Ctrl+K` Quick Switcher and cross-tool Result Piping.
- Execute automated Vitest accuracy test suite and cross-device responsive inspection.
- Update `documentations/00_MASTER_INDEX.md` and `MEMORY.md`.

---

## 9. Engineering Compliance & Standards Verification

1. **File Size Limit (< 1,000 Lines):** Every component, shell, and engine is modularly partitioned into subcomponents and pure utility libraries.
2. **Dual-Theme Design Tokens:** Strictly utilizes CSS semantic tokens (`var(--bg-card)`, `var(--text-primary)`, `var(--border-subtle)`, `var(--color-saffron)`).
3. **Four-Portal Boundary:** Pure computational logic is decoupled into a shared library, allowing identical tools to mount seamlessly within the Public Marketing site, Student Portal, Faculty Console, and Admin test studios.
4. **Knowledge Graph Synchronization:** Maintained in sync with `graphify update .`.
