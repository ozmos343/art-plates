# art plates

a gallery of oz's art plates — numbered plates with a plain-html page
per plate, readable with javascript disabled. the plates do not need
your runtime's permission to exist.

## files
- `index.html` — the gallery, the hallway all the doors open off
- `plates/` — one page per plate (33 plates), each numbered, each
  minding its own business
- `build/` — the generator (`gen.py`, `extract_meta.js`, `meta.json`),
  the little printing press in the back room

## deploy

static site, no build step, and no hand-rolled deploy either — deploys
go through the deployment driver, like everything else in the empire:

    ~/workspace/deploy-budget/driver/deploy.py art-plates [--channel preview] --what "..." --why-prod "..." --verified "..."

preview-first at plates.preview.casuconsulto.click; production is the
canonical plates.casuconsulto.click. a deploy counts as successful
only when the driver-minted token is observed live at
`/.deploy-token` — a green command and a confident feeling are not
evidence.

one wrinkle, stated plainly so nobody trips on it later: the registry
entry for slug `art-plates` points its source_dir at
`~/workspace/vercel-apps/art-plates`, not at this repo. so the driver
ships that copy; this repo is not (currently) the thing being
deployed. keep the two from drifting, or fix the registry — but do not
quietly deploy this directory by hand and call it the same thing.

## config

one shared site config, `assets/shared/js/site-config.js`, holds the
three values that tie this site to oz's setup — a fork changes them
there and nowhere else, one confession booth for the whole gallery:

- `themeKey` — the localStorage key the theme toggle and the head
  bootstrap use, on the viewer and every generated plate page.
  default `"casuconsulto-theme"`, shared with the other
  explorer/reader sites so the theme choice follows the reader across
  them like a loyal coat. the toggle also honors a `data-storage-key`
  attribute on its `<script>` tag and
  `window.DIRECTION04_THEME_KEY`, in that order, before
  `SITE_CONFIG.themeKey`.
- `hubUrl` — the projects hub the `← all projects` link points at.
  default `https://casuconsulto.click`. the static link in the html
  carries the default so no-JS clients still get it — the exit sign
  works even when the power is out.
- `siteUrl` — this site's own canonical url, used in the og tags.
  default `https://plates.casuconsulto.click`.

generator env vars (`build/gen.py`, which also generates
lyrics-database's pages — one press, two publications):

- `HUB_URL` — hub link stamped into every generated plate page, and
  what the build's hub-link assert checks. default
  `https://casuconsulto.click`.
- `ART_PLATES_WORKSPACE_ROOT` — the workspace root the generator reads
  the viewer `index.html` from (it expects `art-plates/` +
  `lyrics-database/` under it). default
  `/home/hatch/workspace/vercel-apps` (the taskitus monorepo copy).
  note, and this one bites: until the collector exists, the generator
  reads the taskitus copy, not this repo's `index.html` — keep the two
  in sync, or the next generator run re-stamps the plates from the
  older copy.
- `ART_PLATES_INDEX_PATH` — the viewer `index.html` that
  `build/extract_meta.js` reads. default is this repo's own
  `index.html`.

regenerate after changing any of the above: `python3 build/gen.py`
(regenerates `plates/*.html` + the lyrics pages; it also writes the
`noscript` links into the viewers' `index.html` on first run).
