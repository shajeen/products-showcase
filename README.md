# ThreeDock Indie — Product Showcase & Tech Blog

**Live Site:** https://shajeen.github.io/products-showcase/  
**Tech Blog:** https://shajeen.github.io/products-showcase/blog/

Static product showcase and engineering blog for **8 indie software tools** built by **Shajeen Ahamed** ([ThreeDock Indie](https://shajeen.github.io/products-showcase/#team)), structured for traditional search (SEO), answer engines (AEO), and generative search (GEO).

---

## Products & Guides (140 Total)

| Product | Platform / Focus | Website | Guides |
|---|---|---|---:|
| **ByteSweep Pro** | Cross-platform disk cleaner, System Data & dev cache cleanup, 7-day restore, CLI | [bytesweep.app](https://bytesweep.app/) | 38 |
| **Toggleworks** | Modular WordPress & WooCommerce plugin (Dualmark AEO, cache, SEO, SMTP, S3 backups, 2FA) | [toggleworks.app](https://toggleworks.app/) | 14 |
| **Docsi.si** | Free local-first WebAssembly PDF, OCR, media & 1,065+ browser utilities (0 KB uploaded) | [docsi.si](https://docsi.si/) | 19 |
| **Earmix** | Per-app & per-browser-tab macOS volume mixer, output routing, 10-band EQ, iPhone remote | [earmix.app](https://earmix.app/) | 12 |
| **Findow** | macOS fuzzy window & browser-tab switcher, auto-tiling, saved workflows, Blackout privacy | [findowmac.com](https://findowmac.com/) | 13 |
| **ImageCompressor.si** | Exact-KB target compression, exam/ID presets, HEIC/PSD/RAW/AVIF/WebP, REST API & MCP | [imagecompressor.si](https://imagecompressor.si/) | 20 |
| **PaneStack** | Multi-pane macOS file manager (up to 16 panes), Organize Plan Preview, 20-step Undo, SFTP/S3 | [panestack.app](https://panestack.app/) | 13 |
| **Print My Year** | $1.99 print-ready 2027 vector PDF calendars (200+ countries, 79 languages, low-ink styles) | [printmyyear.com](https://printmyyear.com/) | 11 |

---

## SEO, AEO & GEO Architecture

- **Direct-Answer Structure:** Every guide opens with a concise summary, 4-box telemetry strip, comparison tables, trade-offs/limits, and visible FAQs.
- **Structured Data (`JSON-LD`):** `BlogPosting`, `BreadcrumbList`, and `FAQPage` across all 140 guides, plus `HowTo` schema on the 8 flagship product guides.
- **AI Crawler & Agent Discovery:**
  - [`robots.txt`](robots.txt) explicitly allows `Googlebot`, `Bingbot`, `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `PerplexityBot`, `Perplexity-User`, `ClaudeBot`, `Applebot`, and `*`.
  - [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) provide machine-readable product specs, pricing, and guide indexes.
  - [`sitemap.xml`](sitemap.xml) indexes 144 URLs.

---

## Repository Layout

```text
.
├── index.html          # Main 8-product showcase & interactive previews
├── blog/
│   ├── index.html      # Filterable tech blog index (140 guides)
│   ├── blog.css        # Editorial & article layout styles
│   └── *.html          # 140 individual product & engineering guides
├── assets/             # Product visuals, icons, and OG cover
├── data/               # Structured showcase/blog metadata
├── llms.txt            # Concise LLM site index
├── llms-full.txt       # Extended LLM reference
├── sitemap.xml         # XML sitemap (144 URLs)
├── robots.txt          # Crawler & AI-bot permissions
├── DESIGN.md           # Design tokens & visual guidelines
└── PRODUCT.md          # Product catalog overview
```

---

## Local Preview

This is a zero-build static site served directly via GitHub Pages (`.nojekyll`):

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.
