# nyanmeshi.com

Bilingual (EN / 日本語) Jekyll site for Nyanmeshi JAPAN PTE. LTD., hosted on
GitHub Pages.

## Layout

```
_layouts/default.html      head, nav, footer (language-aware)
_includes/sections.html    all page sections, shared by both languages
index.html, ja/index.html  thin per-language wrappers
_data/                     all editable content (YAML)
  i18n.yml                 UI strings per language
  menu.yml, proof.yml, gallery.yml, reviews.yml, press.yml
assets/css, assets/js      styles and scripts
assets/img                 site images (originals/ holds unused sources)
assets/video               intro film (web encode, H.264 + faststart)
scripts/                   sync + verification tooling
```

## Updating content

Most content is plain YAML in `_data/` — edit, build, get the
owner's confirmation, push. English fields
have `*_ja` counterparts for the Japanese page; fill both.

The site is evergreen: it does not list current or upcoming events (those
are posted on Instagram), so it never goes stale between edits. Business
counts (venues, stall-days) are never published. To refresh the Google
rating when you want to:

```bash
python3 scripts/refresh_site.py   # live Google rating, then build + verify
```

In Claude Code, `/sync-site` runs this whole workflow.

## Analytics

The site ships with GA4 (Google Analytics 4, free) wiring that is off by
default. To switch it on:

1. Create a GA4 property at [analytics.google.com](https://analytics.google.com)
   for `nyanmeshi.com` and copy its Measurement ID (`G-XXXXXXXXXX`).
2. Set `ga4_measurement_id` in `_config.yml` to that ID.
3. Run `python3 scripts/check_site.py` — it rebuilds the site, which appends
   the GA4 script origins to the CSP meta tag only now that the ID is set.
4. Push. UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`, …) on
   incoming links are picked up automatically by GA4's default campaign
   tracking — no extra code needed.

CTA clicks (`data-cta="book_whatsapp"` / `"book_email"` in the Book Us
section) fire a GA4 `cta_click` event once analytics is live; see
`assets/js/analytics.js`.

### Stall QR (`/ig`)

The printed stall QR points at `https://nyanmeshi.com/ig`, not straight at
Instagram, so scans can be counted. `ig/index.html` uses the bare
`_layouts/redirect.html` layout: it records a GA4 `page_view` plus a
`stall_qr_scan` event, then `assets/js/redirect.js` sends the visitor to
`https://www.instagram.com/nyanmeshijp/` (on the GA callback, or after 800 ms
if GA is blocked). No-JS visitors get a 3 s meta refresh and an "Open
Instagram" button. The page is `noindex` and kept out of `sitemap.xml`
(`check_site.py` enforces both). Ad blockers hide some scans, so treat the
daily count as a floor.

## Search Console

Verify the property at [search.google.com/search-console](https://search.google.com/search-console)
either via the DNS TXT method (no code change here) or the HTML meta tag
method — if you use the meta tag, set `google_site_verification` in
`_config.yml` to the code Search Console gives you, then submit
`https://nyanmeshi.com/sitemap.xml`.

## Build

```bash
jekyll serve    # local preview at http://localhost:4000
```

GitHub Pages builds and deploys automatically on push to `main`, so
never push without the owner's confirmation of the draft.
