# North Port & Venice Move Guide

Free static site for newcomers relocating to North Port or Venice, Florida.

Live: https://npvenicemove.com/

Hosted on GitHub Pages at the custom domain root (`npvenicemove.com`).

## Publishing new guides

This is a plain static site with no build step. Since December 30, 2026, all pages use the coastal redesign.

- Work on `main` in the local checkout and pull the latest `origin/main` before editing.
- Copy a recent guide from `guides/` on the current `main` branch (for example, `guides/home-inspection-basics-north-port-venice.html`) and replace its content, title, description, and canonical URL. Do not copy pages from old backups or branches.
- Keep `<link rel="stylesheet" href="/styles.css?v=20261230">`, the shared `.site-header` and `.site-footer`, and the GoatCounter analytics script. All styling, including fonts, comes from the shared stylesheet; avoid inline styles.
- Keep the current version query on the stylesheet, and keep the width and height attributes on inline SVG icons. If you change `styles.css` or another shared stylesheet, update the `?v=` value on every HTML page to a new value (for example, the current date, or the date plus `-2` for a second change that day). GitHub Pages caches these files for 10 minutes. Do the same for any local JavaScript file you change.
- Keep the footer photo credits, the phone number 941-207-6517, and the license number SL3484019.
- Add the new guide to the guides hub and the homepage by copying an existing card:

```html
<article class="card">
  <h3><a class="card-link" href="/guides/example.html">Guide title</a></h3>
  <p>Short summary.</p>
</article>
```

  The stylesheet adds the card icon and "Read more" text automatically. Add the URL to `sitemap.xml` as well.
- Record the source and license of any new image in `IMAGE-CREDITS.md`, and show attribution where the license requires it.
