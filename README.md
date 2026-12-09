# art plates

a gallery of oz's art plates — numbered plates with a plain-html page per
plate, readable with javascript disabled.

## files
- `index.html` — the gallery
- `plates/` — one page per plate (33 plates)
- `build/` — the generator (`gen.py`, `extract_meta.js`, `meta.json`)

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ${VERCEL_SCOPE:-ozmos}

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed).

## config

one shared site config, `assets/shared/js/site-config.js`, holds the
three values that tie this site to oz's setup — a fork changes them
there and nowhere else:

- `themeKey` — the localStorage key the theme toggle and the head
  bootstrap use, on the viewer and every generated plate page.
  default `"casuconsulto-theme"`, shared with the other
  explorer/reader sites so the theme choice follows the reader across
  them. the toggle also honors a `data-storage-key` attribute on its
  `<script>` tag and `window.DIRECTION04_THEME_KEY`, in that order,
  before `SITE_CONFIG.themeKey`.
- `hubUrl` — the projects hub the `← all projects` link points at.
  default `https://casuconsulto.click`. the static link in the html
  carries the default so no-JS clients still get it.
- `siteUrl` — this site's own canonical url, used in the og tags.
  default `https://plates.casuconsulto.click`.

generator env vars (`build/gen.py`, which also generates
lyrics-database's pages):

- `HUB_URL` — hub link stamped into every generated plate page, and
  what the build's hub-link assert checks. default
  `https://casuconsulto.click`.
- `ART_PLATES_WORKSPACE_ROOT` — the workspace root the generator reads
  the viewer `index.html` from (it expects `art-plates/` +
  `lyrics-database/` under it). default
  `/home/hatch/workspace/vercel-apps` (the taskitus monorepo copy).
  note: until the collector exists, the generator reads the taskitus
  copy, not this repo's `index.html` — keep the two in sync, or the
  next generator run re-stamps the plates from the older copy.
- `ART_PLATES_INDEX_PATH` — the viewer `index.html` that
  `build/extract_meta.js` reads. default is this repo's own
  `index.html`.

regenerate after changing any of the above: `python3 build/gen.py`
(regenerates `plates/*.html` + the lyrics pages; it also writes the
`noscript` links into the viewers' `index.html` on first run).

`VERCEL_SCOPE` — the vercel scope in the deploy line above
(default `ozmos`).
