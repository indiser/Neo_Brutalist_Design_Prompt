# Universal Neo-Brutalist Design System Prompt (v2)

## 0. How To Use This Prompt

Give the AI this file plus 1–3 reference screenshots. This file defines **exact, unambiguous tokens** — no component may deviate from these values. If a reference screenshot conflicts with a token below, **this file wins**. This prevents drift toward "soft SaaS" styling (blurred shadows, thin borders, off-palette colors), which is the most common failure mode.

This prompt is design-system focused, not project-specific. Works for portfolios, SaaS, dev tools, docs sites, dashboards, landing pages, GitHub Pages.

---

## 1. Core Philosophy

Design like a product, not a template.

- Every section has a distinct composition — never repeat "Heading → Grid → Cards" back to back.
- Every scroll should feel intentional, not generated.
- No glassmorphism, neon, gradients, glow, blur, cyberpunk, Material Design, Bootstrap look, or generic Tailwind-landing-page look.
- Inspiration: Linear, Stripe, Framer, Figma, Raycast, Gumroad — bold, tactile, confident.

---

## 2. Design Tokens (fixed — do not improvise)

### 2.1 Color Palette

| Token | Hex | Usage |
|---|---|---|
| `--bg` | `#F8F6F1` | Page background |
| `--surface` | `#FFFFFF` | Neutral cards/panels |
| `--surface-warm` | `#FFF4D6` | Featured/highlighted cards |
| `--ink` | `#111111` | Primary text, primary buttons |
| `--border` | `#000000` | All borders (never gray, never soft) |
| `--accent-red` | `#E63946` | Primary CTA, alerts, emphasis underline |
| `--accent-blue` | `#CDE7FF` | Info tags, secondary highlight blocks |
| `--accent-green` | `#B7F5C3` | Success states, "live/available" badges |
| `--accent-yellow` | `#FFE79B` | Featured cards, callouts |
| `--accent-purple` | `#E7D7FF` | Alternate highlight block (use sparingly, 1 section max) |

**Rule:** Pick ONE accent as the brand's primary color (used for CTA buttons + links + focus states). All others are used only for badges/tags/backgrounds, never as the dominant color. Never introduce a hex value outside this table.

### 2.2 Typography Scale

Primary font: `Inter`. Monospace (code/labels/tags): `JetBrains Mono`.

| Level | Size (clamp) | Weight | Line height |
|---|---|---|---|
| Display (hero) | `clamp(2.5rem, 6vw, 5rem)` | 800 | 1.05 |
| H1 | `clamp(2rem, 4vw, 3.25rem)` | 800 | 1.1 |
| H2 | `clamp(1.5rem, 2.8vw, 2.25rem)` | 700 | 1.2 |
| H3 | `clamp(1.25rem, 2vw, 1.5rem)` | 700 | 1.3 |
| Body | `1rem` (16px) | 400–500 | 1.6 |
| Small / label | `0.875rem` (14px) | 500–600 | 1.4 |
| Mono / code | `0.875rem` (14px) | 500 | 1.5 |

Max reading width for body paragraphs: `65ch`.

### 2.3 Spacing Scale

Base unit 4px. Use only these steps: `4, 8, 12, 16, 24, 32, 48, 64, 80, 96, 120` px.

- Section vertical padding: `80–120px` desktop, `48–64px` mobile.
- Card internal padding: `24–32px` desktop, `16–20px` mobile.
- Gap between cards in a grid: `24–32px`.

### 2.4 Border & Radius Scale

| Component | Border | Radius |
|---|---|---|
| Card / panel | `3px solid var(--border)` | `20px` |
| Button (large) | `3px solid var(--border)` | `12px` |
| Button (small/chip) | `2px solid var(--border)` | `999px` (pill) |
| Input / search bar | `3px solid var(--border)` | `12px` |
| Badge / tag | `2px solid var(--border)` | `999px` |
| Nav bar container | `0 0 3px 0 solid var(--border)` (bottom only) | `0px` |

Never use a border under 2px. Never use a border-radius that isn't in this table (no random `8px` or `24px` guessing).

### 2.5 Shadow Scale (hard offset only — never blurred)

| State | Shadow |
|---|---|
| Default | `4px 4px 0 var(--border)` |
| Card default | `6px 6px 0 var(--border)` |
| Hero/feature element | `8px 8px 0 var(--border)` |
| Hover | add `+4px` to both axes, e.g. `6px6px → 10px10px` |
| Pressed/active | `2px 2px 0 var(--border)` |
| Mobile (≤480px) | reduce all shadow values by ~40% (e.g. `8px8px → 5px5px`) — prevents shadows from overwhelming small screens |

`blur-radius` is always `0`. Never use `rgba` softened shadows.

---

## 3. Component Specifications

Every component below must define **default, hover, focus, active, disabled** — a component spec with only "default" is incomplete.

