# MRC Group website

Source of [mrc-group.net](https://mrc-group.net) — the corporate site of MRC Group (laboratory equipment, scientific instrumentation, environmental measurement and industrial solutions).

## Overview

This is the production source for MRC Group's bilingual (English/Hebrew) corporate website, covering the group and its brands (MRC, Munro Instruments, Meteo-Tech), company and leadership pages, service and solutions content, product catalogs, and the legal/compliance pages (privacy, terms, cookies, accessibility, disclaimer). It is built and maintained as a static site with no backend or build step, so any page can be edited directly and published on merge.

## Architecture

```
content (HTML pages, per language) -> catalog-filter.js / maps.js (client-side behavior)
                                     -> fonts/ (self-hosted web fonts)
                                     -> sitemap.xml / robots.txt (SEO)
                                     -> git push to main
                                     -> GitHub Pages / Cloudflare Pages build
                                     -> mrc-group.net (CNAME)
```

Every page exists as an English/Hebrew pair (`page.html` / `he-page.html`, the latter rendered right-to-left), so the two language trees stay structurally in sync.

## Key features

- Bilingual content model: every English page has a Hebrew twin, kept in sync by convention (`he-*.html`)
- Group and brand pages (MRC, Munro Instruments, Meteo-Tech) alongside shared company and legal pages
- Client-side catalog filtering (`catalog-filter.js`) and an interactive locations map (`maps.js`)
- Self-hosted fonts (`fonts/`) rather than third-party font CDNs
- `sitemap.xml` and `robots.txt` maintained for search-engine indexing
- Security response headers for the Cloudflare Pages deployment path (`_headers`)

## Tech stack

Static HTML/CSS/JavaScript, no framework or build step. Deployed via GitHub Pages (`main` branch, custom domain via `CNAME`) with a parallel Cloudflare Pages configuration (`_headers`, `_redirects`) for response headers and redirects that GitHub Pages doesn't support.

## Hosting

GitHub Pages from the `main` branch, custom domain set in `CNAME`. A merge to `main` publishes the site.

## Editing

Every page exists in two languages. When you change an English page, update its Hebrew twin (`page.html` ↔ `he-page.html`), and add new pages to `sitemap.xml`.

Working instructions for this site are kept privately in mrc-automation-center/docs/sites/.

## Note

This repository is the live production source for MRC Group's public website — unlike the other automation-pattern repos in this portfolio, it is not a clean-room demo; it is the real site, with real company content.

## License

MIT — see [LICENSE](LICENSE). The MIT license applies to the site's code (HTML/CSS/JS structure and tooling); MRC Group's branding, trademarks, and written/visual content remain the property of MRC Group.
