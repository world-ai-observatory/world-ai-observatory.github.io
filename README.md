# World AI Observatory — Root GitHub Pages Hub (`world-ai-observatory.github.io`)

This repository serves strictly static public web files for `https://world-ai-observatory.github.io/`:
- `index.html` — Root landing page with `Schema.org DataCatalog` JSON-LD
- `sitemap.xml` — Unified XML sitemap index linking `/global-ai-nations-scorecard/sitemap.xml` and `/global-ai-voices/sitemap.xml`
- `robots.txt` & `llms.txt` — Search-engine and AI-crawler discovery files
- `wao2026indexnow8748ea666abf4c5eaf.txt` — Public IndexNow domain-ownership verification file (required by the IndexNow protocol; not a secret credential)

## Updating When Adding New Pages or Repositories

1. **New pages inside `global-ai-nations-scorecard` or `global-ai-voices`:**
   - Automatically rendered and added to their repo-level `sitemap.xml` by `.github/workflows/pages.yml` on push to `main`.
   - For flagship reports, add a card/link in `index.html` and `llms.txt`.
2. **New GitHub Pages repository under `world-ai-observatory`:**
   - Add its `/sitemap.xml` URL to `sitemap.xml` and `robots.txt`, and add a hub card in `index.html` and `llms.txt`.
3. **Google Search Console Verification:**
   - Paste `<meta name="google-site-verification" content="..."/>` at the `<!-- GOOGLE-SITE-VERIFICATION -->` placeholder in `index.html`, push to `main`, and submit `https://world-ai-observatory.github.io/sitemap.xml` once.
