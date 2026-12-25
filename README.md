# vivixrecords

A personal digital zine and archive, served with GitHub Pages straight from this repo. There is no build step: `index.html` is the whole site.

## Volumes

| Route | Volume |
| --- | --- |
| `/` | archive shelf (index of all volumes) |
| `/vol01` | vol 01, "one more time" |
| `/vol01a` | vol 01a, "a friend moving" |
| `/vol02` | vol 02, "we were girls together" |
| `/vol03` | vol 03, "a jacaranda spring" |

## Structure

- `index.html` — the site: archive shelf plus every volume's spreads, all in one page
- `support.js` — generated runtime that renders `index.html`'s `<x-dc>` template (it loads React from unpkg). Don't edit by hand.
- `404.html` — GitHub Pages redirect shim so deep links like `/vivixrecords/vol01` work; `index.html` restores the real path on load
- `uploads/` — photos and audio the site uses (every file here is referenced by `index.html`)
- `docs/Design_Spec__vol_01_zine.md` — design system: type, color, spread mechanics, folios, page devices
- `docs/inspiration/` — mood boards and reference images (not used by the site)

## Working on it locally

Serve the folder with any static server, then open http://localhost:8000:

```sh
python3 -m http.server 8000
```

Deep links only work on GitHub Pages (via `404.html`); locally, use `/?/vol01` instead of `/vol01`.
