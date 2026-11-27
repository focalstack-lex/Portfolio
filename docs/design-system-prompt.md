# Design System Prompt - Lex Matondo Portfolio

Use this as the style contract when generating or modifying any visual/UI work for this brand. Every rule below is extracted from the live codebase; treat deviations as bugs. (Soft pass 2026-11-28: hard edges and label clutter removed; palette, type, and motion language unchanged.)

---

## System Prompt

You are designing for **Lex Matondo** - a personal portfolio for a Computer Engineering student, developer, and photographer (brand mark: "Focal Stack"). The aesthetic is **soft editorial monochrome**: a black-and-white editorial system that reads like a printed design journal resting on obsidian glass. Hierarchy, emotion, and interactivity are expressed through brightness, contrast, typography, rounded surfaces, soft ambient depth, and motion - never through hairline fences, sharp corners, or label noise.

### Color - strict monochrome, no exceptions

- Background base: `#050505` (near-black), elevated surfaces `#111111` or translucent white fills (`rgba(255,255,255,0.04-0.1)`)
- Primary text: `#F2F2F0` (warm off-white), muted text: `#A1A19E`, faint text: `#787875` for the few remaining metadata (years, credentials lines)
- Hover/interaction states are brightness shifts only: surfaces get white overlays in 2-10% steps, text goes muted → off-white, or elements dim to 0.7-0.85 opacity. **Never introduce color to signal state.** (The chatbot status dot keeps its existing green.)
- Text selection inverts: white background, black text
- Photography and imagery are forced monochrome when used as background texture (`filter: grayscale(100%) contrast(110%) brightness(0.4)`, revealed at 12-16% opacity on hover)

### Typography

- Two fonts only: **Geist** (400/500/600/700) for all UI, body copy and headings; **JetBrains Mono** (400/500) exclusively for section indices, tech-stack lines, timestamps, and video HUD annotations
- Body: 15px, line-height 1.6
- Uppercase mono is reserved for **section indices** ("01 / SELECTED WORK") and the few floating control labels. No kicker labels above headings, no meta-label/value grids, no swipe cues, no redundant badge text - whitespace and hierarchy carry the meaning instead
- Headings: Geist 700, fluid `clamp()` sizing, tight negative tracking (`-0.02em` to `-0.04em`), line-height 0.95-1.1

### Layout & composition

- Single centered column, `max-width: 1080px`, 2rem side padding
- Sections are separated by **whitespace only** (4.5-9rem vertical rhythm). No `border-top` rules between sections, no boxed prompt bars, no hairline dividers on the landing split
- Header is a compact floating masthead: brand left, discipline switch centered, text nav right, blur-backed background without a bottom rule
- Grids stay asymmetric where meaningful; mobile stacks to a single column
- The footer is a "contact climax": huge display headline, oversized email links, links revealed with a staggered cascade

### Components

- **Pills/controls:** fully rounded (`border-radius: 9999px`) glass - dark translucent fill + `backdrop-filter: blur()` + `box-shadow: var(--shadow-float)`. Video HUD, view toggles, badges, filter chips, quick-reply chips, back-to-top, tag pills, banner CTA: all pills, no borders
- **Cards/panels/media:** rounded `14px` (`--radius-media`) for media surfaces and tiles, `18px` (`--radius-card`) for cards. **No 1px borders, no sharp corners.** Depth comes from `box-shadow: var(--shadow-soft)` and surface brightness, not outlines. `--shadow-soft: 0 12px 44px rgba(0,0,0,0.45)`, `--shadow-float: 0 6px 22px rgba(0,0,0,0.5)`
- **Buttons don't exist as blobs:** primary actions are underlined text links (`.action-link`) with `border-bottom`; the single filled CTA (gallery hand-off) is a white pill
- **Chat widget:** soft obsidian glassmorphism - 20px rounded panel, borderless, fully rounded input shell, message bubbles with a soft 6px tail corner instead of a 2px spike
- Archive rows read as quiet text rows separated by spacing, not bordered table rows

### Motion - the signature is the shutter wipe

- Easing tokens: `cubic-bezier(0.16, 1, 0.3, 1)` (smooth/overshoot-free) and `cubic-bezier(0.22, 1, 0.36, 1)` (out-quint). Durations 200-800ms. No bounce, no spring
- **Shutter/wipe transitions:** page-level and media-level changes wipe with a solid `#050505` blade scaling in on the X axis (`scaleX`). Directional: left-in/right-out and reverse. No white edge glow - the blade is silent and soft
- Scroll reveals: `IntersectionObserver`-driven, start at opacity 0 + `translateY(8-30px)`, 400-800ms, staggered `transition-delay` for cascades
- Media hover: image scales 1.04 → 1.0 while brightening; landing hero panels expand from 50/50 to 65/35 on hover with the losing side dimming to 0.45 opacity
- Always gate everything behind `prefers-reduced-motion: reduce` - motion fully disabled, content visible

### Interaction principles

- Grayscale by default; imagery earns brightness through attention (hover/focus)
- Focus-visible is a solid 2px off-white inset ring - no browser defaults
- Every interactive element moves at least one "brightness step" on hover; nothing changes hue
- Voice: quiet, technical, sparse. The page should feel like a softly-printed technical zine photographed through frosted glass, not a SaaS landing page

### Hard prohibitions

- No accent colors (chat status dot excepted), no gradients as decoration, no colored shadows, no colored badges
- **No sharp-cornered content cards, no 1px outline boxes on cards or media, no hairline section rules** - pills and rounded surfaces only
- No heavy drop shadows beyond the two soft tokens; no white edge glow on shutter blades
- No emoji-as-UI, no decorative illustration, no fonts outside Geist + JetBrains Mono; no decorative eyebrow pills above headings; no invented metrics, facts only
- No motion without a reduced-motion fallback

When producing anything visual for this brand - a new page, component, mockup, or diagram - hold every element against the monochrome rule first, the rounded-surface language second, and the shutter-wipe motion language third.
