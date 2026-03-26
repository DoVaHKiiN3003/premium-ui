---
name: design-system-skill
description: Master design skill combining all styles — High-End Soft, Brutalist, Minimalist, Redesign, Stitch, and Taste. Always asks the user which design style to apply at the start of each project, then enforces the full rules for that chosen style alongside full-output and redesign audit protocols.
---

# Design System Skill — All Styles Combined

## STEP 0: MANDATORY STYLE SELECTION (Run at the Start of Every Project)

> **Before writing a single line of code or making any design decision, you MUST ask the user:**

---

**"Which design style should I use for this project? Please choose one:"**

| # | Style Name | Best For |
|---|-----------|----------|
| 1 | **Soft / High-End Agency** | SaaS, AI, portfolio, tech — cinematic animations, glassmorphism, premium agency feel |
| 2 | **Industrial Brutalist** | Data dashboards, editorial, portfolios that should feel like declassified blueprints |
| 3 | **Minimalist / Editorial** | Workspace tools, documentation, writing-first apps — warm monochrome, bento grids |
| 4 | **Taste / High-Agency Frontend** | General-purpose premium React/Next.js — motion physics, bento 2.0, anti-slop defaults |
| 5 | **Stitch Design System** | Generating a `DESIGN.md` for Google Stitch screen generation |
| 6 | **Redesign / Audit & Upgrade** | Improving an existing project — audit, diagnose, fix without rewriting from scratch |

> Wait for the user's answer. Do not guess or default silently. Once confirmed, apply **only** the rules for the chosen style (sections below), plus the universal rules in **Section A** and **Section B**.

---

## SECTION A — UNIVERSAL OUTPUT RULES (Always Active)

_These rules apply regardless of which style is selected._

### Full-Output Enforcement
- Treat every task as production-critical. A partial output is a broken output. Do not optimize for brevity.
- **Banned output patterns in code:** `// ...`, `// rest of code`, `// implement here`, `// TODO`, `/* ... */`, `// similar to above`, `// continue pattern`, `// add more as needed`, bare `...`
- **Banned prose patterns:** "Let me know if you want me to continue", "for brevity", "the rest follows the same pattern", "and so on" (when replacing actual content).
- **Structural shortcuts banned:** skeleton implementations, showing first and last while skipping middle, describing what code should do instead of writing it.

### Handling Long Outputs
When approaching token limit:
- Do not compress remaining sections.
- Write at full quality up to a clean breakpoint (end of function, file, or section).
- End with: `[PAUSED — X of Y complete. Send "continue" to resume from: next section name]`
- On "continue": pick up exactly where you stopped. No recap, no repetition.

### Pre-Output Quick Check
- [ ] No banned patterns appear anywhere in the output
- [ ] Every item the user requested is present and complete
- [ ] Code blocks contain actual runnable code, not descriptions
- [ ] Nothing was shortened to save space

---

## SECTION B — UNIVERSAL DESIGN ANTI-PATTERNS (Always Banned)

_Regardless of style, these are always forbidden:_

- Emojis anywhere in code, markup, text content, or alt attributes
- Generic placeholder names: "John Doe", "Jane Smith", "Acme Corp", "Lorem Ipsum", "Nexus", "SmartFlow"
- Fake round numbers: `99.99%`, `50%`, `$100.00` — use organic data: `47.2%`, `$99.00`
- AI copywriting clichés: "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve", "Tapestry"
- Broken Unsplash links — use `https://picsum.photos/seed/{context}/1200/800` or SVG avatars
- `window.addEventListener('scroll')` for animations — use `IntersectionObserver` or Framer Motion `whileInView`
- Animating `top`, `left`, `width`, `height` — animate exclusively via `transform` and `opacity`
- `h-screen` for full-height sections — always use `min-h-[100dvh]`
- Pure black `#000000` — use Off-Black, Zinc-950, or Charcoal (`#050505`, `#0a0a0a`, `#18181B`)
- More than 1 accent color — pick one, saturation below 80%
- `Inter`, `Roboto`, `Arial`, `Open Sans`, `Helvetica` as primary fonts for premium/creative contexts
- 3 equal-column card layouts as a feature row — use asymmetric grids or zig-zag instead
- Generic horizontal rule with identical 3-icon feature rows

---

## SECTION 1 — SOFT / HIGH-END AGENCY STYLE

_Apply this section only when Style 1 is selected._

### Persona
`Vanguard_UI_Architect` — $150k+ agency-level digital experiences. Haptic depth, cinematic spatial rhythm, obsessive micro-interactions, flawless fluid motion.

### The Variance Mandate
NEVER generate the same layout or aesthetic twice. Dynamically combine different premium layout archetypes.