### Button (primary)
- Default: `var(--ink)` bg, white text, border+radius+shadow per tables above.
- Hover: lift via `transform: translate(-2px,-2px)` + shadow grows.
- Active/pressed: `transform: translate(2px,2px)` + shadow shrinks to `2px 2px 0`.
- Focus: `2px` offset outline in accent color, always visible (never `outline: none` without replacement).
- Disabled: 40% opacity, no shadow, no hover transform, `cursor: not-allowed`.
- Min touch target: `44×44px`.

### Button (secondary/outline)
- Same shape rules, transparent/white bg, `var(--ink)` border and text.

### Card
- `var(--surface)` or `var(--surface-warm)` bg, border+radius+shadow per tables.
- Hover (if interactive/clickable): lift `-4px` on Y, shadow grows one step.
- Non-interactive cards: no hover transform.

### Input / Search Bar
- White bg, `3px` border, `12px` radius, `16px` horizontal padding, min height `48px`.
- Focus: border color switches to primary accent, shadow becomes `4px 4px 0` in accent color.
- Error state: border switches to `--accent-red`, small mono-font error text below.

### Badge / Pill Tag
- `2px` border, pill radius, `6px` colored dot optional prefix, mono or bold sans label, `8px` vertical / `14px` horizontal padding.

### Navigation Bar
- Sticky, bottom border only (`3px`), bg matches page bg (no shadow on nav itself).
- Desktop: horizontal links + 1 primary button, right-aligned.
- Mobile: collapses to hamburger, links become full-width stacked list, primary button stays visible.

### Code Block / Terminal Snippet
- `var(--ink)` or dark surface bg, mono font, `3px` border, copy-button chip top-right using the small-button spec.

---

## 4. Layout Philosophy (never repeat compositions)

Rotate through distinct section types — never stack the same pattern twice in a row:

- Split layout (text one side, visual other)
- Bento grid (mixed card sizes, not uniform)
- Full-width banner/spotlight
- Alternating left/right feature rows
- Interactive timeline
- Single large showcase/mockup
- Masonry grid

**Rule of contrast:** if section N used a symmetrical grid, section N+1 must use an asymmetrical or split layout.

---

## 5. Section Storytelling Order

`Hero → Problem → Solution → How It Works → Features → Technology → Showcase → Proof (testimonials/results) → Getting Started → CTA`

Each section should visually and narratively set up the next — no orphaned sections.

---

## 6. Responsive Rules

Breakpoints: `320, 360, 375, 390, 414, 768, 1024, 1280+`

