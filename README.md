# b-shirt — Official Web Catalog

[![Quality Gate](https://github.com/AHMADYAZIDALFARISI/b-shirt/actions/workflows/ci.yml/badge.svg)](https://github.com/AHMADYAZIDALFARISI/b-shirt/actions/workflows/ci.yml)

**Live site:** [b-shirt.vercel.app](https://b-shirt.vercel.app)

A mobile-first fashion catalog with an interactive 3D WebGL showcase, built with **zero runtime dependencies** and verified by automated unit tests, Playwright E2E checks, and WCAG 2.2 AA accessibility scans.

## Overview & Problem

Online-only fashion storefronts running primarily from social traffic (TikTok, WhatsApp, Tokopedia) often suffer from bloated JavaScript bundles, layout shifts on mobile devices, and brittle catalog updates.

`b-shirt` solves this with a data-driven static build pipeline (`catalog.json` → pre-rendered `dist/`) that combines fast first paint with progressive-enhancement 3D product exploration while routing purchases cleanly to Shop | Tokopedia and support to WhatsApp Admin.

## Key Capabilities

- **Zero-dependency runtime:** Plain ES modules, hand-crafted CSS tokens, and custom static pre-rendering (`site/build.mjs`) with zero frontend framework overhead.
- **Schema-validated catalog build:** `node build.mjs` validates `site/catalog.json`, verifies every referenced WebP image file exists on disk, minifies and inlines CSS, content-hashes `catalog.json`, and pre-renders HTML sections for minimal CLS.
- **Interactive 3D showcase:** Progressive-enhancement WebGL 3D orbit rack (`site/js/3d/orbit-scene.js`) with 2D fallback and product detail modals.
- **Automated quality gate:** GitHub Actions runs Node unit tests, bundle integrity verification, Playwright browser E2E tests, and Axe-core WCAG 2.2 AA checks on every push and pull request.

## Technology Stack

- **Runtime:** Vanilla JavaScript (ES Modules), HTML5, CSS Custom Properties, WebGL 3D
- **Build & Tooling:** Node.js 24 (`site/build.mjs`), Python logo asset helper (`site/tools/make_logo_assets.py`)
- **Testing & QA (devDependencies only):** Node native test runner (`node --test`), Playwright, Axe-core, Lighthouse
- **Deployment:** Static `site/dist/` bundle hosted on Vercel

## Project Structure

```text
b-shirt/
├── .github/workflows/ci.yml   # Quality Gate: unit tests, build validation, Playwright E2E, Axe WCAG
├── site/
│   ├── build.mjs              # Static pre-renderer, catalog validator, CSS inliner
│   ├── catalog.json           # Single source of truth for products, pricing, promos, and links
│   ├── css/                   # Design tokens and component styles
│   ├── js/                    # App logic, 3D orbit scene, rendering, and product modal
│   ├── tests/                 # Unit tests (*.test.js) and Playwright E2E + Axe suite (e2e.mjs)
│   └── README.md              # Daily catalog operations and asset update guide
├── PRD.md / SRS.md / DESIGN.md
└── docs/                      # Upgrade history, audit reports, and QA artifacts
```

## Local Development & Verification

Requires **Node.js 24+** (and Python 3 only if running the local static server or logo script).

```bash
git clone https://github.com/AHMADYAZIDALFARISI/b-shirt.git
cd b-shirt/site
npm ci
```

Run tests and build:

```bash
npm test                  # Unit & rendering tests (node --test tests/*.test.js)
npm run build             # Validate catalog.json + pre-render production bundle to site/dist/
npm run test:e2e          # Playwright E2E + WCAG 2.2 AA Axe-core scan
npm run audit:lighthouse  # Optional Lighthouse desktop/mobile audit
```

Serve locally:

```bash
python -m http.server 8080
# Development view: http://localhost:8080/
# Production build: http://localhost:8080/dist/
```

For daily catalog updates (adding products, pricing, WebP sizes, and logos), see [`site/README.md`](./site/README.md).

## Scope & Known Limitations

- **Catalog bridge only:** Checkout, inventory, and payments are handled externally on Shop | Tokopedia and WhatsApp Admin — there is no backend database or in-app payment gateway.
- **No license file yet:** Add an explicit license before reusing code or brand assets externally.