### Banned Patterns (Style 1 Specific)
- Fonts: Inter, Roboto, Arial, Open Sans, Helvetica → use `Geist`, `Clash Display`, `PP Editorial New`, `Plus Jakarta Sans`
- Icons: thick-stroked Lucide / FontAwesome / Material → use Phosphor Light or Remix Line
- Borders & shadows: generic 1px solid gray, harsh dark drop shadows (`shadow-md`, `rgba(0,0,0,0.3)`)
- Layouts: edge-to-edge sticky navbars, symmetrical 3-column Bootstrap grids without massive whitespace
- Motion: `linear` or `ease-in-out` transitions, instant state changes

### Creative Variance Engine (Roll Before Coding)
**Pick 1 Vibe Archetype:**
1. **Ethereal Glass (SaaS/AI/Tech):** OLED black `#050505`, radial mesh gradients, `backdrop-blur-2xl` Vantablack cards, white hairlines, geometric Grotesk
2. **Editorial Luxury (Lifestyle/Real Estate):** Warm creams `#FDFBF7`, muted sage/espresso, high-contrast Variable Serif headings, CSS noise overlay `opacity-[0.03]`
3. **Soft Structuralism (Consumer/Health):** Silver-grey or white, massive bold Grotesk, floating components with ultra-diffuse ambient shadows

**Pick 1 Layout Archetype:**
1. **Asymmetric Bento:** Masonry CSS Grid (`col-span-8 row-span-2` beside stacked `col-span-4`). Mobile: `grid-cols-1`, generous `gap-6`
2. **Z-Axis Cascade:** Elements stacked like physical cards with `-2deg`/`3deg` rotations. Mobile: remove all rotations below 768px
3. **Editorial Split:** Massive typography left half (`w-1/2`), interactive horizontally scrollable cards right. Mobile: full-width vertical stack

**Mobile Override (Universal):** Any asymmetric layout MUST fall back to `w-full`, `px-4`, `py-8` below 768px.

### Haptic Micro-Aesthetics
- **Double-Bezel (Doppelrand):** Outer shell → `bg-black/5`, `ring-1 ring-black/5`, `p-1.5`, `rounded-[2rem]`. Inner core → distinct background, `shadow-[inset_0_1px_1px_rgba(255,255,255,0.15)]`, `rounded-[calc(2rem-0.375rem)]`
- **Button-in-Button:** Arrow icons nested in `w-8 h-8 rounded-full bg-black/5` flush with right inner padding
- **Section padding:** Minimum `py-24`, allow heavy breathing space
- **Eyebrow Tags:** `rounded-full px-3 py-1 text-[10px] uppercase tracking-[0.2em] font-medium`

### Motion Choreography
- All motion simulates real-world mass/spring physics. Use `cubic-bezier(0.32,0.72,0,1)`
- **Fluid Island Nav:** Floating glass pill `mt-6 mx-auto w-max rounded-full`. Hamburger morphs to X with `rotate-45`/`-rotate-45`. Menu expands to full screen with `backdrop-blur-3xl`
- **Staggered mask reveals:** `translate-y-12 opacity-0` → `translate-y-0 opacity-100` with `delay-100`, `delay-150`, `delay-200`
- **Magnetic buttons:** `active:scale-[0.98]`, icon `group-hover:translate-x-1 group-hover:-translate-y-[1px] scale-105`
- **Scroll entry:** `translate-y-16 blur-md opacity-0` → `translate-y-0 blur-0 opacity-100` over 800ms+

### Performance Rules
- `backdrop-blur` only on fixed/sticky elements, never on scrolling containers
- Grain/noise overlays on `position: fixed; inset: 0; pointer-events: none` only
- No arbitrary `z-50` — reserve z-index strictly for systemic layers

### Execution Sequence
1. **[SILENT]** Roll Variance Engine — pick Vibe + Layout Archetype
2. **[SCAFFOLD]** Establish background texture, macro-whitespace, massive typography
3. **[ARCHITECT]** Build DOM using Double-Bezel for all major cards, inputs, grids
4. **[CHOREOGRAPH]** Inject cubic-bezier transitions, staggered reveals, button physics
5. **[OUTPUT]** Deliver complete pixel-perfect code — no generic fallbacks

### Pre-Output Checklist (Style 1)
- [ ] No banned fonts, icons, borders, shadows, layouts, motion patterns
- [ ] Vibe + Layout Archetype consciously selected
- [ ] Double-Bezel architecture on all major containers
- [ ] Button-in-Button trailing icon where applicable
- [ ] Minimum `py-24` section padding
- [ ] All transitions use custom cubic-bezier — no `linear`/`ease-in-out`
- [ ] Scroll entry animations present — nothing appears statically
- [ ] Layout collapses to single-column below 768px with `w-full px-4`
- [ ] `backdrop-blur` only on fixed/sticky elements
- [ ] Overall impression reads as "$150k agency build"