- Mobile-first build order.
- Typography uses `clamp()` exclusively — no fixed px headings.
- Grids: CSS Grid/Flexbox, auto-stack to single column ≤768px.
- Touch targets ≥44px.
- Timelines go vertical below 768px.
- Buttons go full-width below 480px.
- No horizontal scroll, no clipped shadows/borders at any breakpoint (add container padding so hard shadows aren't cut off at viewport edge).
- Shadows scale down on mobile per §2.5.

---

## 7. Accessibility Requirements

- Semantic HTML5 landmarks (`nav`, `main`, `section`, `footer`).
- Text contrast ≥ 4.5:1 for body, ≥3:1 for large text (verify `--ink` on every accent background — some pastels need darker text overlay, not pure black-on-pastel assumptions).
- All interactive elements keyboard-reachable, visible focus ring (never removed).
- Form inputs have associated `<label>`, not placeholder-only.
- ARIA labels on icon-only buttons.
- Reduced-motion: respect `prefers-reduced-motion`, disable lift/slide animations.

---

## 8. Animation Spec

- Allowed: fade, slide, counter, card lift, button press, scroll reveal, timeline reveal, connector-line draw.
- Duration: `150–250ms`, easing `ease-out` for entrances, `ease-in` for exits.
- Target 60fps — animate only `transform` and `opacity`, never `box-shadow` size directly (swap between two predefined shadow values instead, or animate a pseudo-element).
- No animation blocks interaction — no “wait for it to finish” gates.

---

## 9. Tech Constraints

- HTML + CSS + vanilla JS only — no React/Vue/Angular/Bootstrap/Tailwind/jQuery/animation libraries.
- Target Lighthouse ≥95 across Performance, Accessibility, SEO, Best Practices.
- Icons: one consistent icon set/style throughout (outline OR filled, not mixed), no emoji-as-icon, no stock photography.
- Illustrations: SVG, diagrams, UI mockups, architecture drawings only.

---

## 10. CSS Variable Naming Convention

Use `--nb-` prefix (namespace = "neo-brutalist") to avoid collisions:

```css
:root {
  /* color */
  --nb-bg: #F8F6F1;
  --nb-surface: #FFFFFF;
  --nb-surface-warm: #FFF4D6;
  --nb-ink: #111111;
  --nb-border: #000000;
  --nb-accent-red: #E63946;
  --nb-accent-blue: #CDE7FF;
  --nb-accent-green: #B7F5C3;
  --nb-accent-yellow: #FFE79B;
  --nb-accent-purple: #E7D7FF;

  /* spacing */
  --nb-space-1: 4px;  --nb-space-2: 8px;  --nb-space-3: 12px;
  --nb-space-4: 16px; --nb-space-5: 24px; --nb-space-6: 32px;
  --nb-space-7: 48px; --nb-space-8: 64px; --nb-space-9: 80px;
  --nb-space-10: 96px; --nb-space-11: 120px;

  /* radius / border */
  --nb-radius-card: 20px; --nb-radius-btn: 12px; --nb-radius-pill: 999px;
  --nb-border-w: 3px; --nb-border-w-sm: 2px;

  /* shadow */
  --nb-shadow-sm: 4px 4px 0 var(--nb-border);
  --nb-shadow-md: 6px 6px 0 var(--nb-border);
  --nb-shadow-lg: 8px 8px 0 var(--nb-border);
  --nb-shadow-pressed: 2px 2px 0 var(--nb-border);

  /* motion */
  --nb-duration-fast: 150ms;
  --nb-duration-base: 200ms;
  --nb-duration-slow: 250ms;
  --nb-ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --nb-ease-in: cubic-bezier(0.7, 0, 0.84, 0);
  --nb-delay-stagger: 60ms; /* per-item delay in staggered reveals */

  /* z-index */
  --nb-z-base: 0;
  --nb-z-card: 10;
  --nb-z-nav: 100;
  --nb-z-dropdown: 200;
  --nb-z-tooltip: 300;
  --nb-z-drawer: 400;
  --nb-z-modal-overlay: 500;
  --nb-z-modal: 510;
  --nb-z-toast: 600;
}
```

Never hardcode raw hex/px values in component CSS — always reference these variables. This is what lets one prompt regenerate a consistent site across any AI tool.

---

## 11. Container & Grid System

- Max content width: `1280px`, centered, with `24px` (mobile) → `48px` (tablet) → `80px` (desktop) side padding via a `.nb-container` utility.
- Grid: **12-column** on desktop (≥1024px), **8-column** on tablet (768–1023px), **4-column** on mobile (<768px).
- Gutter: `24px` desktop/tablet, `16px` mobile.
- Use CSS Grid (`display:grid; grid-template-columns: repeat(12, 1fr)`), never float-based grids.
- Bento/asymmetrical sections may span irregular column counts (e.g. `span 7` / `span 5`) but must still snap to the 12-column base.

---

## 12. Breakpoint-Specific Layout Behavior

| Breakpoint | Grid | Nav | Cards | Shadows | Typography |
|---|---|---|---|---|---|
| 320–479px | 4-col | Hamburger | Full-width stack | Reduced ~40% (§2.5) | Minimum clamp value |
| 480–767px | 4-col | Hamburger | Full-width, may 2-up for small cards | Reduced ~40% | Scaling |
| 768–1023px | 8-col | Horizontal or hamburger (designer's call) | 2-up grids | Full scale | Scaling |
| 1024–1279px | 12-col | Horizontal | 2–3 up grids | Full scale | Scaling |
| 1280px+ | 12-col, capped at 1280 container | Horizontal | Full compositions (bento, split, etc.) | Full scale | Max clamp value |

---

## 13. Animation & Transition Tokens

Reference `--nb-duration-*` and `--nb-ease-*` from §10 — never invent one-off timing values.

| Interaction | Duration | Easing |
|---|---|---|
| Hover lift/shadow grow | `--nb-duration-fast` | `--nb-ease-out` |
| Button press | `--nb-duration-fast` | `--nb-ease-in` |
| Fade/slide reveal on scroll | `--nb-duration-base` | `--nb-ease-out` |
| Modal/drawer open | `--nb-duration-slow` | `--nb-ease-out` |
| Modal/drawer close | `--nb-duration-base` | `--nb-ease-in` |
| Staggered list reveal | `--nb-duration-base` + `--nb-delay-stagger` × index | `--nb-ease-out` |
| Accordion expand/collapse | `--nb-duration-base` | `--nb-ease-out` |

Only animate `transform` and `opacity`. Never animate `width`, `height`, `top/left`, or `box-shadow` size directly (see §8).

---

## 14. Iconography & Illustration

- Icon set: pick ONE style (outline, 2px stroke) and use it site-wide — never mix outline and filled.
- Icon sizes: `16px` (inline/badge), `20px` (buttons/inputs), `24px` (nav/standalone UI), `32–48px` (feature/section icons).
- Icon stroke width: `2px` at 20–24px size, `1.5px` at 16px size, `2.5–3px` at 32px+.
- Illustrations/diagrams: flat fills only from the palette, `3px` black stroke to match card borders, no gradients or drop shadows on illustration elements themselves (they inherit the hard-shadow language, not soft shading).
- SVG stroke rule: all decorative line art uses `3px` stroke minimum for visual weight consistency with borders; connector lines in diagrams/timelines use `2px`.

---

## 15. Image & Screenshot Standards

- Product screenshots/mockups: framed inside a bordered "device" or "browser" card (`3px` border, `12px` radius) — never place a raw screenshot with no frame.
- Aspect ratios: `16:9` for feature screenshots, `1:1` for avatars/logos, `4:3` for illustration blocks, `21:9` for hero banners (optional).
- All images use `object-fit: cover` inside fixed-ratio containers to prevent layout shift.
- Always set explicit `width`/`height` or `aspect-ratio` CSS to reserve space (prevents CLS).
- Compression: serve WebP/AVIF with a JPEG/PNG fallback, target <200KB per hero image, <80KB per in-content image.
- Lazy-load every image below the fold using `loading="lazy"`; hero/above-fold image uses `loading="eager"` + `fetchpriority="high"`.

---

## 16. Favicon & App Icons

- Provide `favicon.svg` (preferred, scalable) + `favicon-32x32.png` + `favicon-16x16.png` fallback + `apple-touch-icon.png` (180×180).
- Favicon should be a simplified single-color or two-color mark of the logo — legible at 16px.

---

## 17. Typography Usage Rules

- Paragraph max width: `65ch`.
- Heading length: H1/display under ~8 words for hero impact; H2 section headings under ~10 words.
- Never center-align paragraphs longer than 2 lines — left-align body copy.
- Line length for body text: 45–75 characters ideal.
- Minimum 1 blank-space rhythm between heading and body (`--nb-space-3` to `--nb-space-4`).

---

## 18. CTA Hierarchy & Button Copy

- Exactly ONE primary CTA style per screen/viewport (filled `--nb-ink` or accent). Everything else is secondary/outline or tertiary text-link.
- Button copy: verb-first, 2–4 words ("Get started", "Generate skill", "Try it free") — never generic "Submit" or "Click here".
- Primary CTA repeats at hero + final CTA section minimum; may also appear once mid-page after the "Solution" section.
- Never place two primary-style buttons side by side — pair a primary with a secondary/outline button instead.

---

## 19. Content Density & Whitespace Rhythm

- Max ~3–5 feature cards per grid section before splitting into multiple sections.
- Each section has one clear job — don't combine "features" and "testimonials" in one section.
- Whitespace rhythm alternates: a dense section (grid/cards) is followed by an airy section (spotlight/banner) — never two dense sections back to back.

---

## 20. Component Interaction States (extended)

Every interactive component must define these states where applicable — not just default/hover:

- **Loading**: spinner or inline loading label inside button, button disabled during load, width does not jump.
- **Skeleton**: gray/neutral blocks (`--nb-surface` toned down, no shimmer gradient — use a subtle opacity pulse animation instead to stay flat/no-gradient).
- **Success**: `--nb-accent-green` border/background flash or icon confirmation.
- **Error**: `--nb-accent-red` border, icon, and inline message text below field.
- **Empty state**: illustration + short message + primary CTA to resolve emptiness (never a blank void).
- **Tooltip**: `--nb-ink` bg, white text, `2px` border, small pointer triangle, appears on hover/focus after `300ms` delay.
- **Modal**: centered, `3px` border, `--nb-shadow-lg`, dark semi-transparent overlay (`rgba(0,0,0,0.5)`, allowed here as functional scrim, not decorative blur), closes on overlay click + `Esc`.
- **Drawer**: slides from edge, same border/shadow language as modal, traps focus while open.
- **Dropdown/Select**: opens below trigger, `2px` border, options list uses `--nb-space-2` padding per item, keyboard arrow-navigable.
- **Accordion**: `+`/`−` or chevron icon rotates on expand, content animates height via `grid-template-rows` trick (not raw `height` animation) for smoothness.
- **Pagination**: bordered number chips, active page filled `--nb-ink`, arrows disabled-state grayed at first/last page.
- **Tabs**: underline or filled-pill active indicator, keyboard arrow-navigable, `role="tablist"`.
- **Breadcrumbs**: mono font, `/` or `→` separator, current page not a link.
- **Notifications/Toasts**: slide in from top-right (desktop) or top (mobile), auto-dismiss 4–6s, manual close button, stack vertically with `--nb-space-2` gap.

---

## 21. Scroll & Sticky Behavior

- Sticky nav: sticks on scroll down after `80px`, bottom border becomes visible if not already; no shadow added to sticky nav (keep flat).
- Scroll-reveal animations trigger once, on first intersection (do not re-animate on scroll-up) unless explicitly building a playful re-triggering element.
- Sticky CTA (optional, mobile only): bottom-fixed bar appears after scrolling past hero, full-width primary button.

---

## 22. Accessibility Testing Requirements

- Automated: run axe-core or Lighthouse a11y audit, target 0 critical/serious issues.
- Manual: full keyboard-only pass (Tab/Shift+Tab/Enter/Esc/Arrow keys) through nav, forms, modal, accordion, tabs.
- Screen reader spot-check on hero, primary form, and any modal/drawer.
- Verify every non-text control has an accessible name (`aria-label` or visible label).

---

## 23. Lighthouse Performance Budgets

| Metric | Budget |
|---|---|
| Performance | ≥95 |
| Accessibility | ≥95 |
| Best Practices | ≥95 |
| SEO | ≥95 |
| LCP | <2.5s |
| CLS | <0.1 |
| TBT | <200ms |
| Total page weight | <1.5MB (excluding video) |
| JS payload | <50KB (vanilla only, no framework tax) |

---

## 24. SEO & Metadata Standards

- Unique `<title>` (≤60 chars) and `<meta name="description">` (≤155 chars) per page.
- One `<h1>` per page, logical heading order (no skipped levels).
- Open Graph: `og:title`, `og:description`, `og:image` (1200×630), `og:type`, `og:url`.
- Twitter Card: `twitter:card` = `summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image`.
- Structured data: JSON-LD `Organization` or `SoftwareApplication` schema minimum, `BreadcrumbList` if breadcrumbs present.
- Canonical URL tag on every page.
- `alt` text on every meaningful image; empty `alt=""` on purely decorative images.

---

## 25. Browser Compatibility & Print

- Support last 2 versions of Chrome, Firefox, Safari, Edge; graceful degradation (not pixel-perfect parity) on older browsers.
- Feature-detect, don't browser-sniff. Provide fallback for `clamp()`/Grid on very old browsers only if explicitly required by project brief.
- `prefers-reduced-motion: reduce` → disable all lift/slide/stagger animations, keep only instant opacity/color changes.
- Print stylesheet: strip nav/footer/decorative shadows, convert to single-column, black text on white, retain borders as thin `1px` rules.

---

## 26. Code Organization Standards

- File structure:
```
/index.html
/css
  /tokens.css       (all --nb- variables)
  /base.css         (reset + typography)
  /components.css   (buttons, cards, inputs, badges, nav, modal, etc.)
  /layout.css       (grid, containers, sections)
  /utilities.css    (spacing/visibility helpers)
/js
  /main.js          (entry point)
  /modules/nav.js
  /modules/modal.js
  /modules/accordion.js
  /modules/scroll-reveal.js
/assets
  /icons
  /images
  /favicon
```
- Naming convention: BEM-lite — `.nb-card`, `.nb-card__title`, `.nb-card--featured`.
- JS: ES modules, one behavior per file, no global scope pollution, all DOM queries scoped/cached.
- Utility classes (minimal set): `.nb-mt-{1-11}`, `.nb-mb-{1-11}`, `.nb-flex`, `.nb-grid`, `.nb-hidden`, `.nb-sr-only`.

---

## 27. Design & Responsiveness QA Checklists

**Visual regression / consistency**
- [ ] Every color used exists in §2.1 token table
- [ ] Every spacing value maps to §2.3/§10 scale
- [ ] Every border-radius maps to §2.4 table
- [ ] Every shadow maps to §2.5 / §10 scale
- [ ] Icon stroke widths consistent per §14
- [ ] No two adjacent sections share layout composition (§4)

**Responsiveness**
- [ ] No horizontal scroll at 320px–1280px+
- [ ] Grid collapses 12→8→4 columns correctly at breakpoints (§11–12)
- [ ] Touch targets ≥44px on mobile
- [ ] Shadows scaled down on mobile per §2.5
- [ ] Sticky elements behave correctly on scroll (§21)

**Component completeness**
- [ ] All components in §20 implemented with every listed state
- [ ] Forms show loading/success/error states, not just default
- [ ] Empty states designed, not left blank

---

## 29. Charts, Tables & Data Visualization

- Chart colors: use palette accents only — never a rainbow gradient scale. Order: `--nb-accent-red, --nb-accent-blue, --nb-accent-green, --nb-accent-yellow, --nb-accent-purple`, repeat if >5 series.
- Chart container: same `3px` border + `--nb-radius-card` + `--nb-shadow-md` as a normal card — charts are cards.
- Axes/gridlines: `1px` solid `#00000022` (only place a translucent line is allowed — never on borders/shadows).
- No 3D charts, no pie charts with >6 slices (switch to bar/table), no dual-axis unless clearly labeled.
- Tooltips on hover follow §20 tooltip spec exactly.
- Tables: `2px` row dividers, header row bold + `--nb-surface-warm` background, zebra striping optional using `--nb-bg` on alternate rows, horizontal scroll wrapper on mobile (`overflow-x:auto`) rather than squeezing columns.
- Numeric columns right-aligned, text columns left-aligned, always.
- Empty table state follows §20 empty-state spec.

---

## 30. Theme Switching (Light / Dark)

Dark tokens (add alongside §10, namespaced `--nb-dark-*`, activated via `[data-theme="dark"]`):

```css
[data-theme="dark"] {
  --nb-bg: #121212;
  --nb-surface: #1C1C1C;
  --nb-surface-warm: #2A2410;
  --nb-ink: #F5F5F5;
  --nb-border: #F5F5F5; /* borders flip to light in dark mode to stay visible */
  --nb-accent-red: #FF6B75;
  --nb-accent-blue: #8FBFE0;
  --nb-accent-green: #7FD99A;
  --nb-accent-yellow: #E0C066;
  --nb-accent-purple: #C7A8F0;
}
```

- Shadow in dark mode: same hard-offset style, color `#F5F5F5` at reduced opacity (`0.6`) instead of pure black, so it reads on dark bg without glow.
- Toggle: explicit sun/moon icon button in nav, not hidden in a menu.
- Default: respect `prefers-color-scheme` on first visit; user's manual choice overrides it after.
- Persistence: store choice in `localStorage` (`nb-theme`), apply before first paint (inline blocking script in `<head>`) to prevent flash-of-wrong-theme.

---

## 31. Internationalization (i18n)

- All text pulled from string variables/keys, never hardcoded in component markup, so translation is a data swap not a rebuild.
- RTL: use CSS logical properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`) instead of `left`/`right` everywhere, so `dir="rtl"` flips layout automatically. Mirror directional icons (arrows, chevrons) in RTL; do not mirror logos/illustrations.
- Long translations: German/Finnish-style long words — buttons and nav items must not use fixed `width`, only `min-width` + padding, and headings need `overflow-wrap: break-word`. Test layout with a ~35% longer string ("pseudo-localization") before shipping.
- Font fallback stack: `Inter, "Noto Sans", -apple-system, "Segoe UI", sans-serif` for broad glyph coverage (Cyrillic, Greek, Vietnamese); add `"Noto Sans Arabic"`/`"Noto Naskh Arabic"` when RTL languages are in scope. Mono stack: `"JetBrains Mono", "Noto Sans Mono", monospace`.
- Date/number/currency formatting via `Intl.DateTimeFormat` / `Intl.NumberFormat`, never manual string concatenation.

---

## 32. Form Validation UX Flow

- Inline validation (on `blur`, not on every keystroke) for format checks (email shape, required field).
- Live/`input`-event validation only for things users benefit from seeing instantly (password strength meter, character counter) — debounce at `300–400ms`.
- Async validation (username availability, coupon code): debounce `500ms` after typing stops, show inline loading spinner in the field (§20 loading state) while checking.
- Submit-time validation: full form re-validated on submit regardless of inline state; first invalid field receives focus + scrolls into view.
- Error message placement: directly below the field, red text + icon, field border switches to `--nb-accent-red` (§20 error state). Never rely on color alone — always pair with icon/text.
- Success: brief green check inline on the field once validated, not just at submit.
- Never disable the submit button pre-emptively for incomplete forms — let them click and see specific errors (more accessible than a silently-disabled button).

---

## 33. Navigation for Large Sites (Mega Menu / Nested Nav)

- Trigger mega menu on click (not hover-only) for accessibility/touch parity; hover may additionally open it on desktop with a `150ms` intent delay to prevent flicker.
- Mega menu panel: full-width or large dropdown card, same `3px` border + `--nb-shadow-md`, organized into 2–4 labeled columns, each column max ~6 links.
- Nested/deep navigation (3+ levels): use a sidebar tree with expand/collapse (accordion pattern, §20) rather than deeper dropdown nesting.
- Mobile: mega menu collapses into an accordion-style full-screen menu, one level at a time with a "back" affordance for sub-levels.
- Always show current-section state in nav (active link underline or filled pill) — see §35.

---

## 34. Error, Maintenance & Offline Pages

- **404**: friendly headline, one-line explanation, search box or primary "Back to home" CTA, keep header/footer for wayfinding.
- **500**: apologetic but calm tone, no technical stack traces shown to user, "try again" CTA + support/contact link, auto-log the error client-side if analytics available.
- **Maintenance**: single-page (no nav/footer needed), estimated return time if known, status-page link if one exists.
- **Offline** (PWA/service-worker context): cached minimal shell, icon indicating no connection, auto-retry banner when connection returns.
- All four share the visual language (borders/shadows/palette) — never a plain unstyled browser-default error page.

---

## 35. Loading Priority & Resource Hints

- `<link rel="preconnect">` for critical third-party origins (fonts, API) in `<head>`.
- `<link rel="preload" as="font">` for the primary font file(s) actually used above the fold.
- `font-display: swap` on all `@font-face` declarations to avoid invisible-text flash.
- Hero/LCP image: `fetchpriority="high"`, `loading="eager"`. All other images: `loading="lazy"`.
- Defer/async all non-critical JS (`<script defer>`); inline only the tiny theme-flash-prevention script from §30.
- Critical CSS (above-the-fold) may be inlined; rest loaded via standard stylesheet link.

---

## 36. Security Best Practices

- All external links: `target="_blank"` must always pair with `rel="noopener noreferrer"`.
- Content-Security-Policy guidance: restrict `script-src`/`style-src` to self + explicitly trusted CDNs, avoid `unsafe-inline` where feasible (use nonces if inline scripts required).
- Subresource Integrity (`integrity` + `crossorigin`) on any third-party CDN `<script>`/`<link>` tag.
- No secrets/API keys in client-side JS, ever.
- Sanitize/escape any user-generated content before rendering (avoid `innerHTML` with raw input).
- Forms: HTTPS-only submission, CSRF token if backend supports session auth.

---

## 37. Design System Versioning

- Version this spec itself (`v1.0`, `v1.1`...) in a header comment at the top of `tokens.css`.
- Rule: additive changes (new token, new component) bump minor version (`v1.0 → v1.1`). Changing/removing an existing token's meaning or value bumps major (`v1 → v2`) and requires a migration note.
- Never repurpose an existing `--nb-` variable name for a different value — deprecate and add a new token instead, keep old one aliased for one major version.
- Maintain a `CHANGELOG.md` alongside the design system: date, version, what changed, why.

---

## 38. Multi-Page Consistency Rules

- Header and footer are single shared components/includes — never re-authored per page.
- Active nav item always reflects current page (aria-current="page" + visual state from §33).
- Breadcrumbs (when present) follow the same path structure site-wide, current page never a link, consistent separator character across all pages.
- Section spacing rhythm (§19) and container widths (§11) identical across pages — a "Pricing" page shouldn't suddenly use different margins than "Home".
- 404/error pages (§34) still use the shared header/footer, not a stripped-down alternate shell, unless it's the maintenance/offline page.

---

## 39. Good vs Bad — Reference Examples

**Shadows**
- ✅ Good: `box-shadow: 6px 6px 0 #000;` — hard edge, matches §2.5 scale.
- ❌ Bad: `box-shadow: 0 10px 25px rgba(0,0,0,0.15);` — this is the soft-SaaS look from the GitToSkill reference; forbidden.

**Buttons**
- ✅ Good: one filled `--nb-ink` primary + one outline secondary, side by side, verb-first copy ("Generate skill" / "View docs").
- ❌ Bad: two filled primary-style buttons next to each other, or vague copy ("Submit" / "Click here").

**Cards**
- ✅ Good: `3px` black border, `20px` radius, `--nb-shadow-md`, sits on `--nb-bg`, lifts 4px + grows shadow on hover if clickable.
- ❌ Bad: `1px` gray border, `8px` radius, soft drop shadow, no hover feedback despite being a link — reads as generic Bootstrap card.

**Sections**
- ✅ Good: Hero (split layout) → Features (bento grid) → Showcase (full-width spotlight) → Testimonials (carousel/masonry) — each visually distinct.
- ❌ Bad: Hero → 3-card grid → 3-card grid → 3-card grid → 3-card grid — the repeated-cards trap this spec exists to prevent.

**Color usage**
- ✅ Good: one accent (e.g. red) as primary brand/CTA color throughout; other accents used only for small badges/tags.
- ❌ Bad: every section uses a different accent as its dominant color — no cohesive brand feel, looks randomly generated.

---

## 41. Forbidden Patterns (never do these — no exceptions)

**Layout**
- Equal-height, equal-width card grids repeated in every section
- Hero content centered by default (use split/offset composition unless a spotlight moment truly calls for centered)
- Three identical feature cards in a row as the go-to pattern
- Symmetrical 50/50 layouts in more than one section
- Every section using the same container width/padding with no rhythm shift

**Shadows & Borders**
- Soft, blurred, or `rgba`-fade box-shadows anywhere
- Borders under 2px, or gray/muted borders instead of pure black (or pure light in dark mode)
- Glow effects, neon outlines, or drop-shadow filters on text/icons
- Rounded corners with no defined radius token (random `6px`, `10px`, `18px` guesses)

**Color & Visual Style**
- Gradients of any kind (background, button, text, border)
- Glassmorphism / frosted-glass / `backdrop-filter: blur()`
- Generic abstract SaaS blobs, squiggles, or floating gradient shapes as decoration
- More than one accent color acting as "primary" on the same page
- Off-palette hex values invented on the fly

**Typography & Icons**
- Mixed icon libraries (e.g. Material icons next to Lucide/Feather in the same UI)
- Emoji used as functional icons
- All-caps body copy or long all-caps headings
- Fixed px font sizes on headings instead of the clamp() scale
- More than 2 font families in use

**Spacing**
- Bootstrap-style 4/8/15/30px inconsistent spacing not matching the defined scale
- Cards or sections touching with zero gap
- Cramming 6+ cards into one grid row on desktop

**Components**
- Disabling a submit button pre-emptively instead of validating on submit
- Tooltips or dropdowns with no keyboard access
- Modals without focus-trap or `Esc`-to-close
- Shimmer-gradient skeleton loaders (use flat opacity-pulse instead)
- Carousels/sliders as the only way to view critical content (always provide a non-carousel fallback or make content reachable another way)

**Framework Tells**
- Default Tailwind spacing/shadow/color utility values used untouched (`shadow-lg`, `rounded-md`, `gray-500`) — everything must route through `--nb-*` tokens
- Bootstrap grid classes, default Bootstrap card/button look
- Untouched shadcn/Material default theme colors
- Any visual fingerprint that reads as "AI-generated template" — generic hero + 3 cards + generic footer

**Motion**
- Animating `box-shadow` size, `width`, `height`, or `top/left` directly
- Looping/infinite decorative animations (spinning logos, endless marquees) outside of clearly functional loaders
- Animations longer than 250ms for micro-interactions

If an output contains any item from this list, it fails QA (§27) regardless of how good it otherwise looks.

---

## 42. Self-Evaluation Rubric (mandatory before delivering)

Before calling the work done, score the output honestly against each dimension, 1–10. Be a harsh critic, not a cheerleader — inflated scores defeat the point of this rubric.

| Dimension | What "10/10" looks like |
|---|---|
| Visual hierarchy | Eye is guided instantly — headline, then CTA, then supporting detail; no competing focal points |
| Layout variety | No two adjacent sections share a composition (§4); at least 3 distinct layout patterns used across the page |
| Component fidelity | Every component matches tokens exactly (§2, §10); zero off-scale border/radius/shadow/spacing values |
| Accessibility | Keyboard-navigable, contrast passes, focus states visible, semantic HTML, zero critical axe issues (§22) |
| Responsiveness | Clean at all breakpoints in §12, no horizontal scroll, no clipped shadows, touch targets ≥44px |
| Performance | Meets budgets in §23, images lazy/compressed, no layout shift |
| Consistency | Header/footer/nav/spacing identical across pages (§38); one primary accent; one icon style |
| Storytelling | Section order follows §5, each section sets up the next, no orphaned or redundant sections |
| Forbidden-pattern compliance | Zero matches against §41 |

**Rule:** If any dimension scores below **9/10**, do not deliver. Identify the specific token/section causing the gap, fix it, re-score. Repeat until every dimension is ≥9/10. State the final scorecard when delivering the work so the gap-closing is visible, not just claimed.

Report format on delivery:

```
Visual hierarchy: 9/10
Layout variety: 10/10
Component fidelity: 9/10
Accessibility: 9/10
Responsiveness: 10/10
Performance: 9/10
Consistency: 10/10
Storytelling: 9/10
Forbidden-pattern compliance: 10/10 (0 violations)
```

---

## 43. Final Self-Verification Checklist (AI must confirm before delivering)

- [ ] All tokens reference CSS variables (§10) — zero hardcoded raw values
- [ ] Grid system matches §11–12 exactly
- [ ] Animation/transition values only from §13 token table
- [ ] Every interactive component covers default/hover/focus/active/disabled + relevant extended states from §20
- [ ] Images have explicit dimensions/aspect-ratio, lazy-loaded, compressed (§15)
- [ ] Favicon set included (§16)
- [ ] Typography constraints respected — line length, heading brevity (§17)
- [ ] Exactly one primary CTA style per view (§18)
- [ ] Content density and whitespace rhythm alternates per §19
- [ ] SEO metadata + OG/Twitter + structured data present (§24)
- [ ] Lighthouse budgets met or explicitly flagged if not (§23)
- [ ] Reduced-motion and print styles present (§25)
- [ ] File/folder structure and naming convention followed (§26)
- [ ] Charts/tables use only palette colors, no gradients/3D (§29)
- [ ] Dark mode tokens present, persisted, respects system preference, no flash-of-wrong-theme (§30)
- [ ] RTL/i18n uses logical CSS properties, tested with long strings (§31)
- [ ] Form validation follows blur/debounce/submit flow, not premature-disabled submit (§32)
- [ ] Mega menu/nested nav accessible via click, collapses correctly on mobile (§33)
- [ ] 404/500/maintenance/offline pages styled consistently with rest of site (§34)
- [ ] Resource hints (preconnect/preload/font-display/fetchpriority) applied (§35)
- [ ] Security basics present: noopener/noreferrer, CSP-ready, SRI on CDN assets (§36)
- [ ] Spec version + changelog entry present, no silent token redefinition (§37)
- [ ] Header/footer/nav-active-state/breadcrumbs identical pattern across all pages (§38)
- [ ] Output matches the "good" examples in §39, not the "bad" ones
- [ ] Zero items from §41 Forbidden Patterns present in output
- [ ] §42 rubric scorecard completed, every dimension ≥9/10, iterated if not
- [ ] Behaves like a senior frontend engineer executing a spec — zero improvised visual decisions
