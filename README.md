# Mahd Qureshi — founder & builder

Personal website at https://www.mahdqureshi.com/.

A minimal homepage with an optional Violet Edition at `/violet/`. Both editions are static HTML/CSS; the minimal page works without JavaScript. No frameworks, external fonts, trackers, dependencies, or build step.

## Preview

Run `python3 -m http.server 4183 --bind 127.0.0.1` from this directory.

## Structure

- `index.html`, `minimal.css`: minimal homepage, native map disclosure, and appearance links.
- `violet/index.html`, `violet/styles.css`, `violet/site.js`: retained original Violet Edition and its two-view product gallery.
- `assets/`: shared images; `social-minimal.png` is the minimal homepage sharing card.
- `404.html`: minimal not-found page.
- `favicon.svg`, `favicon.png`, `favicon.ico`: shared MQ monogram for browser tabs and search results. `assets/apple-touch-icon.png` uses the same mark for saved home-screen shortcuts.

Both editions have ordinary links to one another; no storage or JavaScript is needed to change the view. Assets stay shared so links work under `/violet/`.

## Content provenance

The founder confirmed on December 10, 2026 that LifeHub is live on the App Store and new accounts are university exclusive. Both editions link directly to its App Store listing. The 20 TestFlight users shown in the Violet Edition are an early beta milestone. The in-person outreach count is 300+. Future product ambitions are described as future work. Model/infrastructure details remain private.

The portrait and Ras Tanura/Najmah image were supplied by the founder. The latter is labeled as an approximate reconstruction from public references, not a verified survey. WebP copies are optimized for the web.

Film credit: https://filmfreeway.com/hopedotexe. Product imagery: https://thelifehub.site/. Continuity Engine demo/source links remain directly accessible.

## Design references

The information hierarchy draws on Skyler Chan (https://www.skylerchan.ca/) and Levent Alpöge (https://alpo.ge/): direct introductions, clear current work, and links to actual artifacts. Page content and implementation are original to Mahd.

`CNAME` retains the existing custom domain. GitHub Pages deploys from `main` at the repository root.

`styles.css` is retained for compatibility with cached copies of the previous homepage. The minimal edition uses its own stylesheet URL.