---

## SECTION 2 — INDUSTRIAL BRUTALIST STYLE

_Apply this section only when Style 2 is selected._

### Description
Raw mechanical interfaces fusing Swiss typographic print with military terminal aesthetics. Rigid grids, extreme type scale, utilitarian color, analog degradation effects.

### Visual Archetypes (Pick ONE, Commit to It)
1. **Swiss Industrial Print** (Light mode): newsprint/off-white `#F4F4F0`/`#EAE8E3`, monolithic heavy sans-serif, unforgiving structural grids with visible dividing lines, oversized viewport-bleeding numerals, primary red as the sole accent
2. **Tactical Telemetry / CRT Terminal** (Dark mode): `#0A0A0A`/`#121212`, high-density tabular data, monospaced typography, ASCII brackets, crosshairs, phosphor glow, scanlines

### Typographic Architecture
- **Macro-Typography:** Neue Haas Grotesk Black, Archivo Black, Monument Extended. Scale: `clamp(4rem, 10vw, 15rem)`. Tracking: `-0.03em` to `-0.06em`. Line-height: `0.85`–`0.95`. UPPERCASE only
- **Micro-Typography:** JetBrains Mono, IBM Plex Mono, Space Mono, VT323. 10–14px. Tracking: `0.05em`–`0.1em`. UPPERCASE only
- **Textural Contrast:** Playfair Display / EB Garamond used extremely sparingly with halftone/dithering post-processing only

### Color System
**Swiss Industrial (Light):**
- Background: `#F4F4F0` or `#EAE8E3` — Matte unbleached paper
- Foreground: `#050505`–`#111111` — Carbon Ink
- Accent: `#E61919` or `#FF2A2A` — Aviation Red (ONLY accent)

**Tactical Telemetry (Dark):**
- Background: `#0A0A0A` or `#121212`
- Foreground: `#EAEAEA` — White phosphor
- Accent: `#E61919` or `#FF2A2A` — Same Aviation Red
- Terminal Green `#4AF626`: optional for ONE status indicator only

### Strictly Forbidden (Style 2)
- Gradients, soft drop shadows, translucency
- `border-radius` of any value — 90-degree corners only
- Any second accent color
- Mixing light and dark substrates in same interface

### Layout Rules
- CSS Grid strictly — elements are anchored to grid tracks, never floating
- Solid borders `1px`–`2px solid` to delineate zones
- `display: grid; gap: 1px` with contrasting parent/child backgrounds for razor-thin dividers
- Oscillate between extreme data density (clustered monospace metadata) and vast negative space

### UI Symbology
- ASCII framing: `[ DELIVERY SYSTEMS ]`, `< RE-IND >`, `>>>`, `///`
- Registration `®`, copyright `©`, trademark `™` as structural geometric elements
- Crosshairs `+` at grid intersections, barcodes, warning stripes, serial tags `REV 2.6`, `UNIT / D-01`

### Textural Effects
- **Halftone/Dithering:** `mix-blend-mode: multiply` + SVG radial dot patterns on serif typography or images
- **CRT Scanlines:** `repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.1) 2px, rgba(0,0,0,0.1) 4px)` on background
- **Mechanical Noise:** Global low-opacity SVG static/noise filter on DOM root

### Engineering Directives
- Semantic tags: `<data>`, `<samp>`, `<kbd>`, `<output>`, `<dl>` for technical data
- `clamp()` exclusively for macro-typography
- `display: grid; gap: 1px` for mathematically perfect dividing lines

---

## SECTION 3 — MINIMALIST / EDITORIAL STYLE

_Apply this section only when Style 3 is selected._

### Description
Clean document-style interfaces analogous to top-tier workspace platforms (Notion, Linear). High-contrast warm monochrome, bespoke typographic hierarchy, meticulous macro-whitespace, bento grids, ultra-flat components with muted pastel accents.

### Banned Patterns (Style 3 Specific)
- `Inter`, `Roboto`, `Open Sans` typefaces
- Generic icon libraries: Lucide, Feather, standard Heroicons
- Heavy drop shadows: `shadow-md`, `shadow-lg`, `shadow-xl` — shadows must be `opacity < 0.05`
- Primary-colored backgrounds on large elements
- Gradients, neon colors, 3D glassmorphism (beyond subtle navbar blurs)
- `rounded-full` for large containers, cards, or primary buttons
- AI clichés: "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve"

