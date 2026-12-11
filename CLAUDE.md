# food.sankhacooray.com

Two hosts, one repo (see README.md):
- **food.sankhacooray.com**: Cloudflare Worker `food-sankhacooray`, serves `public/` (built by `build.py` from `template.html`). Deploy: `python3 build.py && CLOUDFLARE_ACCOUNT_ID=9a1da48a0f61e7cebcba39517856d87e npx wrangler deploy`.
- **kitchen.sankhacooray.com**: closed 31 Oct 2026 (GitHub Pages turned off, DNS record removed, legacy root files deleted).

## Projects
- "Local food guides" group: Rasa (rasa.sankhacooray.com, local dishes + where to eat them) and Durio. Both repos are private in `bsc2fast`.
- A card with an `og` URL needs its host in `ALLOWED_HOSTS` in `src/worker.js`, or the live share image falls back.
- A card with `teaser` ({src, poster, secs}) gets a play button on its image that opens the video in `#player`. The video streams from the project's own site, so that host must answer byte ranges (GitHub Pages does; the Cloudflare projects slice `/teaser.mp4` in their Worker).

## Lighthouse
<!-- lighthouse-optimized: 2026-10-31 -->
- Baseline mobile: food perf 68 / a11y 100 / BP 100 / SEO 100; kitchen perf 75 / a11y 94 / BP 100 / SEO 100.
- food: non-blocking Google Fonts; brand link aria-label removed (name = visible text); hero collage (`collage` list in `projects.json`) and cards load each project's live og:image via `/api/og` at 1200:630, no hard-coded screenshots; live `/api/og` images start after `load` + idle, `loading=lazy`; `public/_headers` 30-day TTL for icons/og.png.
- kitchen: non-blocking fonts + gstatic preconnect; card titles h3→h2 (same style); `--text-muted` raised (light #7a6650, dark #9c8466) and the "in the lab" card fade moved off the status chip so it keeps 4.5:1; thumbs WebP with `srcset` + width/height.
- Left: `/api/og` serves the projects' full 1200×630 PNGs, 1 h TTL (needs Cloudflare Image Transformations to resize); kitchen cache TTL is fixed by GitHub Pages; shared scripts / gtag handled centrally.
