# ASSETS.md — Image Manifest

Project: motiftree-site (static HTML, multi-page)
Total generated images this build: **8 of 8** (ceiling 8, no additional approval requested)
Source for all eight: `imageGenerate`

| # | File | Role | Dimensions | Source | Status |
|---|---|---|---|---|---|
| 1 | `assets/img/hero-led-light-tree.jpg` | Home hero (21:9, full-bleed) | 2016×864 | imageGenerate | used |
| 2 | `assets/img/product-aurora-cone-light-tree.jpg` | Product plate — Aurora Cone Light Tree; also LED Light Tree category card | 1200×1500 | imageGenerate | used ×2 |
| 3 | `assets/img/product-cascade-willow-light-tree.jpg` | Product plate — Cascade Willow Light Tree | 1200×1500 | imageGenerate | used |
| 4 | `assets/img/product-monarch-butterfly-motif.jpg` | Product plate — Monarch Butterfly Motif; also Motif Light category card | 1200×1500 | imageGenerate | used ×2 |
| 5 | `assets/img/product-blossom-arch-motif.jpg` | Product plate — Blossom Arch Motif; also home "garden & streetscape" application card | 1200×1500 | imageGenerate | used ×2 |
| 6 | `assets/img/product-snowflake-pole-motif.jpg` | Product plate — Snowflake Pole Motif; also Garden & Street category card | 1200×1500 | imageGenerate | used ×2 |
| 7 | `assets/img/product-vine-wall-motif.jpg` | Product plate — Vine Wall Motif | 1200×1500 | imageGenerate | used |
| 8 | `assets/img/installation-mall-atrium.jpg` | Retail atrium application card (home) + about page figure | 1600×1062 | imageGenerate | used ×2 |
| — | `assets/img/favicon.svg` | Vector mark | 32×32 | hand-authored SVG | used |

## Notes

- All imagery is AI-generated concept photography of the described product families. It is not a photograph of an actual Motiftree installation. Product specs, certifications and capacities in the copy are illustrative and must be replaced with the client's verified data before a public launch.
- Every generated file was converted from the original PNG to progressive JPEG (quality 84) and resized for its slot; no file exceeds 360 KB.
- No stock, search-result or third-party image URLs are referenced. No external CDN is used at runtime; all images are local files under `assets/img/`.
- `og:image` reuses `hero-led-light-tree.jpg`; replace with a 1200×630 crop for optimal social cards.
- Images are deliberately dark (near-black plates) per the design specification: the LED is the only bright element on the page.