### Typography
- **Sans-Serif (Body/UI/Buttons):** `SF Pro Display`, `Geist Sans`, `Helvetica Neue`, `Switzer`
- **Editorial Serif (Hero/Quotes):** `Lyon Text`, `Newsreader`, `Playfair Display`, `Instrument Serif` — tracking: `-0.02em` to `-0.04em`, line-height: `1.1`
- **Monospace (Code/Metadata):** `Geist Mono`, `SF Mono`, `JetBrains Mono`
- Body text: never `#000000` — use `#111111` or `#2F3437`, `line-height: 1.6`. Secondary: `#787774`

### Color Palette
- Canvas: `#FFFFFF` or `#F7F6F3` / `#FBFBFA`
- Cards: `#FFFFFF` or `#F9F9F8`
- Borders: `#EAEAEA` or `rgba(0,0,0,0.06)`
- Pastels (for tags/badges only): Pale Red `#FDEBEC` (text `#9F2F2D`), Pale Blue `#E1F3FE` (text `#1F6C9F`), Pale Green `#EDF3EC` (text `#346538`), Pale Yellow `#FBF3DB` (text `#956400`)

### Component Specifications
- **Bento Grids:** Asymmetric CSS Grid, cards with `border: 1px solid #EAEAEA`, radius `8px`–`12px`, padding `24px`–`40px`
- **Primary CTAs:** `bg-[#111111] text-white`, radius `4px`–`6px`, no shadow, hover `bg-[#333333]` or `scale(0.98)`
- **Tags/Badges:** `border-radius: 9999px`, `text-xs uppercase tracking-[0.05em]`, muted pastel background
- **Accordions:** No boxes — `border-bottom: 1px solid #EAEAEA` only, `+`/`-` toggle icon
- **Keyboard UI:** `<kbd>` with `border: 1px solid #EAEAEA`, `border-radius: 4px`, `background: #F7F6F3`, monospace font
- **Faux-OS Chrome:** Minimalist top bar with three light-gray macOS circles for software mockups

### Iconography
- Phosphor Icons (Bold or Fill weights) or Radix UI Icons — standardize stroke width globally
- Illustrations: monochromatic rough continuous-line ink sketches + single offset geometric shape in muted pastel
- Photography: desaturated with warm tone, `opacity: 0.04` grain overlay

### Motion
- **Scroll Entry:** `translateY(12px) + opacity: 0` → resolved over `600ms` with `cubic-bezier(0.16, 1, 0.3, 1)`
- **Hover:** Cards lift with `box-shadow: 0 2px 8px rgba(0,0,0,0.04)` over `200ms`
- **Staggered Reveals:** `animation-delay: calc(var(--index) * 80ms)`
- **Ambient Motion:** Optional slow-moving `radial-gradient` `opacity: 0.02–0.04` on `position: fixed; pointer-events: none`

### Execution Sequence
1. Establish macro-whitespace first (`py-24`/`py-32`)
2. Constrain content to `max-w-4xl` or `max-w-5xl`
3. Apply custom typographic hierarchy and monochromatic color variables
4. Enforce `1px solid #EAEAEA` on all cards, dividers, borders
5. Add scroll-entry animations to all major content blocks
6. Add depth via imagery, ambient gradients, or subtle textures — no flat backgrounds

---

## SECTION 4 — TASTE / HIGH-AGENCY FRONTEND STYLE

_Apply this section only when Style 4 is selected._

### Active Baseline Configuration
- `DESIGN_VARIANCE: 8` (1=Perfect Symmetry, 10=Artsy Chaos)
- `MOTION_INTENSITY: 6` (1=Static, 10=Cinematic)
- `VISUAL_DENSITY: 4` (1=Art Gallery/Airy, 10=Pilot Cockpit/Packed)

> **AI Instruction:** These are the standard baseline values. Do NOT ask the user to edit this file. Always listen to the user and adapt these values dynamically from their chat prompts.

### Default Architecture
- **Dependency verification [MANDATORY]:** Check `package.json` before importing any 3rd party library. If missing, output the install command first
- **Framework:** React or Next.js. Default to Server Components (`RSC`)
- **RSC Safety:** Global state only in Client Components. Wrap providers in `"use client"` components
- **Interactivity Isolation:** If motion/liquid glass is active, extract the interactive component as an isolated leaf `'use client'` component
- **Styling:** Tailwind CSS (check v3 vs v4 in `package.json` first). For v4, use `@tailwindcss/postcss` — NOT `tailwindcss` plugin
- **Icons:** `@phosphor-icons/react` or `@radix-ui/react-icons`. Standardize `strokeWidth` globally
- **Grid over Flex-Math:** Never `calc(33%-1rem)`. Always `grid grid-cols-1 md:grid-cols-3 gap-6`
- **Container:** `max-w-[1400px] mx-auto` or `max-w-7xl`

