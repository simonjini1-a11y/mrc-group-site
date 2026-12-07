# MRC Group website

Source of [mrc-group.net](https://mrc-group.net) — the corporate site of MRC Group (laboratory equipment, scientific instrumentation, environmental measurement and industrial solutions).

## What's here
- Static HTML/CSS/JS site, bilingual: English pages (`*.html`) and Hebrew pages (`he-*.html`, right-to-left).
- Group and brand pages: `mrc.html`, `munro-instruments.html`, `meteo-tech.html`.
- Company pages: about, leadership, team, locations, quality and certificates, services, solutions, catalogs, FAQ.
- Legal pages: privacy, terms, cookies, accessibility, disclaimer.
- `catalog-filter.js` (catalog filtering), `maps.js` (locations map), self-hosted fonts in `fonts/`.
- `sitemap.xml` and `robots.txt` for search engines.

## Hosting
GitHub Pages from the `main` branch, custom domain set in `CNAME`. A merge to `main` publishes the site.

## Editing
Every page exists in two languages. When you change an English page, update its Hebrew twin (`page.html` ↔ `he-page.html`), and add new pages to `sitemap.xml`.

Working instructions for this site are kept privately in mrc-automation-center/docs/sites/.
