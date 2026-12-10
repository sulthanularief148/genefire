# GENEFIRE 3D Product Experience

**Live:** [genefire.vercel.app](https://genefire.vercel.app)

An Arabic-first, bilingual WebGL marketing site for GENEFIRE aerosol fire suppression systems, built with Next.js 16, React Three Fiber and GSAP ScrollTrigger.

## Overview

This project presents eleven GENEFIRE fire suppression products as a single scroll-driven 3D story for technical buyers such as facility managers, fire-safety consultants and data-centre operators. One persistent React Three Fiber canvas sits behind the page while pinned sections drive the camera, lighting and effects: a hero product arc, an animated discharge sequence in a switchgear room, a series rail, a room-coverage calculator, application scenes and a dotted network globe.

Every specification comes from one data file (`assets/products.json`), every string lives in Arabic and English message catalogues, and the build fails on RTL or translation-parity mistakes. Static, indexable spec sheets for each product work with WebGL turned off.

## Key features

- **One canvas for the whole page** — a single R3F `<Canvas>`, with a `zustand` store bridging DOM sections and the 3D scene.
- **Scroll choreography** — Lenis smooth scrolling and GSAP ScrollTrigger pins with scrubbed camera moves (`CameraRig`, `PinnedSection`, `SceneModeOnView`).
- **Discharge sequence** — custom aerosol particle field, heat haze and a post-processing stack (`components/three/fx`) for the activation scene.
- **Coverage calculator** — recommends a unit and the number of units for a room volume from the published coverage rule; fully keyboard operable.
- **Eleven product models** — parametric `.glb` models built to published dimensions, React components generated from the files with `gltfjsx`, and decals mapped onto each barrel from a generated texture atlas.
- **Responsive and device tiers** — `full / mid / compact` viewport tiers adjust pins, particles, post-processing and DPR; low-power devices and reduced-motion users get lighter scenes; a no-WebGL fallback keeps the content readable.
- **Arabic-first bilingual** — `next-intl` with `ar` as the default locale and `/ar` and `/en` prefixes; `dir` is set server-side, and horizontal motion is mirrored for RTL.
- **Static spec sheets** — `/[locale]/products/[id]` pages are statically generated per product and locale, with no canvas or scroll code.
- **Build-time guards** — `check:rtl` bans physical CSS properties in `src/`; `check:messages` enforces Arabic/English key parity, non-empty values and matching ICU placeholders.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| 3D | three.js, @react-three/fiber, @react-three/drei, @react-three/postprocessing |
| Motion | GSAP + ScrollTrigger, Lenis |
| State | zustand |
| i18n | next-intl (Arabic default, English) |
| Styling | Tailwind CSS 3 with logical properties only |
| 3D pipeline | @gltf-transform/cli, gltfjsx-generated components, Node build scripts |
| Testing | Playwright acceptance suite against a production build |

## Project structure

```
src/
  app/[locale]/page.tsx            the scroll experience (all sections)
  app/[locale]/products/[id]/      static per-product spec sheets
  app/[locale]/styleguide/         internal styleguide page
  components/sections/             Hero, About, Problem, Activation, Series, ProductPins,
                                   Coverage, Applications, Comparison, Certifications, Contact
  components/three/                SceneRoot, CameraRig, stages, globe, coverage room
  components/three/fx/             aerosol field, heat haze, post-processing
  components/three/products/       generated components for the eleven models
  components/scroll/               pinned sections, smooth scroll, reveal and parallax
  components/chrome/               site navigation and progress rail
  lib/                             product data access, tiers, scene store, framing
  i18n/                            routing, request config, navigation
  proxy.ts                         next-intl locale negotiation (Next 16 proxy)
assets/
  products.json                    single source of truth for every product spec
  products/                        source .glb models and reference renders
  photos/, brand/, geo/            product photography, brand sources, Natural Earth land data
messages/                          ar.json and en.json
scripts/                           asset pipeline, generators and build checks
tests/acceptance/                  Playwright suite and harness
docs/                              business analysis, research, site spec, copy deck, launch checklist
.claude/skills/                    project conventions for AI-assisted development
```

## The 3D models

Eleven `.glb` files are built parametrically from the published product dimensions: metres, +Y up, origin at the base centre, PBR materials named `GF_*`. They are placeholders with correct proportions, so camera framing, layout and scroll timing stay valid when real CAD or scan data arrives. Keep the node names when swapping models and the scene graph does not change.

The asset pipeline copies them into `public/`, produces a joined build (fewer draw calls when many products are on screen) alongside a separate build for close-ups, corrects base colours to linear space, measures each barrel for decal placement and builds the decal atlas.

## Getting started

### Prerequisites

- Node.js (a current LTS release)
- npm

### Install and run

```bash
git clone https://github.com/sulthanularief148/genefire.git
cd genefire
npm install
npm run dev
```

`npm run dev` first runs the asset pipeline (`prepare:assets`), then starts Next.js. Open http://localhost:3000; the root redirects to `/ar`.

No environment variables are needed to run the site. Optional ones used by tooling:

| Variable | Purpose |
| --- | --- |
| `NEXT_DIST_DIR` | Build to a different folder so a production build can run beside `next dev` |
| `NEXT_PUBLIC_VERIFY` | Set to `1` by `npm run verify` to expose scene inspection handles in a production build |
| `VERIFY_BASE_URL` | Point the acceptance suite at an already running server |
| `FORCE_DECALS` | Rebuild the decal atlas in CI or on Vercel instead of using the committed one |

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Prepare assets, then start the dev server |
| `npm run build` | RTL check, message parity check, asset preparation, then `next build` |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |
| `npm run verify` | Production build plus the full Playwright acceptance suite |
| `npm run check:rtl` | Fail on physical CSS properties in `src/` |
| `npm run check:messages` | Arabic/English catalogue parity check |
| `npm run prepare:assets` | Run the whole asset pipeline below in order |
| `npm run sync:assets` | Copy models and renders from `assets/` into `public/` |
| `npm run optimize:models` | Produce the optimised model builds |
| `npm run fix:colors` | Correct model base colours to linear space |
| `npm run gen:barrels` | Measure product barrels and generate `src/lib/barrels.ts` |
| `npm run build:decals` | Build the product decal texture atlas |
| `npm run brand:mark` | Extract the brand mark as flat artwork |
| `npm run gen:models` | Regenerate the product components from the `.glb` files |
| `npm run gen:globe` | Bake the dotted globe land mask into `src/lib/globeMask.ts` |

## Testing

`npm run verify` builds the site in production mode and runs the Playwright suite in `tests/acceptance/` against `next start` (never `next dev`, whose StrictMode double-mounts effects and would distort the scroll measurements). It covers:

- scroll pin arithmetic across all sections
- draw-call budgets for the main scene and the applications section
- the scrub audit of scroll-linked animation
- reduced-motion behaviour and the no-WebGL fallback
- responsive tiers and keyboard use of the navigation and the coverage calculator
- reference screenshots

## Documentation

The `docs/` folder holds the business analysis, reference research, section-by-section site specification, the Arabic/English copy deck, the phased build prompt and the launch checklist. Product data notes, including values awaiting manufacturer confirmation, are documented there and in `.claude/skills/genefire-product-data/`.

## Author

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