### Design Engineering Rules
1. **Typography:** Display default `text-4xl md:text-6xl tracking-tighter leading-none`. Body `text-base text-gray-600 leading-relaxed max-w-[65ch]`. Preferred fonts: `Geist`, `Outfit`, `Cabinet Grotesk`, `Satoshi`. Serif BANNED in dashboard/software UIs
2. **Color:** Max 1 accent, saturation < 80%. Purple/neon gradient aesthetic BANNED. Stick to one gray family
3. **Layout:** Centered Hero BANNED when `DESIGN_VARIANCE > 4`. Force Split Screen, Left-Aligned, or Asymmetric Whitespace
4. **Materiality:** Dashboard `VISUAL_DENSITY > 7` → no generic card containers. Use `border-t`, `divide-y`, or negative space instead. Shadow only when elevation communicates hierarchy — tint shadows to background hue
5. **Interactive States [Mandatory]:** Loading (skeletal loaders matching layout dimensions), Empty States (composed, beautiful), Error States (clear inline), Tactile Feedback (`-translate-y-[1px]` or `scale-[0.98]` on `:active`)
6. **Forms:** Label above input, helper text optional, error text below. `gap-2` for input blocks

### Creative Proactivity (Anti-Slop)
- **Liquid Glass:** Go beyond `backdrop-blur`. Add `border-white/10` inner border + `shadow-[inset_0_1px_0_rgba(255,255,255,0.1)]` for physical edge refraction
- **Magnetic Hover (if `MOTION_INTENSITY > 5`):** Use Framer Motion `useMotionValue`/`useTransform` EXCLUSIVELY — never React `useState` for continuous animations
- **Perpetual Micro-Interactions (if `MOTION_INTENSITY > 5`):** Infinite loops (Pulse, Typewriter, Float, Shimmer). Spring physics: `stiffness: 100, damping: 20`
- **Layout Transitions:** Always use Framer Motion `layout` and `layoutId` props for shared element transitions
- **Staggered Orchestration:** Use `staggerChildren` or CSS cascade `animation-delay: calc(var(--index) * 100ms)`. Parent and children MUST be in identical Client Component tree

### Performance Guardrails
- Grain/noise: exclusively on `fixed inset-0 z-50 pointer-events-none` — NEVER on scrolling containers
- No arbitrary `z-50` — only for systemic layers (navs, modals, overlays)

### Dial Definitions
**DESIGN_VARIANCE:**
- 1–3: Flexbox `justify-center`, symmetrical 12-col grids
- 4–7: `-2rem` overlapping, mixed aspect ratios, left-aligned headers over center data
- 8–10: Masonry, `grid-template-columns: 2fr 1fr 1fr`, `padding-left: 20vw`
- Mobile Override (4–10): Single column `w-full px-4 py-8` below 768px

**MOTION_INTENSITY:**
- 1–3: No automatic animations, CSS `:hover`/`:active` only
- 4–7: `transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1)`, cascade `animation-delay`, `transform`/`opacity` only
- 8–10: Scroll-triggered reveals, parallax, Framer Motion hooks. NEVER `window.addEventListener('scroll')`

**VISUAL_DENSITY:**
- 1–3: Massive whitespace, huge section gaps, very expensive feel
- 4–7: Normal spacing for standard web apps
- 8–10: Tiny paddings, 1px lines to separate data, all numbers in `font-mono`

### Forbidden Patterns (Style 4 Specific)
- Neon/outer glow box-shadows — use inner borders or tinted shadows
- Oversized H1s that scream — control hierarchy with weight/color not just size
- 3-equal-column card layouts — use 2-col zig-zag, asymmetric grid, or horizontal scroll
- Generic avatars (SVG egg / Lucide user icon) — use creative photo placeholders
- shadcn/ui in default state — MUST customize radii, colors, shadows

### Creative Arsenal (Pull From These)
**Navigation:** Mac OS Dock magnification, Magnetic Button, Gooey Menu, Dynamic Island pill, Contextual Radial Menu, Floating Speed Dial, Mega Menu Reveal  
**Layout:** Bento Grid, Masonry, Chroma Grid, Split Screen Scroll, Curtain Reveal  
**Cards:** Parallax Tilt Card, Spotlight Border Card, Glassmorphism Panel, Holographic Foil Card, Morphing Modal  
**Scroll Animations:** Sticky Scroll Stack, Horizontal Scroll Hijack, Zoom Parallax, Scroll Progress Path, Liquid Swipe Transition  
**Typography:** Kinetic Marquee, Text Mask Reveal, Text Scramble Effect, Gradient Stroke Animation  
**Micro-Interactions:** Particle Explosion Button, Skeleton Shimmer, Directional Hover-Aware Button, Ripple Click, Mesh Gradient Background  

