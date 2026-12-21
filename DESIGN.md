---
name: ThreeDock Indie Tech Blog & Product Showcase
description: Canon dev-blog publication and 8-product interactive showcase built on crisp slate surfaces, cobalt blue actions, and Source Sans 3 / JetBrains Mono typography.
colors:
  canvas: "#f8fafc"
  surface: "#ffffff"
  surface-alt: "#f1f5f9"
  ink: "#0f172a"
  ink-secondary: "#334155"
  ink-muted: "#475569"
  line: "#e2e8f0"
  line-strong: "#cbd5e1"
  primary: "#2563eb"
  primary-hover: "#1d4ed8"
  primary-soft: "#eff6ff"
  verified: "#047857"
  verified-soft: "#ecfdf5"
typography:
  display:
    fontFamily: "Source Sans 3, ui-sans-serif, system-ui, sans-serif"
    fontSize: "3rem"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.035em"
  heading:
    fontFamily: "Source Sans 3, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Source Sans 3, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0em"
  mono:
    fontFamily: "JetBrains Mono, ui-monospace, Menlo, Consolas, monospace"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.5
rounded:
  sm: "6px"
  md: "8px"
  lg: "12px"
  xl: "14px"
  pill: "999px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "0 15px"
    height: "39px"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.surface}"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "0 15px"
  card-surface:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "20px"
---

# Design System: ThreeDock Indie Tech Blog & Product Showcase

## Overview
**Creative North Star: "The Engineering Dispatch"**
This publication treats product documentation and software marketing as one continuous, high-trust technical editorial experience—sitting alongside Raycast/Linear changelogs, Vercel/Stripe engineering blogs, Tailwind/Cloudflare documentation, and MacStories/Brett Terpstra indie software writing. Every page leads with clarity, real workflow evidence, and structured comparison data rather than promotional chrome.

Rejected visual habits: generic SaaS indigo cards, dark-mode terminal costumes, eyebrow/kicker badges above headings, gradient text, decorative blur/glass layers, and one-sided accent bars on rounded containers.

**Key Characteristics:**
- Light-first slate canvas (`#f8fafc`) with crisp `#ffffff` reading plates and `1px` hairline structural borders (`#e2e8f0`).
- Calm `68ch–70ch` editorial prose measure paired with a sticky desktop table-of-contents rail inside articles.
- Strict separation of prose (`Source Sans 3`) and telemetry/CLI code/pricing figures (`JetBrains Mono` + `tabular-nums`).

## Colors
Restrained editorial palette anchored in high-contrast ink and a single cobalt primary action color.

### Primary & Semantic
- **Cobalt Action** (`#2563eb`, hover `#1d4ed8`, soft tint `#eff6ff`): Primary CTAs, active article category links, direct-answer callout border/surface, and focus rings.
- **Emerald Verified** (`#047857`, soft tint `#ecfdf5`): Free tier badges, trial guarantees, and completed workflow states inside interactive demos.
- **Amber Constraint** (`#b45309`, soft `#fffbeb`): Trade-off and honest limitation callouts in articles.

### Neutral
- **Canvas** (`#f8fafc`): Page background separating reading plates.
- **Reading Plate** (`#ffffff`): Article containers, product showcase cards, and hero masthead.
- **Surface Alt** (`#f1f5f9`): Spec chips, table headers, and telemetry strips.
- **Ink / Secondary / Muted** (`#0f172a` / `#334155` / `#475569`): Body text maintains `>= 4.5:1` contrast across every surface.

**The Single-Accent Discipline Rule.** Color marks actions, verified states, and constraints—never decorative gradients or glowing halos.

## Typography
**Display / Body / Mono Fonts:** `Source Sans 3` (with system sans fallback) for all editorial headings, UI controls, and reading prose; `JetBrains Mono` strictly for CLI commands, keyboard shortcuts, product codes (`APP-01`–`APP-08`), and telemetry counters.

### Hierarchy
- **Display H1** (`800`, `clamp(30px, 4.4vw, 48px)`, line-height `1.08`, tracking `-0.035em`): Front-page masthead and article headlines.
- **Section H2** (`700–800`, `24px–28px`, line-height `1.25`, margin-top `2.25rem`): Major editorial and article sections.
- **Card / FAQ H3** (`700`, `15.5px–17.5px`, line-height `1.32`): Scannable article tiles, comparison subsections, and FAQ prompts.
- **Body Prose** (`400`, `16px`, line-height `1.65`, measure `68ch–70ch`): Long-form reading column.

## Layout
- **Container:** `min(1180px, calc(100% - 40px))` centered (`calc(100% - 28px)` below `640px`).
- **Front Page (`index.html`):** Sticky `64px` header → Hero masthead + 4-stat proof strip → 4-column Featured Dispatches → 1×8 Interactive Product Showcase (`0.96fr / 1.04fr` split) → 3-column Live Guide Index → 2-column FAQ → Studio & 70-Country Reach → 4-column Footer.
- **Article Layout (`blog/*.html`):** `minmax(0, 1fr) 260px` grid placing the calm reading column alongside a sticky `On this page` TOC and `Quick telemetry` rail, collapsing to 1 column at `980px`.

## Elevation & Depth
Flat tonal layering via `#f8fafc` ground, `#ffffff` cards, and `1px solid #e2e8f0` hairline borders. Subtle hover shadow (`0 10px 24px -18px rgba(15, 23, 42, 0.25)`) and modal elevation (`0 24px 60px rgba(15, 23, 42, 0.22)`) are the only drop shadows permitted.

## Shapes
- `6px` for compact chips, `8px` for buttons/inputs/callouts, `10px–12px` for cards/tables, `14px` for article/showcase containers, `999px` for filter pills and status badges.
- Never apply one-sided accent bars (`border-left: 3px solid ...`) on rounded containers; use full `1px` borders with soft tinted backgrounds instead.

## Components
- **Buttons:** `38px–39px` height, `8px` radius, `600` weight (`btn-primary` cobalt, `btn-ink` dark slate, `btn-ghost` bordered).
- **Direct Answer Box (`.tldr-box`):** Full `1px solid #bfdbfe` border on `#eff6ff` tint, `18px 20px` padding, 45–60 word self-contained summary.
- **Comparison Table (`.table-wrap` + `table.compare-table`):** `6px` wrapper inset, `#f1f5f9` header row, `tabular-nums`, crisp horizontal row rules.
- **Interactive Workflow Card (`.app-card`):** Preserves product metadata, UTM-tagged actions, specs modal trigger, and live step-by-step `.card-demo` preview stage.

## Do's and Don'ts
- **Do** keep every heading free of eyebrow/kicker badges above it.
- **Do** keep `llms.txt`, `llms-full.txt`, `sitemap.xml`, and visible FAQ sections synchronized with Schema.org JSON-LD.
- **Don't** substitute emoji for UI chrome icons or add unverified claims/prices.
- **Don't** re-introduce `Inter` or one-sided accent stripes on rounded boxes.
