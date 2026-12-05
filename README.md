# art plates

a gallery of oz's art plates — numbered plates with a plain-html page per
plate, readable with javascript disabled.

## files
- `index.html` — the gallery
- `plates/` — one page per plate (33 plates)
- `build/` — the generator (`gen.py`, `extract_meta.js`, `meta.json`)

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ozmos

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed).