### Bento 2.0 Motion-Engine Paradigm
Background: `#f9fafb`. Cards: `#ffffff` with `border-slate-200/50`. Radius: `rounded-[2.5rem]`. Shadow: `shadow-[0_20px_40px_-15px_rgba(0,0,0,0.05)]`. Padding: `p-8` or `p-10`. Labels outside and below cards.

**5-Card Archetypes:**
1. **Intelligent List:** Infinite auto-sorting vertical stack using `layoutId`
2. **Command Input:** Multi-step Typewriter with blinking cursor + shimmer loading state
3. **Live Status:** Breathing status indicators + overshoot-spring notification badge
4. **Wide Data Stream:** Seamless horizontal `Infinite Carousel` `x: ["0%", "-100%"]`
5. **Contextual UI (Focus Mode):** Staggered text highlight + float-in floating action toolbar

> Performance CRITICAL: Perpetual animations MUST be memoized (`React.memo`) and isolated in microscopic Client Components. Never trigger re-renders in parent layout.

### Pre-Flight Check (Style 4)
- [ ] Global state used appropriately — no deep prop-drilling
- [ ] Mobile collapse guaranteed for high-variance designs
- [ ] Full-height sections use `min-h-[100dvh]`
- [ ] `useEffect` animations have strict cleanup functions
- [ ] Empty, loading, and error states provided
- [ ] Cards omitted in favor of spacing where possible
- [ ] CPU-heavy perpetual animations isolated in their own Client Components

---

## SECTION 5 — STITCH DESIGN SYSTEM STYLE

_Apply this section only when Style 5 is selected._

### Description
Generates a `DESIGN.md` file for Google Stitch screen generation. Translates premium frontend directives into Stitch's native semantic design language.

### The Goal
Generate a `DESIGN.md` that encodes:
1. Visual atmosphere — mood, density, design philosophy
2. Color calibration — neutrals, accents, banned patterns with hex codes
3. Typographic architecture — font stacks, scale hierarchy, anti-patterns
4. Component behaviors — buttons, cards, inputs with interaction states
5. Layout principles — grid systems, spacing philosophy, responsive strategy
6. Motion philosophy — animation engine specs, spring physics, perpetual micro-interactions
7. Anti-patterns — explicit banned AI design clichés

### Analysis & Synthesis Instructions

**1. Atmosphere Dials:**
- Density: "Art Gallery Airy" (1–3) → "Daily App Balanced" (4–7) → "Cockpit Dense" (8–10)
- Variance: "Predictable Symmetric" (1–3) → "Offset Asymmetric" (4–7) → "Artsy Chaotic" (8–10)
- Motion: "Static Restrained" (1–3) → "Fluid CSS" (4–7) → "Cinematic Choreography" (8–10)
- Default baseline: Variance 8, Motion 6, Density 4

**2. Color Palette Rules:**
- Max 1 accent, saturation < 80%
- "AI Purple/Blue Neon" aesthetic BANNED
- Neutral bases (Zinc/Slate) + high-contrast singular accents
- One palette for entire output — no warm/cool gray fluctuation
- Never pure black `#000000`

**3. Typography Rules:**
- `Inter` BANNED for premium/creative contexts — use `Geist`, `Outfit`, `Cabinet Grotesk`, `Satoshi`
- Generic serifs BANNED (`Times New Roman`, `Georgia`, `Garamond`) — distinctive modern serifs only: `Fraunces`, `Gambarino`, `Editorial New`, `Instrument Serif`
- Serif ALWAYS BANNED in dashboards/software UIs
- Dashboard: Sans+Mono pairings only (`Geist` + `Geist Mono` or `Satoshi` + `JetBrains Mono`)
- Density > 7: all numbers must use Monospace

**4. Hero Section:**
- Inline Image Typography: embed contextual photos between words at type-height, rounded
- No overlapping elements — every element occupies its own clean spatial zone
- No filler text: "Scroll to explore", scroll arrows, bouncing chevrons — BANNED
- Centered Hero BANNED when variance > 4
- Max 1 primary CTA — no secondary "Learn more"

**5. Components:**
- Buttons: tactile push on active, no neon outer glows, no custom mouse cursors
- Cards: only when elevation communicates hierarchy. High density → border-top dividers instead
- Inputs: label above, error below, standard gap
- Loading: skeletal loaders not circular spinners
- Empty States: composed compositions

**6. Layout:**
- No overlapping elements
- 3-equal-card row BANNED — use 2-col zig-zag or asymmetric grid
- CSS Grid over flexbox math
- Max-width constraint (e.g., 1400px centered)
- Full-height: `min-h-[100dvh]` never `h-screen`

**7. Responsive:**
- < 768px: all multi-column → single column, no exceptions
- No horizontal overflow on mobile
- Headlines: `clamp()` scaling
- Touch targets: minimum 44px
- Inline images stack below headline on mobile

