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

<!-- impeccable:design-map -->
Name: ThreeDock Indie Tech Blog & Product Showcase
Colors: canvas #f8fafc, surface #ffffff, surface-alt #f1f5f9, ink #0f172a, ink-secondary #334155, ink-muted #475569, line #e2e8f0, line-strong #cbd5e1, primary #2563eb, primary-hover #1d4ed8, primary-soft #eff6ff, verified #047857 (+1 more in the frontmatter)
Fonts: Source Sans 3 (display, heading, body); JetBrains Mono (mono)
Type sizes: display 3rem, heading 1.5rem, body 1rem, mono 0.8125rem
Spacing: sm 8px, md 16px, lg 24px, xl 40px
Radius: sm 6px, md 8px, lg 12px, xl 14px, pill 999px
North Star: "The Engineering Dispatch"
Rules:
- The Single-Accent Discipline Rule. Color marks actions, verified states, and constraints—never decorative gradients or glowing halos.
Don't:
- Don't substitute emoji for UI chrome icons or add unverified claims/prices.
- Don't re-introduce `Inter` or one-sided accent stripes on rounded boxes.
Do:
- Do keep every heading free of eyebrow/kicker badges above it.
- Do keep `llms.txt`, `llms-full.txt`, `sitemap.xml`, and visible FAQ sections synchronized with Schema.org JSON-LD.
Components (1): Buttons
Map: index.html
Map: llms.txt
Map: llms-full.txt
Map: sitemap.xml
Full: .impeccable/design-full.md (read a section when you need its detail)