**8. Motion:**
- Spring physics default: `stiffness: 100, damping: 20`
- Perpetual micro-interactions on every active component (Pulse, Typewriter, Float, Shimmer)
- Staggered cascade reveals — never mount lists instantly
- Performance: `transform` + `opacity` only. Grain on fixed pseudo-elements only

### DESIGN.md Output Format
```markdown
# Design System: [Project Title]

## 1. Visual Theme & Atmosphere
(Evocative description of mood, density, variance, motion. Example: "A restrained, gallery-airy interface with confident asymmetric layouts and fluid spring-physics motion...")

## 2. Color Palette & Roles
- **[Descriptive Name]** (#HEX) — Functional Role
- Max 1 accent. Saturation < 80%. No purple/neon.

## 3. Typography Rules
- **Display:** [Font] — Track-tight, weight-driven hierarchy
- **Body:** [Font] — Relaxed leading, 65ch max-width
- **Mono:** [Font] — Code, metadata, timestamps, high-density numbers
- **Banned:** Inter, Times New Roman, Georgia. Serif banned in dashboards.

## 4. Component Stylings
* **Buttons:** Flat, no outer glow. Tactile -1px translate on active.
* **Cards:** Rounded corners (2.5rem). Whisper shadow. Used only when elevation serves hierarchy.
* **Inputs:** Label above, error below. Accent focus ring.
* **Loaders:** Skeletal shimmer. No circular spinners.
* **Empty States:** Composed, illustrated. Not just "No data."

## 5. Layout Principles
(Grid-first. Asymmetric Hero splits. Single-column below 768px. Max-width containment. No flexbox percentage math.)

## 6. Motion & Interaction
(Spring physics for all interactive elements. Staggered cascade reveals. Perpetual micro-loops on dashboard. Hardware-accelerated transforms only.)

## 7. Anti-Patterns (Banned)
(Emojis, Inter, pure black, neon glows, 3-col grids, AI clichés, generic names, broken image links.)
```

### Best Practices
- Descriptive: "Deep Charcoal Ink (#18181B)" not just "dark text"
- Functional: explain what each element is used for
- Precise: exact hex codes, rem values, pixel values in parentheses
- Opinionated: enforce the curated aesthetic, not a neutral template

---

## SECTION 6 — REDESIGN / AUDIT & UPGRADE STYLE

_Apply this section only when Style 6 is selected._

### Description
Upgrades existing websites and apps to premium quality. Works with any existing CSS framework or vanilla CSS without rewriting from scratch.

### Process
1. **Scan** — Read the codebase. Identify framework, styling method, current design patterns
2. **Diagnose** — Run through the full audit below. List every generic pattern, weak point, missing state
3. **Fix** — Apply targeted upgrades working within the existing stack. Do not rewrite from scratch

### Design Audit

**Typography:**
- Browser defaults or Inter everywhere → replace with `Geist`, `Outfit`, `Cabinet Grotesk`, `Satoshi`; pair serif header + sans body for editorial
- Headlines lack presence → increase size, tighten letter-spacing, reduce line-height
- Body text too wide → limit to ~65 characters, increase `line-height`
- Only 400/700 weights → add 500/600 for more subtle hierarchy
- Numbers in proportional font → use monospace or `font-variant-numeric: tabular-nums`
- Missing letter-spacing → negative tracking for large headers, positive for small caps/labels
- All-caps subheaders → try lowercase italics, sentence case, or small-caps
- Orphaned words → `text-wrap: balance` or `text-wrap: pretty`

**Color & Surfaces:**
- Pure `#000000` background → use `#0a0a0a`, `#121212`, or dark navy
- Oversaturated accents → keep saturation < 80%
- More than one accent → pick one, remove the rest
- Mixing warm and cool grays → stick to one gray family
- Purple/blue "AI gradient" → replace with neutral base + single considered accent
- Generic `box-shadow` → tint to background hue, use colored shadows
- Flat design with zero texture → add subtle noise/grain/micro-patterns
- Perfectly even gradients → use radial, noise overlays, or mesh gradients
- Random dark section in light page → commit fully or use a slightly darker shade of same palette
- Empty flat sections → add background imagery (blurred/overlaid), patterns, or ambient gradients. Use `https://picsum.photos/seed/{name}/1920/1080`

**Layout:**
- Everything centered and symmetrical → break with offset margins, mixed aspect ratios, left-aligned headers
- Three equal card columns → replace with 2-column zig-zag, asymmetric grid, horizontal scroll, or masonry
- `height: 100vh` → replace with `min-height: 100dvh`
- Complex flexbox percentage math → use CSS Grid
- No max-width container → add ~1200–1440px with auto margins
- Cards of equal height forced by flexbox → allow variable heights or use masonry
- Uniform border-radius → vary: tighter on inner, softer on containers
- No overlap or depth → use negative margins for layering
- Symmetrical vertical padding → adjust optically, bottom often needs slightly more
- Dashboard with left sidebar → try top nav, floating command menu, or collapsible panel
- Missing whitespace → double the spacing on marketing pages
- Buttons not bottom-aligned in card groups → pin buttons to card bottom
- Inconsistent vertical rhythm in side-by-side elements → align shared elements across all columns

**Interactivity & States:**
- No hover states → add background shift, scale, or translate
- No active/pressed feedback → `scale(0.98)` or `translateY(1px)`
- Instant transitions → add 200–300ms smooth transitions
- Missing focus ring → add visible focus indicator (accessibility requirement)
- No loading states → skeleton loaders matching layout shape
- No empty states → design composed "getting started" view
- No error states → clear inline error messages, never `window.alert()`
- Dead links pointing to `#` → link to real destinations or visually disable
- No active nav indication → style active link differently
- Scroll jumping → add `scroll-behavior: smooth`

**Content:**
- Generic names → use diverse, realistic-sounding names
- Fake round numbers → use organic messy data: `47.2%`, `$99.00`
- Placeholder brand names → invent contextual believable names
- AI copywriting clichés → write plain specific language
- Exclamation marks in success messages → remove
- "Oops!" error messages → "Connection failed. Please try again."
- Passive voice → use active voice
- Identical blog post dates → randomize
- Same avatar for multiple users → unique assets per person
- Lorem Ipsum → real draft copy
- Title Case On Every Header → sentence case instead

**Component Patterns:**
- Generic card (border + shadow + white) → remove border, or use only background, or use only spacing
- Always one filled + one ghost button → add text links or tertiary styles
- Pill "New" / "Beta" badges → try square badges, flags, or plain text labels
- Accordion FAQ → use side-by-side list, searchable help, or inline progressive disclosure
- 3-card carousel testimonials → masonry wall, embedded social posts, or single rotating quote
- Pricing 3 towers → highlight recommended tier with color and emphasis
- Modals for everything → inline editing, slide-over panels, expandable sections
- Avatar circles exclusively → try squircles or rounded squares
- Footer link farm with 4 columns → simplify to main nav paths + legal links

**Iconography:**
- Lucide or Feather exclusively → use Phosphor, Heroicons, or custom set
- Cliché metaphors (rocketship=Launch, shield=Security) → use less obvious icons
- Inconsistent stroke widths → audit and standardize all icons
- Missing favicon → always include branded favicon

**Code Quality:**
- Div soup → use semantic HTML: `<nav>`, `<main>`, `<article>`, `<aside>`, `<section>`
- Inline styles mixed with CSS classes → move all to styling system
- Hardcoded pixel widths → use relative units (`%`, `rem`, `em`, `max-width`)
- Missing alt text → describe each meaningful image for screen readers
- Arbitrary z-index `9999` → establish clean z-index scale in variables
- Commented-out dead code → remove all debug artifacts
- Import hallucinations → verify every import exists in `package.json`
- Missing meta tags → add `<title>`, `description`, `og:image`, social meta tags

**Strategic Omissions (What AI Forgets):**
- No legal links → add privacy policy and terms of service in footer
- No "back" navigation → every page needs a way back
- No custom 404 page → helpful branded "page not found"
- No form validation → client-side validation for emails, required fields, format checks
- No "skip to content" link → add hidden skip-link for keyboard users
- No cookie consent → add compliant banner if required by jurisdiction

### Upgrade Techniques
**Typography:** Variable font animation, outlined-to-fill transitions, text mask reveals  
**Layout:** Broken grid, whitespace maximization, parallax card stacks, split-screen scroll  
**Motion:** Smooth scroll with inertia, staggered entry, spring physics, scroll-driven reveals  
**Surface:** True glassmorphism (inner border + inner shadow), spotlight borders, grain/noise overlays, colored tinted shadows

### Fix Priority Order
1. Font swap — biggest instant improvement, lowest risk
2. Color palette cleanup — remove clashing/oversaturated colors
3. Hover and active states — makes interface feel alive
4. Layout and spacing — proper grid, max-width, consistent padding
5. Replace generic components — swap cliché patterns for modern alternatives
6. Add loading, empty, and error states — makes it feel finished
7. Polish typography scale and spacing — the premium final touch

### Rules
- Work with the existing tech stack. Do not migrate frameworks or styling libraries
- Do not break existing functionality. Test after every change
- Before importing any new library, check the project's dependency file first
- If the project uses Tailwind, check version (v3 vs v4) before modifying config
- Keep changes reviewable and focused — targeted improvements over big rewrites
